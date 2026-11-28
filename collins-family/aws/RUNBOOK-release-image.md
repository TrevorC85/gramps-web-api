# Runbook: switch the live site to our image (tree link lines)

For `https://collinsfamilytree.net` (stack `collins-family-gramps`, instance
`collins-family-gramps-1`, bucket `collins-family-gramps-491141537355-backup`, us-west-2).
Release record: `../image/RELEASES.md`. Run from FROG-PC PowerShell with profile `collins`.
Downtime: the backup (seconds) and one restart (~30-60 s). Nothing is deleted on the server.
Done three times on 2026-11-19 (10:50, 13:32 and 19:16 CST); see the logs at the end. For a new
release, put its tag, image ID, tarball and sha256 from RELEASES.md in step 0 and step 4.

## 0. Session

```powershell
$env:AWS_PROFILE = "collins"; $env:AWS_REGION = "us-west-2"
aws sts get-caller-identity --query Account --output text        # 491141537355; else: aws login --profile collins --region us-west-2
$bucket   = "collins-family-gramps-491141537355-backup"
$instance = "collins-family-gramps-1"
$tag      = "grampsweb-collins:26.11.2-3103b90-d7bb47e"
$imageId  = "sha256:092bd18b48d9272446590d7816781e3313ef64cf8ae77f66a6d254c5ba89411c"   # config digest (RELEASES.md)
$tgz      = "C:\Users\frog\collins-release\grampsweb-collins-26.11.2-3103b90-d7bb47e.tgz"
$tgzSha   = "0898d7f97f2b6e1d0f4d1838dcbb7f2122a0883ad1fd7f7cb4b9648d2ac2ad63"
$repoSha  = "<40-char SHA of collins-family in TrevorC85/gramps-web-api to deploy>"
$imgKey   = "images/grampsweb-collins-26.11.2-3103b90-d7bb47e.tgz"
(Get-FileHash $tgz -Algorithm SHA256).Hash.ToLower() -eq $tgzSha    # must be True
```

## 1. Nightly backup and site before the change

```powershell
aws s3api head-object --bucket $bucket --key backups/latest.tgz --query "[LastModified,ContentLength]" --output text
```
The timer runs at 03:30 America/Chicago with up to 15 min random delay, so `LastModified` should be
today between 09:30 and 09:45 UTC (03:30-03:45 CST). Older than today = the nightly backup failed:
look at `journalctl -u gramps-backup` on the server (step 3) before going on.

```powershell
curl.exe -s -o NUL -w "%{http_code}`n" https://collinsfamilytree.net/                 # 200
curl.exe -s -o NUL -w "%{http_code}`n" https://collinsfamilytree.net/api/metadata/    # 401 (login needed)
```

## 2. Upload the image with a temporary bucket key

```powershell
$k = (aws lightsail create-bucket-access-key --bucket-name $bucket --output json | ConvertFrom-Json).accessKey
Start-Sleep 10
$env:AWS_ACCESS_KEY_ID = $k.accessKeyId; $env:AWS_SECRET_ACCESS_KEY = $k.secretAccessKey
Remove-Item Env:AWS_PROFILE
aws s3 cp $tgz "s3://$bucket/$imgKey" --region us-west-2 --only-show-errors
aws s3api head-object --bucket $bucket --key $imgKey --region us-west-2 --query ContentLength   # 485268328
Remove-Item Env:AWS_ACCESS_KEY_ID, Env:AWS_SECRET_ACCESS_KEY; $env:AWS_PROFILE = "collins"
aws lightsail delete-bucket-access-key --bucket-name $bucket --access-key-id $k.accessKeyId
aws lightsail get-bucket-access-keys --bucket-name $bucket --query "length(accessKeys)"      # 0
$k = $null
```
The image tarball (0.49 GB) fits the 5 GB bucket plan; delete it after a later release.

## 3. Get onto the server

Either the browser SSH (Lightsail console → instance → Connect, the documented way), or from the PC
with temporary SSH credentials, opening port 22 to this PC only for the session:

```powershell
$myIp = (Invoke-RestMethod https://checkip.amazonaws.com).Trim()
aws lightsail open-instance-public-ports --instance-name $instance --port-info "fromPort=22,toPort=22,protocol=TCP,cidrs=$myIp/32,cidrListAliases=lightsail-connect"
$d = (aws lightsail get-instance-access-details --instance-name $instance --protocol ssh --output json | ConvertFrom-Json).accessDetails
$kd = New-Item -ItemType Directory -Force "$env:TEMP\ls-ssh"
Set-Content "$kd\key" $d.privateKey -NoNewline; Set-Content "$kd\key-cert.pub" $d.certKey -NoNewline
icacls "$kd\key" /inheritance:r /grant:r "$($env:USERNAME):R" | Out-Null
$ssh = @("-i", "$kd\key", "-o", "CertificateFile=$kd\key-cert.pub", "-o", "StrictHostKeyChecking=accept-new", "$($d.username)@$($d.ipAddress)")
ssh @ssh "sudo docker ps --format '{{.Names}} {{.Image}} {{.Status}}'"
```
The certificate is valid for a short time; run `get-instance-access-details` again if refused.

## 4. On the server: fresh backup, new deploy scripts, switch

`update.sh <sha>` would also re-run the whole bootstrap (packages, restart). The release only needs
the new scripts, so fetch and check out the pinned commit the same way update.sh does, then switch
(one restart):

```bash
set -euo pipefail
SHA=<repoSha>
sudo /opt/gramps-web/collins-family/aws/backup-s3.sh               # fresh backup -> backups/latest.tgz
# core.fileMode=false: bootstrap chmods the scripts to 0755; before commit 9368d53 git saw that
# as local changes and refused the checkout
G="sudo git -C /opt/gramps-web -c core.fileMode=false"
$G fetch -q --depth 1 origin "$SHA"
test "$($G rev-parse FETCH_HEAD)" = "$SHA"
$G checkout -q --detach FETCH_HEAD
test "$($G rev-parse HEAD)" = "$SHA"
sudo chmod 0755 /opt/gramps-web/collins-family/aws/*.sh
sudo sed -i "s|^REPO_BRANCH=.*|REPO_BRANCH='$SHA'|" /etc/gramps-web/env
sudo /opt/gramps-web/collins-family/aws/update.sh image use \
  grampsweb-collins:26.11.2-3103b90-d7bb47e \
  s3://collins-family-gramps-491141537355-backup/images/grampsweb-collins-26.11.2-3103b90-d7bb47e.tgz \
  0898d7f97f2b6e1d0f4d1838dcbb7f2122a0883ad1fd7f7cb4b9648d2ac2ad63 \
  sha256:092bd18b48d9272446590d7816781e3313ef64cf8ae77f66a6d254c5ba89411c
sudo /opt/gramps-web/collins-family/aws/update.sh image status
```
Copy the fresh backup to the PC as a second copy before the switch (the switch's own backup
replaces `latest.tgz`): `aws s3 cp "s3://$bucket/backups/latest.tgz" "C:\Users\frog\collins-release\pre-release-latest.tgz"`.

`switch-image.sh` checks the tarball's sha256 and the loaded image ID (else nothing changes),
backs up again, restarts, waits for the API and checks the container runs the new image; if not,
it switches back to the previous image by itself.

## 5. Checks

From the server: `sudo docker ps`, `sudo docker logs --tail 50 grampsweb`.
From the PC:
```powershell
curl.exe -s -o NUL -w "%{http_code}`n" https://collinsfamilytree.net/                          # 200
curl.exe -s -o NUL -w "%{http_code}`n" https://collinsfamilytree.net/api/metadata/             # 401
curl.exe -s -o NUL -w "%{http_code}`n" "https://collinsfamilytree.net/api/childref-confidence/?person=I0009&generations=2"  # 401 (new endpoint exists, needs login)
```
In the browser:
- **Owner** (trevor): Family Tree → Ancestor Tree of I0009 (the person with a birth and an
  adoptive family): coloured lines, legend, one line to the parent who is in both families; hover
  shows "Also: Birth — 2nd parent family …". Lists and search still work.
- **Guest** (a Guest-role account; create a temporary one under Settings → Users if none, delete it
  afterwards): private people (e.g. living relatives marked private) are not listed or searchable and
  do not appear as cards in the tree; links to them are not drawn.

## 6. Rollback (any time)

```bash
sudo /opt/gramps-web/collins-family/aws/update.sh image rollback   # back to the official 26.11.2 image
sudo /opt/gramps-web/collins-family/aws/update.sh image status
```
No data restore is needed (same database format). To also undo data changes since the release:
`sudo /opt/gramps-web/collins-family/aws/restore-s3.sh latest` restores the backup in the bucket
(the one taken by the switch), or upload `pre-release-latest.tgz` as `backups/latest.tgz` first.

## 7. Close up

```powershell
aws lightsail put-instance-public-ports --instance-name $instance --port-infos `
  "fromPort=80,toPort=80,protocol=TCP,cidrs=0.0.0.0/0,ipv6Cidrs=::/0" `
  "fromPort=443,toPort=443,protocol=TCP,cidrs=0.0.0.0/0,ipv6Cidrs=::/0" `
  "fromPort=443,toPort=443,protocol=UDP,cidrs=0.0.0.0/0,ipv6Cidrs=::/0" `
  "fromPort=22,toPort=22,protocol=TCP,cidrListAliases=lightsail-connect"
aws lightsail get-instance-port-states --instance-name $instance --output table   # 22: lightsail-connect only
icacls "$env:TEMP\ls-ssh\key" /grant:r "$($env:USERNAME):F" | Out-Null   # the key was made read-only
Remove-Item -Recurse -Force "$env:TEMP\ls-ssh"; $d = $null
aws lightsail get-bucket-access-keys --bucket-name $bucket --query "length(accessKeys)"   # 0
```
Put the deployed `$repoSha` in `samconfig.toml` (`RepoBranch`) so a rebuilt server uses the same
scripts; keep `GrampsWebImage` empty there (see README, "Rebuilt server").

## Log of the release on 2026-11-19 (times CST)

- 10:27 nightly backup check: `backups/latest.tgz` written 03:30:58 (timer ran 03:30:24, OK).
- 10:46 image uploaded with a temporary bucket key (485,268,328 bytes); key deleted, 0 keys left.
- 10:47 port 22 opened to the PC's /32 next to `lightsail-connect`; fresh backup 10:47:55
  (sha256 e10a0b17…), copied to the PC as `pre-release-latest-2026-11-19.tgz`.
- 10:48 checkout refused (mode-only local changes from bootstrap's chmod); fixed in 9368d53 and
  checked out with `core.fileMode=false` + chmod.
- 10:49 first `use` refused before any change: the image ID given was the build box's manifest
  digest; the server's ID is the config digest (now in RELEASES.md).
- 10:50-10:51 `use` with the config digest: backup, restart, health OK, container on our image.
- 10:52-10:55 checks: site 200, API 401 without login, owner tree of I0009 (one line to the
  shared parent, legend, no overlaps), people list; temporary Guest account: 993 of 1005 people,
  none of the 12 private people or 3 private families in any API response, private person page
  "Not Found". Temporary account deleted.
- 10:57 port 22 back to `lightsail-connect` only, SSH key files deleted.

## Log of the release on 2026-11-19, 26.11.2-5c640ab-0066f1c (guest first names; times CST)

- 13:16 API and frontend commits pushed from FROG-PC (no force); scripts commit `7d37048`.
- 13:28 image uploaded with a temporary bucket key (471,702,615 bytes); key deleted, 0 keys left.
- 13:30 port 22 opened to the PC's /32; fresh backup, copied to the PC as
  `pre-release-latest-2026-11-19-guestfn.tgz` (sha256 938ebf62…); checkout of `7d37048`,
  `REPO_BRANCH` set, request cache cleared.
- 13:32 `use`: backup, restart, health OK, both containers on the new image with
  `GRAMPSWEB_LIVING_FIRST_NAME_ONLY=True`.
- Checks: guest sees 1005 people incl. 12 first-name stubs, "Hidden" relation on the living
  children's families, guest crawl with no code leaks; owner sees full data. Port 22 back to
  `lightsail-connect` only, SSH key files deleted; `samconfig.toml` RepoBranch `7d37048`.

## Log of the release on 2026-11-19, 26.11.2-ad586bb-1c78d2f (guest home person; times CST)

- 19:10 session OK; latest backup 13:32 (taken by the previous switch; nightly runs at 03:30).
- 19:11-19:12 image uploaded with a temporary bucket key (517,984,677 bytes); key deleted, 0 keys left.
- 19:12 port 22 opened to the PC's /32; 19:13 fresh backup (sha256 7d8d5a93…); checkout of
  `ad586bb`, `REPO_BRANCH` set. 19:14 backup copied to the PC as
  `pre-release-latest-2026-11-19-guesthome.tgz` (first download was interrupted, redone, sha OK).
- 19:15-19:16 `use`: backup, restart, health OK (container started 19:16:32), both containers on
  the new image with `GRAMPSWEB_GUEST_HOME_PERSON=I0016` and `GRAMPSWEB_LIVING_FIRST_NAME_ONLY=True`.
- 19:17 port 22 back to `lightsail-connect` only, SSH key files deleted, 0 bucket keys;
  `samconfig.toml` RepoBranch `ad586bb`.
- 19:18-19:25 checks: `/api/metadata/` gives `guest_home_person` I0016 to guest, none to owner;
  guest dashboard, tree and home button on James (I0016), no Set Home Person, 0 page errors; owner
  home unchanged and changeable; guest crawl 1025 people, the same 12 stubs, no code leaks.

## Log of the release on 2026-11-20, 26.11.2-518761c-6ae7bc0 (map ancestors; times CST)

- 10:10 session renewed (`aws login`); nightly backup written 03:45 (OK); 0 bucket keys, port 22
  `lightsail-connect` only; site 200, API 401. Frontend pushed f89b80b..6ae7bc0 (no force); API
  518761c was already on origin.
- 10:11 tarball assembled on the PC, sha256 OK. 10:14-10:15 uploaded with a temporary bucket key
  (517,983,775 bytes); key deleted, 0 keys left.
- 10:15 port 22 opened to the PC's /32; 10:16 fresh backup (sha256 49fb137a…), checkout of
  `518761c`, `REPO_BRANCH` set; backup copied to the PC as
  `pre-release-latest-2026-11-20-ancestors.tgz` (sha OK).
- 10:17-10:19 `use`: backup, restart, health OK (container started 10:18:54), both containers on
  the new image with `GRAMPSWEB_GUEST_HOME_PERSON=I0016`, `GRAMPSWEB_LIVING_FIRST_NAME_ONLY=True`;
  no errors in the log. 10:19 port 22 back to `lightsail-connect` only, SSH key files deleted,
  0 bucket keys.
- 10:20-10:28 checks: `/api/people/x/ancestor-places` 401 without login; guest leak scan of the
  new endpoint (17 roots, 13 private living people) 0 problems; Playwright desktop and phone as
  guest and trevor from I0016, I0001, I0006: switch, All/3 generations, legend, popups, 0 page
  errors. James (I0016), All: 958 ancestors, 256 places on the map (guest 255), 19 places without
  coordinates.

## Log of the release on 2026-11-20, 26.11.2-518761c-0698365 (map dot sizes; times CST)

- 12:26 state check: live healthy on 26.11.2-518761c-6ae7bc0, 0 bucket keys, port 22
  `lightsail-connect` only. API unchanged (image backend and server scripts stay at `518761c`).
- 12:36 frontend pushed 6ae7bc0..0698365 (no force). 12:36-12:37 image uploaded with a temporary
  bucket key (517,959,037 bytes, sha256 01e2398d…); key deleted, 0 keys left.
- 12:37 port 22 opened to the PC's /32; 12:38 fresh backup (sha256 c115198b…), checkout of
  `518761c`; backup copied to the PC as `pre-release-latest-2026-11-20-dotsize.tgz` (sha OK).
- 12:39-12:40 `use`: backup, restart, health OK (container started 12:40:30), both containers on
  the new image with `GRAMPSWEB_GUEST_HOME_PERSON=I0016`, `GRAMPSWEB_LIVING_FIRST_NAME_ONLY=True`;
  no errors in the log. 12:41 port 22 back to `lightsail-connect` only, SSH key files deleted,
  0 bucket keys; site 200, API 401.
- 12:42-12:48 checks: Germany dot 19 events for owner and guest; guest 692 vs owner 702 events,
  the 10 hidden all privacy-related; leak scan 0 problems; `guest_home_person` I0016 for guest
  only. Playwright desktop and phone as guest and trevor: regular map (Europe, North America,
  Germany popup, zoom), OHM labels, Show ancestors I0016 over Germany (19, Generation 6), 0 page
  errors.

## Log of the config change on 2026-11-21, Caddy access log (no image change; times CST)

- 2026-11-20 23:13-23:16 `log` block added to `Caddyfile` (JSON to `/data/access.log`, roll
  10 MiB, keep 5, 2160h); `caddy adapt`, `validate`, `fmt` with Caddy v2.11.9 OK; commit
  `c38c799` pushed d1a1078..c38c799 (no force). The PC's AWS session had expired, so the server
  part waited.
- 08:00 done from the agent box with the Lightsail connector (IAM user
  grokbot-collinsfamilytree) instead of the PC. Port states read first (80/tcp, 443/tcp,
  443/udp open to all; 22 `lightsail-connect` only). Port 22 opened to one box address /32 plus
  `lightsail-connect`; temporary SSH certificate from `GetInstanceAccessDetails` (valid
  13 minutes). The box's outbound address rotates per connection, so one SSH ControlMaster
  connection carried all commands.
- 08:02 on the server: `Caddyfile.bak-2026-11-20` saved; c38c799 fetched; new file checked with
  the server's Caddy image (`caddy adapt`); written in place (`cat new > Caddyfile`, same inode,
  so the single-file bind mount sees it), `git add` then `checkout --detach` c38c799 (inode
  kept, tree clean), `REPO_BRANCH` set to c38c799. Container and host file identical;
  `caddy reload` OK. Caddy not restarted (still started 2026-11-20 12:40), images unchanged
  (grampsweb on `26.11.2-518761c-0698365`).
- 08:02 checks: site 200 from inside and outside, certificate valid to 2027-02-16, API 401;
  `/srv/gramps/caddy/data/access.log` (root, 0600) grew 3 -> 6 lines with test requests, entries
  JSON (`http.log.access.log0`, no cookie or authorization headers).
- 08:03 ports put back exactly (`PutInstancePublicPorts`: 80/tcp, 443/tcp, 443/udp open to all;
  22 `lightsail-connect` only), checked with `GetInstancePortStates`; port 22 unreachable from
  the box; temporary key, certificate and host-key files deleted on the box. No bucket key, no
  extra backup (the nightly backup ran 03:44).

## Log of the release on 2026-11-28, 26.11.2-518761c-8c52284 (merged map dots; times CST)

- 09:13 state check: site 200, API 401, live image 26.11.2-518761c-0698365, 0 bucket keys,
  port 22 `lightsail-connect` only. Nightly backup `backups/latest.tgz` from 03:40 CST
  (239,861,082 bytes). Image already built on the box; tarball
  `grampsweb-collins-26.11.2-518761c-8c52284.tgz` 527,498,301 bytes, sha256 8a647559ccaa….
  Frontend commits 609c22f3 and merge 8c522843 were on the local `collins-family` branch.
  `git push` to TrevorC85/gramps-web failed: Cursor GitHub is connected for API tools, but
  the box `git`/`gh` has no credentials. The commits remain local (see issues).
- 09:18 temporary Lightsail bucket key created. Bucket was 2,750,759,514 bytes (2.562 GiB).
  Deleted only the oldest image tarball, `images/grampsweb-collins-26.11.2-3103b90-d7bb47e.tgz`
  (485,268,328 bytes). Kept live 0698365 and rollback 6ae7bc0. Uploaded the new tarball
  (ContentLength 527,498,301, match). Bucket after upload: 2,792,989,487 bytes (2.601 GiB).
- 09:25 port 22 opened to the box sticky egress-proxy address 158.41.155.26/32 plus
  `lightsail-connect` (direct box egress rotates per connection; SSH used HTTP CONNECT via
  127.0.0.1:8791 and one ControlMaster). Temporary certificate from `GetInstanceAccessDetails`.
- 09:26-09:27 fresh backup (app stopped briefly): `backups/latest.tgz` 241,541,065 bytes,
  sha256 5275262a484bc0a785f00612e884bd890e23b7a6a4d648ea030022b49132544d, copied to the box
  as `pre-release-latest-2026-11-28-dotmerge.tgz` (sha OK). Server scripts left at `c38c799`
  (Caddy access log); not checked out to 518761c.
- 09:27-09:30 `update.sh image use`: backup (same sha256), restart, health OK. Containers
  started 09:29:47 CST; gunicorn listening 09:30:08 CST. Both grampsweb and celery on
  `26.11.2-518761c-8c52284` (config digest sha256:acba72a3…, labels backend 518761ca, frontend
  8c522843). `PREV_GRAMPSWEB_IMAGE=26.11.2-518761c-0698365`. Guest settings unchanged
  (`GRAMPSWEB_GUEST_HOME_PERSON=I0016`, `GRAMPSWEB_LIVING_FIRST_NAME_ONLY=True`). No celery
  errors. Site 200, API 401.
- 09:30–09:32 ports put back exactly (`PutInstancePublicPorts`: 80/tcp, 443/tcp, 443/udp open
  to all; 22 `lightsail-connect` only), checked with `GetInstancePortStates`. Bucket key
  deleted (0 remaining). SSH ControlMaster closed; temporary key, certificate, known_hosts,
  and the connector result files shredded on the box.
- 09:32-09:41 live checks, Playwright as guest and trevor on desktop (1400×900) and phone
  (412×915): Trevor ancestor view at 44.7425, -65.5186 is one 102-event dot with place
  subheadings (Acadie, Canada; Port-Royal, Acadie, Nova Scotia, Canada; Acadie, Nova Scotia,
  Canada). Owner regular map is one 105-event "Port-Royal · Acadie" dot with place
  subheadings and Show-place buttons. Guest ancestor view matches the 102-event merged
  popup. Site 200. Tree (guest, James I0016) and people/events lists work; owner person
  page for I0001 is fine. Screenshots under
  `/workspace/release-xfer/dotmerge/live-verify/`.

## Log of the release on 2026-11-28, 26.11.2-518761c-a6c5a75 (full place names; times CST)

- 09:45-09:46 image built on the box as `grampsweb-collins:26.11.2-518761c-a6c5a75`
  (config digest sha256:e2adf4bc69af71ffbb99b316e84f76d591b95e6138c30b2ceedf6aaf4203f5cc,
  1,304,518,907 bytes unpacked). Tarball
  `grampsweb-collins-26.11.2-518761c-a6c5a75.tgz` 527,481,384 bytes, sha256 429ae5baf1a5….
  Frontend commit `a6c5a751` (parent `8c522843`) was fast-forwarded onto the local
  `collins-family` branch in `/workspace/release-fe`. `git push` to TrevorC85/gramps-web
  and TrevorC85/gramps-web-api still cannot upload new objects: Cursor GitHub is connected
  as @TrevorC85 for API tools, but there is no blob/tree/commit/push tool, and
  `create_branch` needs a SHA already on GitHub. Recreating commits would change SHAs
  (forbidden). `8c522843`, `a6c5a751`, and API docs `f0f7052` remain local (see issues).
- After the tarball: temporary Lightsail bucket key created. Deleted only the oldest image
  tarball, `images/grampsweb-collins-26.11.2-5c640ab-0066f1c.tgz` (471,702,615 bytes).
  Kept live `8c52284` and rollback `0698365`; `6ae7bc0` and `ad586bb` also kept. Uploaded
  the new tarball (ContentLength 527,481,384, match). Bucket after the image upload:
  2,850,448,239 bytes (2.655 GiB).
- Port 22 opened to the box sticky egress-proxy address 158.41.155.26/32 plus
  `lightsail-connect` (direct box egress rotates per connection; SSH used HTTP CONNECT via
  127.0.0.1:8791 and one ControlMaster). Temporary certificate from `GetInstanceAccessDetails`.
- 09:48 fresh backup (app stopped briefly): `backups/latest.tgz` 241,640,438 bytes,
  sha256 5ec797661d94e0a99e4c2c4bd86f75ca20a9dccd2f9c1c58efc4f9ee194577b5, copied to the box
  as `pre-release-latest-2026-11-28-placedisplay.tgz` (sha OK). This digest differs from the
  09:27 8c52284 backup (241,541,065 bytes, sha256 5275262a…) because the Genealogy writer
  kept editing the tree; we did not change site data. Server scripts left at `c38c799`
  (Caddy access log); not checked out to 518761c.
- 09:50-09:51 `update.sh image use`: backup (same sha256 5ec79766…), restart, health OK.
  Containers started 09:50:57 CST; gunicorn listening 09:51:16 CST; health OK 09:51:20–09:51:21.
  Both grampsweb and celery on `26.11.2-518761c-a6c5a75` (config digest sha256:e2adf4bc…,
  labels backend 518761ca, frontend a6c5a751). `PREV_GRAMPSWEB_IMAGE=26.11.2-518761c-8c52284`.
  Guest settings unchanged (`GRAMPSWEB_GUEST_HOME_PERSON=I0016`,
  `GRAMPSWEB_LIVING_FIRST_NAME_ONLY=True`). No celery errors. Site 200, API 401.
- Shortly after 09:51 ports put back exactly (`PutInstancePublicPorts`: 80/tcp, 443/tcp,
  443/udp open to all; 22 `lightsail-connect` only), checked with `GetInstancePortStates`.
  Bucket key deleted (0 remaining). SSH ControlMaster closed; temporary key, certificate,
  known_hosts, and the connector result files shredded on the box. After `latest.tgz` was
  replaced, the bucket was 2,850,547,612 bytes (2.655 GiB).
- 09:52–10:17 live checks, Playwright as guest and trevor on desktop (1400×900) and phone
  (412×915). I0004 shows "Philadelphia, Philadelphia County, Pennsylvania, United States"
  (and death "New Jersey, United States") for owner and guest, desktop and phone. I0226
  shows "New Brunswick, Canada" and "Springfield, Hampden County, Massachusetts, United
  States". Events table Place column shows full names (Woodbury, Litchfield County,
  Connecticut; Champlain, Québec, Canada; Port-Royal, Acadie, Nova Scotia, Canada; Salem,
  Essex County, Massachusetts, United States). Guest event page E3647 Date/Place is
  "Oregon Township, Washington County, Iowa, United States". People table default columns
  are Gramps ID, surname, given name, birth/death dates, and last changed (birth/death
  place columns exist in the code but are not shown by default). Map dots still merge:
  owner regular map one 112-event "Port-Royal · Acadie" dot; ancestor view one 109-event
  combined Port-Royal / Acadie dot (counts rose from 105/102 since the morning 8c52284
  check because the Genealogy writer added events). Owner ancestor tree for I0004 and
  guest tree are OK; compact tree cards stay short. Site 200. Screenshots under
  `/workspace/release-xfer/placedisplay/live-verify/`.
