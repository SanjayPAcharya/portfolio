# Domain switch runbook (Claude follows this)

When the user says **"switch to domain `<NEW_DOMAIN>`"** (e.g. "switch to `sanjaykumarp.xyz`"),
execute this runbook. It performs a **complete cutover** of the portfolio (website + API) from the
current domain to the new one, reusing the existing S3 bucket, CloudFront distribution, and backend
API. The old domain is **not** kept working — it is left to expire at its registrar.

This was last run on **2026-12-23** to migrate `sanjaykumarp.info` → `sanjaykumarp.in`.

---

## Fixed infrastructure (do not rediscover; verify if a step fails)

| Thing | Value |
|---|---|
| AWS account | `025581374143` |
| Region | `us-east-1` (ACM for CloudFront **must** be us-east-1) |
| Deploy IAM user | `deployment-sse` (this session runs as it) |
| Required IAM policy | inline policy `dotin-migration` on `deployment-sse` (see Appendix A) |
| Portfolio CloudFront dist | `E3UG5TWF8DHITW`, domain `d31hvr1hzukue7.cloudfront.net` |
| CloudFront alias zone id | `Z2FDTNDATAQYW2` (constant for all CloudFront alias records) |
| S3 origin bucket | `www.sanjaykumarp.info` — **kept as-is**; it's a REST origin behind CloudFront, so its name need not match the domain. Do **not** rename it. |
| Backend API | HTTP API (apigatewayv2) id `fo87eamr3l`, stage `$default`, mapping key empty (root), REGIONAL, `TLS_1_2` |
| SSE demo | EC2 box + an IP-updater (lives outside this repo) + certbot on the box. Records: `sse.<domain>`, `sseapi.<domain>` |
| Deploy trigger | push/merge to `main` → GitHub Actions `.github/workflows/deploy.yaml` → S3 sync + CloudFront invalidation |

---

## Preconditions (the USER must do these first — they need registrar access)

1. **Register `<NEW_DOMAIN>`.**
2. **Create a Route 53 public hosted zone** for `<NEW_DOMAIN>` (if registered via Route 53, this is automatic).
3. **Delegate**: set the domain's nameservers at the registrar to that hosted zone's NS records.
   Verify before proceeding: `dig +short NS <NEW_DOMAIN> @8.8.8.8` must return `*.awsdns-*` servers.

If the zone isn't delegated yet, stop and tell the user — nothing below will resolve until it is.

---

## Steps (Claude executes)

Set variables first. Discover the **old** domain from the live CloudFront aliases, and the **new**
zone id from Route 53.

```bash
NEW_DOMAIN="REPLACE_ME"              # e.g. sanjaykumarp.xyz
DIST="E3UG5TWF8DHITW"
CF_DOMAIN="d31hvr1hzukue7.cloudfront.net"
CF_ZONE="Z2FDTNDATAQYW2"
API_ID="fo87eamr3l"
ACCOUNT="025581374143"

NEW_ZONE=$(aws route53 list-hosted-zones --query "HostedZones[?Name=='${NEW_DOMAIN}.'].Id" --output text | sed 's#/hostedzone/##')
OLD_DOMAIN=$(aws cloudfront get-distribution-config --id "$DIST" \
  --query "DistributionConfig.Aliases.Items" --output text | tr '\t' '\n' | grep -v '^www\.' | head -1)
echo "OLD_DOMAIN=$OLD_DOMAIN  NEW_DOMAIN=$NEW_DOMAIN  NEW_ZONE=$NEW_ZONE"
```

If `NEW_ZONE` is empty → the hosted zone doesn't exist; stop (precondition #2).

### 1. Preflight — confirm access
```bash
aws sts get-caller-identity --query Arn --output text
aws acm list-certificates --region us-east-1 --query "length(CertificateSummaryList)" --output text   # must not error
aws cloudfront get-distribution-config --id "$DIST" --query "DistributionConfig.Aliases.Items" --output text  # must not error
```
If any errors with AccessDenied, the `dotin-migration` policy is missing — see Appendix A and ask the user to attach it.

### 2. ACM certificate (us-east-1) for apex + www + api
```bash
CERT=$(aws acm request-certificate --region us-east-1 \
  --domain-name "$NEW_DOMAIN" \
  --subject-alternative-names "www.$NEW_DOMAIN" "api.$NEW_DOMAIN" \
  --validation-method DNS --tags Key=purpose,Value=domain-switch \
  --query CertificateArn --output text)
echo "CERT=$CERT"
# Wait for validation records to populate, then write them to the new zone:
sleep 6
aws acm describe-certificate --region us-east-1 --certificate-arn "$CERT" \
  --query "Certificate.DomainValidationOptions[].ResourceRecord" --output json > /tmp/val.json
python3 - "$NEW_ZONE" <<'PY'
import json,sys,subprocess
zone=sys.argv[1]; recs=json.load(open('/tmp/val.json')); seen=set(); ch=[]
for r in recs:
    if not r or r['Name'] in seen: continue
    seen.add(r['Name'])
    ch.append({"Action":"UPSERT","ResourceRecordSet":{"Name":r['Name'],"Type":"CNAME","TTL":300,"ResourceRecords":[{"Value":r['Value']}]}})
json.dump({"Changes":ch},open('/tmp/valb.json','w'))
print(subprocess.run(["aws","route53","change-resource-record-sets","--hosted-zone-id",zone,"--change-batch","file:///tmp/valb.json","--query","ChangeInfo.Status","--output","text"],capture_output=True,text=True).stdout)
PY
aws acm wait certificate-validated --region us-east-1 --certificate-arn "$CERT" && echo ISSUED
```

### 3. CloudFront — swap aliases + cert (complete cutover)
```bash
aws cloudfront get-distribution-config --id "$DIST" > /tmp/cf.json
ETAG=$(python3 -c "import json;print(json.load(open('/tmp/cf.json'))['ETag'])")
python3 - "$NEW_DOMAIN" "$CERT" <<'PY'
import json,sys
nd,cert=sys.argv[1],sys.argv[2]
d=json.load(open('/tmp/cf.json'))['DistributionConfig']
d['Aliases']={'Quantity':2,'Items':[nd,f'www.{nd}']}
vc=d['ViewerCertificate']
vc.update({'ACMCertificateArn':cert,'Certificate':cert,'CloudFrontDefaultCertificate':False,
           'SSLSupportMethod':'sni-only','CertificateSource':'acm'})
json.dump(d,open('/tmp/cfnew.json','w'))
PY
aws cloudfront update-distribution --id "$DIST" --distribution-config file:///tmp/cfnew.json --if-match "$ETAG" \
  --query "Distribution.Status" --output text
# (optional) wait until fully deployed:
aws cloudfront wait distribution-deployed --id "$DIST" && echo DEPLOYED
```

### 4. Route 53 — point the site at CloudFront
```bash
cat > /tmp/site.json <<EOF
{"Changes":[
{"Action":"UPSERT","ResourceRecordSet":{"Name":"$NEW_DOMAIN","Type":"A","AliasTarget":{"HostedZoneId":"$CF_ZONE","DNSName":"$CF_DOMAIN","EvaluateTargetHealth":false}}},
{"Action":"UPSERT","ResourceRecordSet":{"Name":"www.$NEW_DOMAIN","Type":"A","AliasTarget":{"HostedZoneId":"$CF_ZONE","DNSName":"$CF_DOMAIN","EvaluateTargetHealth":false}}}
]}
EOF
aws route53 change-resource-record-sets --hosted-zone-id "$NEW_ZONE" --change-batch file:///tmp/site.json --query ChangeInfo.Status --output text
```

### 5. API Gateway — custom domain + mapping + DNS
```bash
read TARGET ZONEID < <(aws apigatewayv2 create-domain-name \
  --domain-name "api.$NEW_DOMAIN" \
  --domain-name-configurations CertificateArn=$CERT,EndpointType=REGIONAL,SecurityPolicy=TLS_1_2 \
  --query "DomainNameConfigurations[0].[ApiGatewayDomainName,HostedZoneId]" --output text)
aws apigatewayv2 create-api-mapping --domain-name "api.$NEW_DOMAIN" --api-id "$API_ID" --stage '$default'
cat > /tmp/api.json <<EOF
{"Changes":[{"Action":"UPSERT","ResourceRecordSet":{"Name":"api.$NEW_DOMAIN","Type":"A","AliasTarget":{"HostedZoneId":"$ZONEID","DNSName":"$TARGET","EvaluateTargetHealth":false}}}]}
EOF
aws route53 change-resource-record-sets --hosted-zone-id "$NEW_ZONE" --change-batch file:///tmp/api.json --query ChangeInfo.Status --output text
```

### 5b. CORS — THE BIG GOTCHA (every cross-origin backend restricts origins)
The site calls several backends from the browser; each one allow-lists origins and **blocks the new
domain** until updated. Symptoms: `/ec2controls` shows "Could not reach control endpoint"; the contact
form silently fails. Update every one to add `https://www.$NEW_DOMAIN` + `https://$NEW_DOMAIN`.

**a) EC2-control Lambda Function URLs** (account 025581374143, us-east-1) — functions
`ec2-start-instance`, `ec2-stop-instance`, `pmagent-start-stop`. Needs `lambda:GetFunctionUrlConfig`
+ `lambda:UpdateFunctionUrlConfig` (inline policy `lambda-cors-fix` on `deployment-sse`). Script:
```bash
python3 - "$NEW_DOMAIN" <<'PY'
import json,sys,subprocess
nd=sys.argv[1]; NEW=[f"https://www.{nd}",f"https://{nd}"]
for fn in ["ec2-start-instance","ec2-stop-instance","pmagent-start-stop"]:
    cur=json.loads(subprocess.run(["aws","lambda","get-function-url-config","--region","us-east-1","--function-name",fn,"--query","Cors","--output","json"],capture_output=True,text=True).stdout or "{}")
    o=cur.get("AllowOrigins",[]); [o.append(x) for x in NEW if x not in o]; cur["AllowOrigins"]=o
    cors={k:cur[k] for k in ("AllowCredentials","AllowHeaders","AllowMethods","AllowOrigins","ExposeHeaders","MaxAge") if k in cur}
    subprocess.run(["aws","lambda","update-function-url-config","--region","us-east-1","--function-name",fn,"--cors",json.dumps(cors)],capture_output=True)
    print("updated",fn)
PY
```

**b) Contacts API backend** (`portfolio-backend` repo, `index.js` `allowedOrigins` array) — add the new
origins, push to `main` (deploys to Lambda `PortfolioSanjayContacts`).

**c) ErpAgent control Lambda** — in the **separate buildenic AWS account** (`ap-south-1`, function URL
`twlkd2yc…`); CORS is on the Function URL (not in code). Update it there (that account's creds):
```bash
aws lambda update-function-url-config --region ap-south-1 --function-name <erpagent-fn> \
  --cors "AllowOrigins=https://www.$NEW_DOMAIN,https://$NEW_DOMAIN,AllowHeaders=content-type,x-custom-auth,AllowMethods=*"
```

**d) SSE app** (`sse-realtime-app` repo, `server/server.js` CORS allowlist + `docker-compose.yml`
`VITE_APP_API_URL`) — handled in step 6.

Verify any origin with a preflight:
`curl -sS -i -X OPTIONS -H "Origin: https://www.$NEW_DOMAIN" -H "Access-Control-Request-Method: POST" <url> | grep -i access-control-allow-origin`

### 6. SSE demo (needs the EC2 box — usually the USER)
Instance `i-0a5a83de09841ef16` ("sse-realtime-app"), instance role `ec2-sse-app-role`, **no Elastic
IP** so its public IP changes on every stop/start. nginx on the box serves all hosts on 443 (default
server block → HTTP 200), so the content isn't the problem — only the **TLS cert** and the **dynamic
IP** are.

- **DNS** (Claude can do): `sse.$NEW_DOMAIN` / `sseapi.$NEW_DOMAIN` A records in the new zone →
  the box's *current* public IP, TTL 60. Get the IP from the user or the EC2 console.
- **Cert** (on the box, over SSH — Claude can't reach it): once DNS resolves and port 80 is open,
  ```bash
  sudo certbot --nginx -d sse.$NEW_DOMAIN -d sseapi.$NEW_DOMAIN --redirect -n --agree-tos -m <email>
  sudo nginx -t && sudo systemctl reload nginx
  ```
  Don't include the old `.info` names in the cert — their DNS (GoDaddy) no longer points at the box,
  so the HTTP-01 challenge for them fails.
- **IP-updater**: because the IP is ephemeral, whatever updates the A record on boot (a startup
  script on the box using the instance role, or a Lambda) must target the **new zone id** and the
  `sse`/`sseapi.$NEW_DOMAIN` record names. Confirm with the user where this lives.

### 7. Repo code — flip the domain references
```bash
cd <repo root>
grep -rln "$OLD_DOMAIN" src .env.prod
grep -rl "$OLD_DOMAIN" src .env.prod | xargs sed -i '' "s/${OLD_DOMAIN//./\\.}/${NEW_DOMAIN//./\\.}/g"
```
Covers `VITE_API_BASE_URL` (`.env.prod` + `useApi.ts` fallback) and the `sse.` demo links in the page
variants. Commit and push to `dev`, then open a PR `dev → main`. **Merging to `main` deploys** (GitHub
Actions). The `sse.` links 404 until step 6 is done, so merge once SSE is migrated (or accept that).

### 8. Verify
```bash
curl -sS -o /dev/null -w "www:  %{http_code}\n" "https://www.$NEW_DOMAIN/"
curl -sS -o /dev/null -w "apex: %{http_code}\n" "https://$NEW_DOMAIN/"
curl -sS -w "\napi:  %{http_code}\n" "https://api.$NEW_DOMAIN/contacts" | tail -c 200
echo | openssl s_client -servername "www.$NEW_DOMAIN" -connect "www.$NEW_DOMAIN:443" 2>/dev/null | openssl x509 -noout -subject
```
Expect `200` for site + apex, and JSON (`200`) for `/contacts`. A bare `GET /` on the API returns the
backend's 500 error page — that's normal, not a mapping fault.

### 9. Cleanup (optional, after confirming the new domain is solid)
- Delete the old ACM cert: `aws acm delete-certificate --region us-east-1 --certificate-arn <old-arn>` (only once nothing references it).
- Let the old domain expire at its registrar. If its DNS was hosted elsewhere (e.g. GoDaddy), nothing to tear down in AWS. If it had its own Route 53 zone, delete it after expiry.

---

## Appendix A — IAM policy `dotin-migration` (attach to user `deployment-sse`)

Required once (admin action). Route 53 + S3 are already covered by the user's base permissions.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {"Sid":"Acm","Effect":"Allow","Action":["acm:RequestCertificate","acm:DescribeCertificate","acm:ListCertificates","acm:DeleteCertificate","acm:AddTagsToCertificate","acm:ListTagsForCertificate"],"Resource":"*"},
    {"Sid":"CloudFront","Effect":"Allow","Action":["cloudfront:GetDistribution","cloudfront:GetDistributionConfig","cloudfront:UpdateDistribution","cloudfront:ListDistributions","cloudfront:CreateInvalidation"],"Resource":"*"},
    {"Sid":"ApiGwDomains","Effect":"Allow","Action":["apigateway:GET","apigateway:POST","apigateway:PATCH","apigateway:DELETE"],"Resource":["arn:aws:apigateway:us-east-1::/domainnames","arn:aws:apigateway:us-east-1::/domainnames/*"]}
  ]
}
```

Attach via console: IAM → Users → `deployment-sse` → Add permissions → Create inline policy → JSON →
paste → name `dotin-migration`. (Creating a new Route 53 **hosted zone** needs
`route53:CreateHostedZone`, which this policy does **not** grant — the user creates the zone when
registering the domain.)

A second inline policy `lambda-cors-fix` is needed for step 5b (updating Lambda Function URL CORS):
```json
{"Version":"2012-10-17","Statement":[{"Sid":"LambdaUrlCors","Effect":"Allow","Action":["lambda:ListFunctions","lambda:GetFunctionUrlConfig","lambda:UpdateFunctionUrlConfig"],"Resource":"*"}]}
```
