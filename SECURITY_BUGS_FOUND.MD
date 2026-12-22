# Общая информация

- 6 декабря я провёл аудит безопасности репозитория с помощью AI-аудитора на SourceForge (git-репозиторий от Яндекса). Критических уязвимостей нет, но есть проблемы. Здесь привожу выявленные проблемы с безопасностью. Всего 18 проблем. Правильнее было бы открыть issues, но решил сделать так.

# Средний уровень риска (3 проблемы)

## 1. race-condition

- Местоположение:

- server/src/routes/searches.ts:190

- Описание:

- Member removal is authorized outside the transaction: a manager removed concurrently can still delete other members

DELETE /api/v1/searches/:id/members/:userId performs requireSearchManagement() on the pool before BEGIN. The transaction locks the searches row (for the group-roster guard) but never re-reads the caller's own membership or role on the transaction client. If another manager concurrently removes the caller from the same search (or an admin demotes/deactivates him), any DELETE request whose authorization check already passed still executes DELETE FROM search_members for other users, because the caller's row is not part of the locked set and the searches lock is not taken by the POST /members path that re-adds him either.

Impact: A manager who just lost management access to an operation can remove other participants from it, locking them out of the search during an incident (loss of access to tasks, GPS data and the offline snapshot).

PoC: Manager M (being removed by manager N) floods DELETE /api/v1/searches/:id/members/. Requests that pass requireSearchManagement() before N's commit delete the other member's row after N's transaction finishes, so the removal of M is accompanied by arbitrary removals performed by an already-unauthorized caller.

Fix: Lock the caller's authorization inside the transaction: after SELECT ... FROM searches FOR UPDATE, re-run requireSearchManagement(req, id, client) on the same client before deleting.

Evidence: Majority of committed refute votes: real. Tally: correctness=real, reachability=real, exploit-realism=real. Reachability grounded in the recon entry cited by reachable_ref; externally reachable. Vote rationale excerpts: [correctness] Confirmed TOCTOU by code reading. DELETE /api/v1/searches/:id/members/:userId (server/src/routes/searches.ts:188-207) authorizes with requireSearchManagement(req,id) at L191, which runs requireSearchAccessForUser -> canAccessSearch (server/src/http.ts:49-56,75-79) on the shared pool with a plain unlocked SELECT against search_members, before the transaction starts. The transaction then takes 'SELE | [reachability] Reachable. The handler is a registered, externally served HTTP route: DELETE /api/v1/searches/:id/members/:userId (server/src/routes/searches.ts:188, searchRoutes registered in server/src/app.ts:106). It is authenticated (preHandler auth, token-header session) but any user holding a search-management role who is a member of the search reaches the sink; untrusted input is the path pair id/userId an | [exploit-realism] DELETE /api/v1/searches/:id/members/:userId (server/src/routes/searches.ts:188-207) authorizes with requireSearchManagement() at line 190 on the shared pool (http.ts:75-80 -> canAccessSearch SELECT over search_members) BEFORE opening the transaction; inside the transaction it takes 'SELECT id FROM searches WHERE id=$1 FOR UPDATE' (line 198) and then deletes the member (lines 204-207) plus writes M

Confidence: High

OWASP: A01:2021

CWE: CWE-367

## 2. security-misconfiguration

- Местоположение:

- infrastructure/lan-test/compose.yml:29

- Описание:

- Proxy trust disabled behind the nginx TLS terminator, so all clients share one rate-limit bucket

In the shipped LAN/training Compose stack the API is only reachable through the proxy nginx service (ports ${KUKLA_LAN_IP}:18443:443), but the server service sets TRUST_PROXY: '' and infrastructure/lan-test/nginx.conf does not pass X-Forwarded-For at all. config.ts therefore yields an empty trusted-proxy list and app.ts starts Fastify with trustProxy: false, so req.ip is always the nginx container address. Every client of the stack — all field users plus any unauthenticated LAN host — shares the same rate-limit buckets: the global 300 requests/minute limit and the 5 login attempts/minute limit configured on /api/v1/auth/login. One host sending five bad logins (or a burst of 300 requests) blocks authentication and API access for the whole deployment, and the per-IP brute-force protection the login limit is meant to provide is defeated because an attacker's attempts cannot be distinguished from a legitimate user's. The production stack does configure this correctly (docker-compose.yml sets TRUST_PROXY: 172.16.0.0/12 and infrastructure/nginx/default.conf forwards X-Forwarded-For), which shows the LAN stack's value is a misconfiguration rather than an intentional design.

Impact: Unauthenticated denial of service against the login endpoint and the whole API of the LAN/training stack; the login brute-force throttle becomes ineffective because all clients are counted as one IP.

PoC: Against a stack started from infrastructure/lan-test: for i in $(seq 1 5); do curl -sk https://<lan-ip>:18443/api/v1/auth/login -H 'Content-Type: application/json' -d '{"login":"x@y.z","password":"bad"}'; done -> the sixth attempt (including a legitimate user's correct login) returns HTTP 429 because the bucket keyed on the nginx address is exhausted for everyone.

Fix: Set TRUST_PROXY in infrastructure/lan-test/compose.yml to the proxy network/subnet (or the fixed nginx container address) and add proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for; to infrastructure/lan-test/nginx.conf, mirroring infrastructure/nginx/default.conf.

Evidence: Majority of committed refute votes: real. Tally: correctness=real, reachability=real, exploit-realism=refuted. Reachability grounded in the recon entry cited by reachable_ref; externally reachable. Vote rationale excerpts: [correctness] Confirmed in code, not refuted. infrastructure/lan-test/compose.yml:29 hard-codes TRUST_PROXY: '' (a literal, so it overrides any .env value), and server/src/config.ts:40-43 turns an empty string into [] and server/src/app.ts:32 passes trustProxy:false to Fastify. The lan-test proxy is the sole client-facing hop (infrastructure/lan-test/nginx.conf:11-16 proxy_pass http://server:8080) and it never | [reachability] Confirmed, and externally reachable. infrastructure/lan-test/compose.yml:29 sets TRUST_PROXY:''; server/src/config.ts:40-43 turns that into an empty list and server/src/app.ts:32 passes trustProxy:false to Fastify. No custom keyGenerator is registered (app.ts:52-56 registers @fastify/rate-limit with only global/max/timeWindow), so the default key is request.ip = the socket peer, i.e. the nginx con | [exploit-realism] Mechanics are accurate but the defect is not an exploitable security weakness. (1) Scope/realism: infrastructure/lan-test/compose.yml is the explicitly TEST-only, isolated-VM LAN stand (compose.yml L1-2 'TEST DATA ONLY. Run inside an isolated Linux VM... Do not forward this port... or expose to Internet'; docs/TRUENAS_LAN_TEST_RU.md and TRAINING_RU.md: synthetic data only, trusted home LAN, no por

Confidence: Medium

OWASP: A05:2021

CWE: CWE-1173

## 3. race-condition

- Местоположение:

- server/src/routes/searches.ts:160

- Описание:

- Membership authorization is checked outside the write transaction: a manager being removed can re-add himself to the search

POST /api/v1/searches/:id/members authorizes the caller with requireSearchManagement(), which runs requireSearchAccess()/canAccessSearch() as plain pool.query() SELECTs on a connection outside the write transaction. The transaction then locks only the target user row (FOR SHARE) and inserts into search_members without locking the searches row or re-reading the caller's membership. A concurrent DELETE /api/v1/searches/:id/members/:userId (which does take the searches FOR UPDATE lock and deletes the caller's search_members row) therefore does not conflict with the caller's in-flight add. The INSERT on the unique (search_id,user_id) key queues behind the uncommitted delete and commits after it, recreating the removed manager's own membership. Every sibling service in this repository (tasks/service.ts, groups/service.ts, search-closure/service.ts, field-lead/service.ts) re-checks authority under a searches FOR UPDATE lock inside the same transaction; this legacy route does not.

Impact: A search manager who is being removed from an operation keeps his membership (read access to the member list, tasks, GPS tracks and the offline snapshot) and can re-add any other user in the same window, defeating the removal that was meant to revoke his access.

PoC: Manager M sends a continuous stream of POST /api/v1/searches/:id/members {"userId":""}. Manager N concurrently issues DELETE /api/v1/searches/:id/members/ (searches row locked FOR UPDATE, search_members row deleted). Each POST whose membership check ran before N's commit passes requireSearchManagement(); its INSERT INTO search_members waits for N's transaction on the unique key and then inserts M's row again. After both commit M is a member again although the removal succeeded.

Fix: Take the searches row lock (SELECT id FROM searches WHERE id=$1 FOR UPDATE) inside the POST /searches/:id/members transaction and re-run requireSearchManagement() on that client before inserting, mirroring lockSearch() in the experimental services.

Evidence: Majority of committed refute votes: real. Tally: correctness=real, reachability=real, exploit-realism=real. Reachability grounded in the recon entry cited by reachable_ref; externally reachable. Vote rationale excerpts: [correctness] Confirmed TOCTOU in POST /api/v1/searches/:id/members (server/src/routes/searches.ts:158-187). The caller's authorization (requireSearchManagement -> requireSearchAccessForUser -> canAccessSearch membership lookup, server/src/http.ts:61-80) runs on the shared pool in autocommit mode at line 160, before BEGIN at line 163, and is never repeated inside the write transaction; the transaction only ta | [reachability] Reachable. The sink is the authenticated external HTTP endpoint POST /api/v1/searches/:id/members (server/src/routes/searches.ts:158, token-header auth), recorded in semantic-merged external_entry_points; the request body userId and path id are attacker-supplied. Inside the handler the authorization decision requireSearchManagement(req,id) (line 160) runs via pool.query outside the write transacti | [exploit-realism] Confirmed check-then-act on server/src/routes/searches.ts:158-186. The authorization decision requireSearchManagement(req,id) (line 160) runs through pool.query outside any transaction and resolves to membership in search_members (http.ts:51-59); only afterwards does the handler open its own transaction (BEGIN, line 165) and INSERT into search_members with ON CONFLICT DO NOTHING RETURNING user_id

Confidence: High

OWASP: A01:2021

CWE: CWE-367

# Низкий уровень риска (15 проблем)

## 4. cryptographic-failures

- Местоположение:

- mobile/lib/main.dart:14

- Описание:

- Mobile client persists the bearer session token in plaintext SharedPreferences

After a successful login the Flutter client stores the raw bearer JWT with SharedPreferences.setString('token', ...) (mobile/lib/main.dart:14). SharedPreferences is an unencrypted key/value file; no platform keystore, Keychain, EncryptedSharedPreferences or flutter_secure_storage is used, and the app's pubspec.yaml contains no secure-storage dependency. The same client also writes operational data (task updates, GPS tracks) into an unencrypted sqflite database (mobile/lib/storage/local_db.dart:4-5). The server session bound to that token is valid for 12 hours and can only be ended by an explicit logout, so anyone who can read the device storage (rooted device, backup extraction, malicious app with storage access, discarded/shared device) recovers a live session token for the field-management system.

Impact: A local attacker or anyone with read access to the device's app data obtains a valid 12-hour session for a search-operations user (role up to SYSTEM_OWNER) without knowing the password, and can read/search PII, GPS coordinates and task data through the API. Cached/queued field data in the unencrypted sqflite file is exposed by the same access.

PoC: 1) Log in on the Android client; 2) run adb shell run-as ru.kukla.mobile cat shared_prefs/FlutterSharedPreferences.xml (or recover the file from a local backup/rooted device); 3) read flutter.token; 4) replay it as Authorization: Bearer <token> against /api/v1/me and /api/v1/searches - the server accepts it until the 12h expiry or an explicit logout because the session row was created at login.

Fix: Store the bearer token with flutter_secure_storage (Android Keystore / iOS Keychain) instead of SharedPreferences, keep only non-sensitive preferences in SharedPreferences, and encrypt or avoid caching sensitive operational payloads in the sqflite database.

Evidence: Majority of committed refute votes: real. Tally: correctness=real, reachability=real, exploit-realism=real. Reachability grounded in the recon entry cited by reachable_ref; not externally reachable - downgraded (exploitability capped to local, severity one tier lower, floor Low). Vote rationale excerpts: [correctness] Confirmed in code. mobile/lib/main.dart:14 (LoginScreen onPressed): after api.login(...) the client calls SharedPreferences.getInstance() then sp.setString('token', api.token!), persisting the raw bearer JWT returned by POST /auth/login (mobile/lib/services/api.dart:7 stores it in Api.token; server signs it with expiresIn '12h', server/src/routes/auth.ts:35). No mitigation exists: pubspec.ya | [reachability] Sink confirmed: mobile/lib/main.dart:14 writes the 12h bearer JWT (server/src/routes/auth.ts:35) with SharedPreferences.setString('token', ...) i.e. plaintext XML in the Android app sandbox. No sanitizer/guard neutralizes it: no flutter_secure_storage / EncryptedSharedPreferences dependency in mobile/pubspec.yaml, no android:allowBackup="false" or fullBackupContent/dataExtractionRules anywhere und | [exploit-realism] Confirmed on mobile/lib/main.dart:14: after POST /api/v1/auth/login the client writes the raw bearer token with sp.setString('token', api.token!) into SharedPreferences. mobile/pubspec.yaml depends only on shared_preferences (no flutter_secure_storage / EncryptedSharedPreferences / Keychain wrapper), and there is no encryption or obfuscation layer anywhere in mobile/lib (rg for 'token' hits only m

Confidence: High

OWASP: A02:2021

CWE: CWE-312, CWE-922

## 5. sensitive-data-exposure

- Местоположение:

- mobile/lib/main.dart:14

- Описание:

- Mobile client persists the session bearer token in plaintext SharedPreferences

After a successful POST /api/v1/auth/login, the Flutter mobile client writes the returned bearer session token into Android SharedPreferences (sp.setString('token', api.token!)). SharedPreferences stores values in a plaintext XML file inside the app sandbox with no encryption, no Keystore/EncryptedSharedPreferences wrapping, and no logout/expiry cleanup: the stored token is never read back and never removed, so it stays on disk indefinitely. The AndroidManifest declares no android:allowBackup="false", no android:fullBackupContent and no android:dataExtractionRules, so the default allowBackup=true lets Android Auto Backup copy the shared_prefs file (including the bearer token) to the device's Google backup store. This contradicts the documented design (docs/ARCHITECTURE.md:45 and docs/REQUIREMENTS.md:34 state the session token is stored in the operating system credential store).

Impact: Anyone who obtains the device backup, a rooted/debuggable device image, a shared/loaned device, or physical access with adb can read a valid 12-hour bearer token for the last signed-in user and replay it against /api/v1 (no additional secret is needed; the server only checks the JWT signature and the sha256(token) session row). The stored copy is never used by the app and is never cleared, so it remains on disk (and in backups) indefinitely, extending the exposure window far beyond the app being closed.

PoC: 1) Log in on the Android client and note the plaintext token in /data/data//shared_prefs/FlutterSharedPreferences.xml (key flutter.token). 2) Either read that file with root/adb or extract it from an Auto Backup snapshot (allowBackup default true). 3) Replay: curl -H "Authorization: Bearer " https:///api/v1/me — the server accepts it until the 12h expiry because the sessions row matches sha256(token).

Fix: Store the token in EncryptedSharedPreferences (Android Keystore) or flutter_secure_storage, set android:allowBackup="false" (or exclude shared_prefs via fullBackupContent/dataExtractionRules), and delete the token on logout/expiry.

Evidence: Majority of committed refute votes: real. Tally: correctness=real, reachability=real, exploit-realism=real. Reachability grounded in the recon entry cited by reachable_ref; not externally reachable - downgraded (exploitability capped to local, severity one tier lower, floor Low). Vote rationale excerpts: [correctness] Code matches the finding exactly. mobile/lib/main.dart:14 writes the session bearer token (api.token!, set in mobile/lib/services/api.dart:7 from the /auth/login response) to SharedPreferences under key 'token' with setString, i.e. unencrypted plaintext in FlutterSharedPreferences.xml / NSUserDefaults. No sanitizer or guard exists: no flutter_secure_storage (absent from mobile/pubspec.yaml), no en | [reachability] Confirmed at mobile/lib/main.dart:14 - after a successful login the app calls SharedPreferences.getInstance() and setString('token', api.token!) with the raw JWT returned by POST /api/v1/auth/login (server/src/routes/auth.ts:35, expiresIn '12h'). No mitigation exists: mobile/pubspec.yaml has no flutter_secure_storage / EncryptedSharedPreferences dependency, there is no Keystore-backed wrapper, no | [exploit-realism] Confirmed at mobile/lib/main.dart:14: after a successful /auth/login the client does SharedPreferences.getInstance() then sp.setString('token', api.token!) - the bearer JWT (server/src/routes/auth.ts:35 signs it with expiresIn 12h) is written verbatim into the plaintext FlutterSharedPreferences.xml. There is no sanitizer on this path: pubspec.yaml has no flutter_secure_storage (or any Keychain/Enc

Confidence: High

OWASP: A02:2021

CWE: CWE-312, CWE-922

## 6. security-misconfiguration

- Местоположение:

- mobile/android/app/src/main/AndroidManifest.xml:5

- Описание:

- Android manifest leaves application backup enabled for the app that stores the bearer token in SharedPreferences

The shipped mobile/android/app/src/main/AndroidManifest.xml declares <application android:label="KuKLA" android:name="${applicationName}" android:icon="@mipmap/ic_launcher" without android:allowBackup="false", android:fullBackupContent or android:dataExtractionRules. Android's default is allowBackup=true, so the whole application data set is copied by Auto Backup / adb backup. The client stores the API token in plain SharedPreferences (SharedPreferences.setString('token', ...) in mobile/lib/main.dart) and caches searches, tasks and GPS points in an unencrypted sqflite database (mobile/lib/storage/local_db.dart). Backed-up credentials and cached personal/GPS data are therefore copied to the user's Google account/cloud and to any host with USB debugging enabled, with no encryption. No android:usesCleartextTraffic/network security configuration is declared either, while the client's default endpoint is a plain http://10.0.2.2:18080 build-time default (mobile/lib/main.dart).

Impact: Bearer token, cached personal data and GPS tracks of search participants leave the device through Android Auto Backup / adb backup, readable by anyone with access to the user's backup account or a USB-debug attached host.

PoC: Build the APK, enable USB debugging, run adb backup -f kukla.ab -apk ru.kukla.mobile (or inspect the Auto Backup payload) -> the SharedPreferences XML containing token and the kukla.db cache are included because allowBackup defaults to true.

Fix: Add android:allowBackup="false" (and an explicit android:dataExtractionRules/fullBackupContent excluding the token and database) to the application element, store the token in flutter_secure_storage/Keystore, and require HTTPS endpoints.

Evidence: Majority of committed refute votes: real. Tally: correctness=real, reachability=real, exploit-realism=real. Reachability grounded in the recon entry cited by reachable_ref; not externally reachable - downgraded (exploitability capped to local, severity one tier lower, floor Low). Vote rationale excerpts: [correctness] Confirmed as stated. mobile/android/app/src/main/AndroidManifest.xml:5 is the only element and sets neither android:allowBackup="false" nor android:fullBackupContent / android:dataExtractionRules; no backup_rules.xml / data_extraction_rules.xml exists under mobile/android, and a repo-wide search finds no allowBackup/fullBackupContent/dataExtractionRules anywhere, so the platform defa | [reachability] Factually confirmed and not neutralized: mobile/android/app/src/main/AndroidManifest.xml:5 declares <application android:label="KuKLA" ...> with no android:allowBackup="false" and no android:fullBackupContent / android:dataExtractionRules anywhere in the target (repo-wide rg for allowBackup|fullBackupContent|dataExtractionRules returns zero hits), so Android's default allowBackup=true stands and A | [exploit-realism] Confirmed on target code, not refuted. mobile/android/app/src/main/AndroidManifest.xml:5 declares with no android:allowBackup="false", no android:fullBackupContent and no android:dataExtractionRules; rg over the target finds no allowBackup/backup_rules/data_extraction_rules anywhere, and app/src/main contains only the manifest (no res/xml rules). Android's allowBackup default is true

Confidence: High

OWASP: A05:2021

CWE: CWE-922, CWE-522

## 7. security-misconfiguration

- Местоположение:

- infrastructure/scripts/backup.sh:6

- Описание:

- Database backups are written with world-readable permissions and never chmod'ed

infrastructure/scripts/backup.sh creates the archive directory with a plain mkdir -p backups (default umask 022 -> 0755) and redirects a full PostgreSQL custom-format dump of the KuKLA database (users, phone numbers, invitation hashes, search and GPS data) into backups/kukla-<timestamp>.dump without any umask, chmod or restrictive ownership. No umask is set anywhere in the script, so the resulting dump is created 0644 and the directory 0755: every local account on the host (and any service running under another uid, e.g. the nginx or other containers that mount the tree) can read the entire database. install.sh copies the whole repository (including this script and its backups directory) into /opt/kukla with cp -a, so the backups are produced inside the user-owned deployment tree, outside the 0700-protected data directories used elsewhere in the project. The rest of the project enforces owner-only permissions (sqlite/IPC dirs are chmod 0700, .env is chmod 600, init-test.sh sets umask 077), so the backup path is the only place where this policy is missing.

Impact: Any unprivileged local user or co-hosted service can read a complete, unencrypted copy of the database (personal data of missing-person searches, password hashes, invitation token hashes) and obtain data that should be restricted to the KuKLA operator account.

PoC: Run make backup (or infrastructure/scripts/backup.sh) on the deployment host, then as a different local user run ls -l /opt/kukla/infrastructure/backups (directory 0755, dump 0644) and pg_restore -l /opt/kukla/infrastructure/backups/kukla-*.dump to enumerate and restore the full database contents without any privilege.

Fix: Set umask 077 at the top of backup.sh, create the directory with install -d -m 700 (or mkdir -p then chmod 700 backups), and write the dump with umask 077/chmod 600 before the data is written; keep backups outside the repository tree that install.sh copies.

Evidence: Majority of committed refute votes: real. Tally: correctness=real, reachability=real, exploit-realism=real. Reachability grounded in the recon entry cited by reachable_ref; not externally reachable - downgraded (exploitability capped to local, severity one tier lower, floor Low). Vote rationale excerpts: [correctness] Confirmed on the code. infrastructure/scripts/backup.sh:4 does mkdir -p backups and line 6 writes the pg_dump custom-format dump of the whole PostgreSQL database via a plain shell redirection > "backups/kukla-${STAMP}.dump". Neither the script, the Makefile target (make backup -> cd infrastructure && ./scripts/backup.sh, Makefile:25-26), nor install.sh sets a restrictive umask or chmods th | [reachability] Defect confirmed in the target: infrastructure/scripts/backup.sh:4 does mkdir -p backups and :6 redirects pg_dump output into backups/kukla-${STAMP}.dump with no umask, no chmod, and no restrictive directory mode; with the default 022 umask the directory lands 0755 and the full database dump 0644 (world-readable). install.sh only chmods .env (600) and chown -Rs /opt/kukla, and the repo's | [exploit-realism] Confirmed as written. infrastructure/scripts/backup.sh:4-6 does mkdir -p backups and pg_dump ... > backups/kukla-${STAMP}.dump with no umask, no chmod, no restrictive install -m; the shell redirection creates the dump as 0666 & ~umask, i.e. 0644 under the default 022 umask, and the directory 0755. There is no sanitizer/guard on this path anywhere in the repo (no wrapper setting umask: Make

Confidence: High

OWASP: A05:2021

CWE: CWE-276, CWE-732

## 8. state-machine

- Местоположение:

- server/src/routes/searches.ts:388

- Описание:

- Legacy write routes still mutate a search after the closure workflow put it in the terminal COMPLETED state

The experimental closure workflow treats COMPLETED as a terminal state: every experimental service (field tasks, groups, field lead, contact access, closure) locks the search row and rejects work with 409 when the status is not PLANNED/ACTIVE/PAUSED, and closure revokes contact grants. The legacy write routes ignore the state machine entirely: POST /api/v1/searches/:id/members, POST /api/v1/searches/:id/tasks (server/src/routes/tasks.ts:20), POST /api/v1/searches/:id/gps (server/src/routes/gps.ts:171) and POST /api/v1/searches/:id/events (server/src/routes/events.ts:281) only call requireSearchAccess/requireSearchManagement, which check membership and role but never searches.status. A search member or manager can therefore keep appending members, tasks, GPS points and coordinator notes to an operation that was closed, and a member added after closure gains read access to the closed search's snapshot/tasks/events/GPS.

Impact: The terminal state of a closed search is not enforced by the legacy API: operational data (tasks, GPS tracks, notes, memberships) can still be added after closure, so the audit trail and the closed operation's dataset keep changing and new members can be attached to a closed operation.

PoC: 1) Close a search through POST /api/v1/search-closure/searches//close (with a confirmation or exceptionReason) so status=COMPLETED. 2) As a manager of that search call POST /api/v1/searches//members with {"userId":""} -> 200, the user becomes a member of the closed search. 3) Call POST /api/v1/searches//tasks and POST /api/v1/searches//gps -> new rows are accepted although the experimental task/group/closure APIs all return 409 for the same search.

Fix: Reject state-changing legacy operations on a non-open search (reuse the ['PLANNED','ACTIVE','PAUSED'] guard used by the experimental services, e.g. inside requireSearchManagement or per route), or explicitly document and enforce that closure is advisory only for legacy data.

Evidence: Majority of committed refute votes: real. Tally: correctness=real, reachability=real, exploit-realism=refuted. Reachability grounded in the recon entry cited by reachable_ref; externally reachable. Vote rationale excerpts: [correctness] Claim verified in code. server/src/routes/searches.ts POST /api/v1/searches/:id/members (actual lines 158-186; the finding's 388-407 is stale line drift, the quoted snippet is exact) calls requireSearchManagement(req,id) then INSERT INTO search_members ... ON CONFLICT DO NOTHING with no read of searches.status and no search row lock; DELETE .../members/:userId (lines 188-221) does take 'SELECT id | [reachability] Reachability confirmed. The legacy write handler POST /api/v1/searches/:id/members (server/src/routes/searches.ts:158) is registered unconditionally (app.ts:106 await app.register(searchRoutes)), is state-changing and token-authenticated per recon external_entry_points; it requires only a management-role session (LEADER/COORDINATOR/ADMIN+). The guard on that path is requireSearchManagement(req,i | [exploit-realism] Lens exploit-realism: the routes are reachable (POST/DELETE /api/v1/searches/:id/members, PATCH /api/v1/searches/:id; token-header auth, server/src/routes/searches.ts:158/188/85), but no realistic exploit follows. (1) The premise 'terminal COMPLETED state' is contradicted by the implementation: COMPLETED is a reversible state with an audited, coordinator-gated reopen transition (server/src/search-

Confidence: Medium

OWASP: A01:2021

CWE: CWE-840

## 9. race-condition

- Местоположение:

- server/src/routes/tasks.ts:22

- Описание:

- Task creation authorizes outside the transaction and validates the assignee's membership with an unlocked read

POST /api/v1/searches/:id/tasks checks requireSearchManagement() on the pool before BEGIN, and inside the transaction it validates the optional assignee with a plain SELECT from search_members (no FOR SHARE, no searches row lock). Both decisions can be invalidated concurrently: a manager removed from the search can still create tasks, and DELETE /api/v1/searches/:id/members/:assignee (which takes the searches lock, never taken here) can commit between the membership read and the INSERT, leaving a task assigned to a user who is no longer a member of the search.

Impact: A manager who just lost access can create tasks in the operation, and tasks can end up assigned to users who are no longer members of the search (broken assignee invariant).

PoC: Manager M floods POST /api/v1/searches/:id/tasks while another manager removes him; in parallel, DELETE /api/v1/searches/:id/members/ commits between the unlocked membership SELECT and the INSERT INTO tasks, so the created task references a non-member assignee.

Fix: Lock the searches row FOR UPDATE and re-run requireSearchManagement() on the transaction client; read the assignee membership with FOR SHARE of the search_members row before inserting the task.

Evidence: Majority of committed refute votes: real. Tally: correctness=refuted, reachability=real, exploit-realism=real. Reachability grounded in the recon entry cited by reachable_ref; externally reachable. Vote rationale excerpts: [correctness] The code description is factually accurate (POST /api/v1/searches/:id/tasks calls requireSearchManagement on the pool before BEGIN, and the assignee membership SELECT inside the transaction takes no lock), but it does not amount to a security defect. (1) The pre-transaction authorization is the codebase's uniform pattern (server/src/routes/gps.ts:20, searches.ts:87/160/190, tasks.ts:11) and is equ | [reachability] Reachable. POST /api/v1/searches/:id/tasks (server/src/routes/tasks.ts:20) is registered unconditionally in server/src/app.ts:107 (no NODE_ENV/experimental gate, unlike the field-tasks routes) and the server listens on 0.0.0.0 (server/src/index.ts:5), so it is an externally exposed HTTP route; the recon entry point (semantic-merged external_entry_points, file server/src/routes/tasks.ts line 20, me | [exploit-realism] Exploit-realism holds. POST /api/v1/searches/:id/tasks (server/src/routes/tasks.ts:20-55, registered unconditionally in app.ts:107) calls requireSearchManagement(req, searchId) at line 22, which resolves membership through pool.query() on a separate pooled connection (http.ts requireSearchAccessForUser/canAccessSearch) BEFORE pool.connect()/BEGIN (line 32). Inside the transaction there is no `SELE

Confidence: Medium

OWASP: A01:2021

CWE: CWE-367

## 10. broken-access-control

- Местоположение:

- server/src/routes/gps.ts:17

- Описание:

- GPS write endpoint lets a read-only VIEWER member inject location points into an operation

POST /api/v1/searches/:id/gps is the only state-changing legacy search route that accepts any search member: it calls requireSearchAccess() (line 19), which checks membership or organization membership, and then bulk-inserts up to 1000 gps_points rows attributed to req.user.id (line 27). Every other write on the same resource requires a role: PATCH /searches/:id, POST /searches/:id/members, DELETE /searches/:id/members/:userId, POST /searches/:id/tasks and POST /searches/:id/events all call requireSearchManagement() (membership plus managementRoles), and PATCH /api/v1/tasks/:id explicitly excludes the VIEWER role (server/src/rbac.ts canUpdateTask). The role model defines VIEWER as read-only ('Только просмотр; изменение данных запрещено', rebuild/internal/domain/rbac.go), so a VIEWER who has been added to an operation can still write location data that every member reads through GET /searches/:id/gps and GET /searches/:id/snapshot, corrupting the operational picture (search tracks are shared by design, so the injected points are trusted by all participants).

Impact: A read-only VIEWER member of an operation can forge up to 1000 location points per request (with attacker-chosen recorded_at) into the shared operation track, misleading coordinators and field teams about a participant's position.

Fix: Gate the GPS write on a role allowed to record field data (e.g. reject VIEWER explicitly, as PATCH /api/v1/tasks/:id does), or add VIEWER to a server-side read-only enforcement point instead of relying on per-route role lists.

Evidence: Majority of committed refute votes: real. Tally: correctness=real, reachability=real, exploit-realism=real. Reachability grounded in the recon entry cited by reachable_ref; externally reachable. Vote rationale excerpts: [correctness] Confirmed: POST /api/v1/searches/:id/gps (server/src/routes/gps.ts:17) only calls requireSearchAccess (gps.ts:19 -> http.ts:71/61), which grants access to any search_members row, any active member of a linked organization (http.ts:49-55 UNION search_organizations/organization_members), or any privileged role; no role check is applied to the write path. The route is registered unconditionally in pr | [reachability] Reachable. POST /api/v1/searches/:id/gps (server/src/routes/gps.ts:17) is registered unconditionally (server/src/app.ts:109) and served on 0.0.0.0 (server/src/index.ts:5) behind the nginx TLS proxy (infrastructure/nginx/default.conf), so it is an external, network-reachable HTTP entry (semantic-merged external_entry_points: gps.ts:17 http POST state_changing auth_kind token-header). The only gates | [exploit-realism] POST /api/v1/searches/:id/gps (server/src/routes/gps.ts:17-41) gates only on auth + requireSearchAccess, i.e. search_members/organization_members membership, with no role check; docs/RBAC.md declares 'VIEWER: read-only access' while only 'SEARCHER ... send GPS' is granted that write, so a low-privilege member can write. Exploit realism confirmed: (a) managers add arbitrary active users as search m

Confidence: High

OWASP: A01:2021

## 11. security-misconfiguration

- Местоположение:

- desktop/src-tauri/tauri.conf.json:23

- Описание:

- Desktop webview ships with Content Security Policy disabled ("csp": null)

The Tauri 2 configuration for the desktop client sets app.security.csp to null, which disables the Content-Security-Policy header/meta Tauri would otherwise inject into the webview. The bundled React application renders data fetched from the API (search titles, descriptions, task text, user names) into the DOM and additionally pulls Leaflet marker images from https://unpkg.com at runtime (desktop/src/main.tsx). With no CSP there is no restriction on script sources, no default-src 'self', no object-src 'none', and no protection limiting where injected markup could load or execute code, so any future markup-injection or supply-chain compromise of a remote asset executes with the full privileges of the Tauri webview. The server side sets security headers (nginx adds X-Content-Type-Options, Referrer-Policy, and the training nginx profile adds a strict CSP), which highlights that the desktop bundle intentionally has none.

Impact: Defense-in-depth is removed for a desktop application that displays remote, user-supplied content: an XSS/markup-injection or a compromised remote asset can execute arbitrary JavaScript in the webview context instead of being blocked by CSP.

PoC: Build the desktop app (npm run tauri build) and inspect the generated webview: no Content-Security-Policy meta/header is applied (csp is null). Any injected / in rendered content or a compromised unpkg asset executes without CSP restriction.

Fix: Set an explicit CSP in tauri.conf.json, e.g. "csp": "default-src 'self'; script-src 'self'; img-src 'self' data: https://unpkg.com; style-src 'self' 'unsafe-inline'; connect-src 'self' http://localhost:18080 https:; object-src 'none'; base-uri 'none'", and host the Leaflet marker assets locally instead of loading them from unpkg.com.

Evidence: Majority of committed refute votes: real. Tally: correctness=real, reachability=real, exploit-realism=real. Reachability grounded in the recon entry cited by reachable_ref; not externally reachable - downgraded (exploitability capped to local, severity one tier lower, floor Low). Vote rationale excerpts: [correctness] Factually correct. desktop/src-tauri/tauri.conf.json:23 sets app.security.csp to null; in Tauri v2 a null csp means no Content-Security-Policy is injected into the webview (neither a production CSP nor a devCsp nor asset-csp modifications are configured), so the shipped desktop webview runs with CSP disabled. No sanitizer or compensating guard exists: the Tauri builder (desktop/src-tauri/src/lib.r | [reachability] Verified desktop/src-tauri/tauri.conf.json:22-24 sets app.security.csp = null, i.e. the Tauri v2 webview (frontendDist local bundle, no remote windows, no navigation handler) is shipped with Content-Security-Policy disabled, so no script-src/worker-src/frame-ancestors restriction protects the webview that renders API data (names, titles, descriptions) and loads third-party marker images from unpkg | [exploit-realism] Config fact holds and has no compensating control: desktop/src-tauri/tauri.conf.json:23 sets app.security.csp to null for the bundled Tauri app (bundle.active=true, targets=all), desktop/index.html carries no CSP , and desktop/src-tauri/src/lib.rs is a bare tauri::Builder::default().run(generate_context!()) with no CSP injected at runtime; desktop/src-tauri/gen/schemas/capabilities.json is {

Confidence: High

OWASP: A05:2021

CWE: CWE-1021, CWE-693

## 12. state-machine

- Местоположение:

- server/src/routes/gps.ts:27

- Описание:

- Closed (COMPLETED) search still accepts GPS points, tasks, notes and new members

The closure workflow (server/src/search-closure/service.ts:80) turns a search into COMPLETED, stamps ended_at, deletes the contact grants and writes a SEARCH_CLOSED audit event, so COMPLETED is the terminal state of the search lifecycle. Every experimental service treats that state as immutable (field tasks, groups, field lead, contact access and closure all reject a non-open search with 409 'Search is not open'). The always-registered legacy routes do not: POST /api/v1/searches/:id/gps (server/src/routes/gps.ts:17-30), POST /api/v1/searches/:id/tasks (server/src/routes/tasks.ts:20-62), POST /api/v1/searches/:id/events (server/src/routes/events.ts:19-25) and POST /api/v1/searches/:id/members (server/src/routes/searches.ts:158-186) check only search membership/role and then write. A member can therefore keep appending GPS points, tasks, notes and new members to an operation that has been closed, and the new members gain read access to the closed search. This is a state-machine differential (the same invariant is enforced in one half of the code base and absent in the other half) rather than a missing feature. Caveat for triage: the closure routes themselves are only registered when NODE_ENV!'production' and KUKLA_ENABLE_EXPERIMENTAL_SEARCH_CLOSURE='true' (server/src/app.ts:123), so in a strict production configuration no search can reach COMPLETED and the terminal-state angle is not reachable there; the missing guard is still a real invariant break wherever the closure workflow is enabled.

Impact: The operational record of a closed search is not immutable: GPS tracks, tasks, notes and memberships keep growing after closure, so post-closure data cannot be distinguished from data that existed when the search was closed, and the membership/audit snapshot of a finished operation can still be changed by any member with access.

PoC: 1) Close a search through the experimental closure API (POST /api/v1/search-closure/searches/:id/close) so status=COMPLETED and ended_at is set. 2) As any search member call POST /api/v1/searches//gps with {"points":[{"lat":55,"lng":73}]} -> 200, a new gps_points row for the closed search. 3) POST /api/v1/searches//tasks -> 201, a new task on the closed search. 4) POST /api/v1/searches//members with a userId -> 200, the user is added to the closed search and can read it.

Fix: Reject every mutating legacy route with 409 when the parent search is not in PLANNED/ACTIVE/PAUSED, reusing the same open-state predicate as server/src/search-closure/service.ts:72 (or a shared helper), so the terminal state is enforced uniformly across legacy and experimental workflows.

Evidence: Majority of committed refute votes: real. Tally: correctness=real, reachability=real, exploit-realism=real. Reachability grounded in the recon entry cited by reachable_ref; externally reachable. Vote rationale excerpts: [correctness] Verified factual and a genuine state-machine inconsistency. POST /api/v1/searches/:id/gps (gps.ts:17-38) performs only auth + requireSearchAccess (membership/role check in http.ts:61-73) and then INSERTs into gps_points (gps.ts:27-28) with no read of searches.status. The same holds for POST /api/v1/searches/:id/tasks (tasks.ts:20-62, INSERT tasks), POST /api/v1/searches/:id/events writing COORDINA | [reachability] Reachable. The sink is the INSERT INTO gps_points in server/src/routes/gps.ts:27-28, inside POST /api/v1/searches/:id/gps (registered unconditionally in server/src/app.ts:109 via app.register(gpsRoutes); recon external_entry_points lists server/src/routes/gps.ts:17 as an http POST route, state_changing=true, auth_kind=token-header, params id=uuid + points[] body). Before the insert the handler run | [exploit-realism] Confirmed missing state guard on the closed-search write paths. server/src/routes/gps.ts:17-42 (POST /api/v1/searches/:id/gps) authenticates (auth) and calls requireSearchAccess, which only checks existence/membership (server/src/http.ts:61-73) and never reads searches.status; the INSERT at gps.ts:27-28 therefore accepts points into a COMPLETED search. The same omission exists in POST /searches/:i

Confidence: High

OWASP: A04:2021

CWE: CWE-841

## 13. race-condition

- Местоположение:

- server/src/routes/gps.ts:19

- Описание:

- GPS ingestion authorizes before the transaction: a member removed from a search can still write location points

POST /api/v1/searches/:id/gps checks requireSearchAccess() with pool.query() and only afterwards opens the transaction that inserts up to 1000 gps_points rows. Nothing in the transaction re-checks membership or locks the searches row, so removal of the caller from search_members (DELETE /api/v1/searches/:id/members/:userId) that commits after the check does not stop the writes. The window covers the whole insertion loop, not just the statement after the check.

Impact: A user removed from an operation can keep injecting forged GPS points into it (up to 1000 per request), polluting the location track used to coordinate the search.

PoC: Member M sends POST /api/v1/searches/:id/gps with 1000 points while manager N removes M with DELETE /api/v1/searches/:id/members/. Requests that passed requireSearchAccess() before N's commit still insert their points, so the search keeps receiving M's fabricated positions after the removal.

Fix: Re-check requireSearchAccess() on the transaction client (or lock the searches row FOR UPDATE) after BEGIN and before the insertion loop.

Evidence: Majority of committed refute votes: real. Tally: correctness=real, reachability=real, exploit-realism=real. Reachability grounded in the recon entry cited by reachable_ref; externally reachable. Vote rationale excerpts: [correctness] Confirmed check-then-act on the state-changing route POST /api/v1/searches/:id/gps (server/src/routes/gps.ts:17-41). requireSearchAccess(req,id) (gps.ts:19) runs through the shared pg Pool on a separate connection before pool.connect()/BEGIN; the transaction at gps.ts:23-39 inserts up to 1000 gps_points rows and never re-checks membership, takes no row lock on search_members, and gps_points (serve | [reachability] Reachable externally. POST /api/v1/searches/:id/gps is registered in server/src/app.ts:109 (gpsRoutes) and listed in recon semantic-merged.json external_entry_points (server/src/routes/gps.ts:17, submitGpsPoints, auth_kind token-header, state_changing). Handler flow: parseId (uuid path param) -> requireSearchAccess(req, id) at gps.ts:19, which executes on the module-level pg Pool (server/src/confi | [exploit-realism] Exploit realism confirmed. POST /api/v1/searches/:id/gps (server/src/routes/gps.ts:17-40) is registered unconditionally in app.ts and reachable with a bearer/session token. The authorization check await requireSearchAccess(req, id) (line 19) runs on the pool connection BEFORE the write transaction; the inserts (lines 23-29) run on a separate pooled client inside BEGIN..COMMIT and take no lock on

Confidence: High

OWASP: A01:2021

CWE: CWE-367

## 14. cryptographic-failures

- Местоположение:

- desktop/src/main.tsx:59

- Описание:

- Desktop (Tauri) client stores the bearer session token in plaintext localStorage

The desktop client keeps the session token in webview localStorage (desktop/src/main.tsx:59, read back at line 16 and line 164). Tauri's WebView2/WebKit localStorage is persisted unencrypted inside the user's application-data directory, and the Tauri window has CSP disabled (desktop/src-tauri/tauri.conf.json, "csp": null), so any script running in the webview context, any local process or backup tool that can read that directory, or a shared Windows account can lift a live 12h session. No OS credential store (Windows Credential Manager / keychain) is used.

Impact: Recovery of the stored kukla_token gives the attacker an authenticated session as the desktop user (up to SYSTEM_OWNER) for the remaining token lifetime: read/write access to searches, members, tasks, GPS and user administration APIs.

PoC: 1) Log in with the desktop app; 2) locate the WebView2 user-data folder (e.g. %LOCALAPPDATA%/ru.kukla.desktop/EBWebView/Default/Local Storage/leveldb) and read the kukla_token entry, or execute localStorage.getItem('kukla_token') in the webview; 3) replay it against https:///api/v1/me with Authorization: Bearer <token> - the server-side session created at login keeps it valid for 12h.

Fix: Use the OS-backed secure storage (keyring/credential manager plugin) or an encrypted store for the session token, and avoid long-lived bearer tokens in webview storage; keep a strict CSP instead of "csp": null.

Evidence: Majority of committed refute votes: real. Tally: correctness=real, reachability=real, exploit-realism=refuted. Reachability grounded in the recon entry cited by reachable_ref; not externally reachable - downgraded (exploitability capped to local, severity one tier lower, floor Low). Vote rationale excerpts: [correctness] Confirmed: desktop/src/main.tsx:59 persists the 12h bearer JWT (server/src/routes/auth.ts:35 signs with expiresIn 12h) into webview localStorage under 'kukla_token' and re-reads it at main.tsx:16/164 for every API call; no encryption, no OS-keystore use (desktop/src-tauri/Cargo.toml has only tauri, no secure-storage/keyring plugin; tauri.conf.json security.csp is null, irrelevant here), and the se | [reachability] The code defect is factually present: desktop/src/main.tsx:59 persists the bearer session token with localStorage.setItem('kukla_token',result.token) and main.tsx:16 re-reads it on every API call; the desktop client has no secure-storage use (Tauri capabilities file is empty {}, no keychain/fs plugin) and tauri.conf.json:23 sets csp:null, so the plaintext long-lived bearer token sits in the webvie | [exploit-realism] No realistic exploit path exists. The desktop/src/main.tsx line is a deliberate client-side persistence of a 12h, server-revocable bearer token (server/src/routes/auth.ts:35-41 signs with expiresIn '12h'; server/src/http.ts:13 stores only sha256(token) and deletes sessions on logout at auth.ts:150). The token never crosses a trust boundary: it is written to the Tauri webview's origin-scoped localS

Confidence: Medium

OWASP: A02:2021

CWE: CWE-312, CWE-922

## 15. sensitive-data-exposure

- Местоположение:

- desktop/src/main.tsx:59

- Описание:

- Desktop client keeps the bearer session token in browser localStorage while Tauri CSP is disabled

The deprecated but still shipped Tauri/React desktop client persists the 12-hour JWT session token in the webview's localStorage (localStorage.setItem('kukla_token', result.token)) and re-reads it on every launch. localStorage is readable by any JavaScript running in the same origin, and desktop/src-tauri/tauri.conf.json explicitly disables the Content-Security-Policy ("security": {"csp": null}), so nothing limits the impact of a script injection or a malicious dependency in the renderer; the token is also written in cleartext to the webview profile directory on disk. The token grants the full API access of the logged-in role until it expires or the user logs out.

Impact: A renderer-level script execution (or local read of the webview storage, e.g. from a backed-up user profile) yields a bearer token for the logged-in manager/admin and thus read/write access to searches, tasks, users and GPS data.

PoC: 1) Log in with the desktop client. 2) In the Tauri webview devtools (or via any injected script) run localStorage.getItem('kukla_token') -> raw JWT. 3) Replay it: curl -H "Authorization: Bearer " http://127.0.0.1:18080/api/v1/users (admin) or /api/v1/searches. Alternatively read the token out of the webview's Local Storage directory on disk.

Fix: Store the token with the OS credential store (keyring / wincred) or at minimum in a httpOnly/session-scoped mechanism, and set a restrictive CSP in tauri.conf.json instead of null.

Evidence: Majority of committed refute votes: real. Tally: correctness=real, reachability=real, exploit-realism=refuted. Reachability grounded in the recon entry cited by reachable_ref; not externally reachable - downgraded (exploitability capped to local, severity one tier lower, floor Low). Vote rationale excerpts: [correctness] Mechanism confirmed and correct as written. desktop/src/main.tsx:59 persists the bearer session token returned by /auth/login (or /auth/accept-invitation) with localStorage.setItem('kukla_token', ...); main.tsx:16 reads it back into the Authorization: Bearer header, and main.tsx:164 auto-restores the session from the same key. desktop/src-tauri/tauri.conf.json:23 sets "security": {"csp": null}, i. | [reachability] Client-side defect confirmed in code: desktop/src/main.tsx:59 persists the 12h bearer session JWT (server/src/routes/auth.ts:35, expiresIn 12h) into webview localStorage, and desktop/src/main.tsx:16/164 re-reads it; docs/ARCHITECTURE.md:45 and docs/REQUIREMENTS.md:34 explicitly require the session token to live in the OS credential store on desktop clients, so this is a genuine CWE-922-style plain | [exploit-realism] Line 59 does store the bearer token in localStorage, but there is no realistic attacker path that turns this into an exposure. (1) No untrusted external input reaches the storage: the only writer is the user's own successful login/invitation/register flow (desktop/src/main.tsx:31-60); the value stored is the session the same user just received from POST /auth/login, accept-invitation or register.

Confidence: Medium

OWASP: A02:2021

CWE: CWE-922

## 16. state-machine

- Местоположение:

- server/src/routes/gps.ts:45

- Описание:

- Legacy membership and GPS routes mutate a search after it reached the terminal COMPLETED status

When a search is closed, search-closure close() sets status='COMPLETED', ended_at and revokes every search_contact_grant, i.e. the operation is meant to be immutable afterwards (reopen() is the audited way back). Two legacy mutation endpoints ignore that terminal state: POST /api/v1/searches/:id/gps appends gps_points (with client-controlled recorded_at) to a COMPLETED search, and POST /api/v1/searches/:id/members adds a new search_members row, giving a user read access to the closed search's snapshot (members, tasks, events, gps). Neither endpoint reads searches.status; requireSearchAccess (server/src/http.ts:51-59) is purely a membership/role check. The state machine therefore has transitions out of the terminal state that bypass the reopen workflow and its audit event.

Impact: Historical evidence of a completed operation can be altered after the fact: new (possibly back-dated or future-dated) GPS points are added to a closed search's track, and new members can be attached to it and read its snapshot. The closure's access-revocation intent is partially defeated because membership is the baseline for search-scoped read access.

PoC: 1) Close search S through POST /api/v1/search-closure/searches//close (coordinator, with a field-lead confirmation or an exception reason) so S is COMPLETED. 2) As any member of S, POST /api/v1/searches//gps with {"points":[{"lat":55,"lng":73,"recorded_at":"2020-01-01T00:00:00Z"}]} -> 200 {ok:true} although the search is closed. 3) As a manager, POST /api/v1/searches//members with {"userId":""} -> 200 {added:true}; the new user can then GET /api/v1/searches//snapshot. Requires the experimental search-closure flag for step 1 (the legacy endpoints themselves are always registered).

Fix: Add an open-status guard (status IN ('PLANNED','ACTIVE','PAUSED')) to the mutating legacy endpoints POST /searches/:id/gps, POST /searches/:id/members, DELETE /searches/:id/members/:userId and PATCH /searches/:id, or move them behind a shared helper that locks the search row and rejects terminal statuses; the reopen workflow should be the only path that leaves COMPLETED.

Evidence: Majority of committed refute votes: real. Tally: correctness=real, reachability=real, exploit-realism=real. Reachability grounded in the recon entry cited by reachable_ref; externally reachable. Vote rationale excerpts: [correctness] Confirmed as described. server/src/routes/gps.ts:17 registers POST /api/v1/searches/:id/gps (preHandler auth) and the handler (lines 45-57) only does parseId + requireSearchAccess + body validation before INSERT INTO gps_points; there is no read of searches.status and no guard against a closed search. Likewise server/src/routes/searches.ts:160 (POST /members) and :186 (DELETE /members/:userId) mut | [reachability] Reachable. POST /api/v1/searches/:id/gps (server/src/routes/gps.ts:17, registered unconditionally at server/src/app.ts:109, listed in recon external_entry_points/semantic-merged as auth_kind=token-header, state_changing=true) and POST /api/v1/searches/:id/members (server/src/routes/searches.ts:158) plus DELETE /api/v1/searches/:id/members/:userId (server/src/routes/searches.ts:188) are external HT | [exploit-realism] Verified directly in code. POST /api/v1/searches/:id/gps (server/src/routes/gps.ts:17-42) authorises only requireSearchAccess() (http.ts requireSearchAccessForUser -> membership/privileged role) and then INSERTs into gps_points; it never reads searches.status. POST/DELETE /api/v1/searches/:id/members (server/src/routes/searches.ts:151, :187) authorise with requireSearchManagement() and INSERT/DELE

Confidence: High

## 17. race-condition

- Местоположение:

- server/src/routes/searches.ts:87

- Описание:

- Legacy search update authorises with an unlocked membership read and then writes in a separate transaction, so a concurrently removed manager can still modify the search

The legacy search metadata update endpoint authorises the request with requireSearchManagement() (an unlocked read of search_members/organization_members plus a role check performed on a separate pooled connection) and only afterwards opens a transaction and executes UPDATE searches. Nothing re-validates the actor's membership inside the writing transaction and the search row is never locked, so a concurrent membership removal that commits between the two steps leaves the revoked manager able to complete one more write. The same check-then-act shape is used by the other legacy mutation routes (POST /api/v1/searches/:id/events writes a COORDINATOR_NOTE audit row at server/src/routes/events.ts:21-23, POST /api/v1/searches/:id/gps inserts gps_points after requireSearchAccess at server/src/routes/gps.ts:19). By contrast, DELETE /api/v1/searches/:id/members/:userId and all experimental services take the search row lock inside the writing transaction.

Impact: A user whose search-management membership is revoked concurrently can still apply one unauthorized update to the search (title/area/description/coordinates) or write one forged audit/location record after the access decision. Impact is limited to a single stale write and does not escalate privileges (Low).

PoC: 1) Manager M is a member of search S with a management role. 2) M sends PATCH /api/v1/searches/S {"title":"x"}; the request is paused after the requireSearchAccess query at server/src/routes/searches.ts:87. 3) Another client sends DELETE /api/v1/searches/S/members/M and commits (the removal takes the search row lock, which the PATCH never takes). 4) The PATCH continues into its own transaction and the UPDATE at line 109 succeeds, so the search is modified by a user who is no longer a manager of it; the events row records M as the editor.

Fix: Move the access check inside the writing transaction and lock the search row there (SELECT ... FOR UPDATE / FOR SHARE), as the DELETE members route and the experimental services already do; alternatively re-run requireSearchAccessForUser on the transaction client immediately before the UPDATE and fail closed if the membership disappeared.

Evidence: Majority of committed refute votes: real. Tally: correctness=real, reachability=real, exploit-realism=real. Reachability grounded in the recon entry cited by reachable_ref; externally reachable. Vote rationale excerpts: [correctness] TOCTOU confirmed on the legacy PATCH handler. server/src/routes/searches.ts:87 calls requireSearchManagement(req,id) BEFORE any transaction; that helper (server/src/http.ts:75-80) resolves to requireSearchAccessForUser -> canAccessSearch (http.ts:51-59), which reads search_members / organization_members with pool.query outside the write transaction and takes no lock (no FOR UPDATE/FOR SHARE on the | [reachability] Reachability confirmed. app.patch('/api/v1/searches/:id', { preHandler: auth }, ...) at server/src/routes/searches.ts:85 is an externally exposed HTTP endpoint (registered in server/src/app.ts:106, server bound on 0.0.0.0 in server/src/index.ts:5); recon lists it as external_entry_points PATCH updateSearch, auth_kind token-header, state_changing true. The handler performs `await requireSearchMan | [exploit-realism] Confirmed in server/src/routes/searches.ts: PATCH /api/v1/searches/:id (L85) calls requireSearchManagement(req, id) at L87 with no client argument, so the membership check (http.ts:75-79 -> requireSearchAccessForUser -> canAccessSearch, http.ts:43-51) runs as an unlocked pool read outside any transaction; the handler then opens a separate client transaction (L101-104) and executes UPDATE searches

Confidence: High

## 18. race-condition

- Местоположение:

- server/src/routes/gps.ts:26

- Описание:

- GPS ingestion authorizes on a separate connection and never locks the search, so points are written after access revocation or search closure

The legacy GPS route authorizes with requireSearchAccess() (line 19) on a pooled connection, then opens a transaction (line 24) that inserts up to 1000 points without locking the searches row and without re-validating that the caller is still a member or that the search is still open. Access revocation (DELETE /api/v1/searches/:id/members/:userId, which does take the searches row lock) and SearchClosureService.close() therefore do not serialize with this write: a member whose access is revoked mid-request still commits location points, and points can be appended to an operation that has already been completed. Every experimental workflow in the same codebase that touches search-scoped state takes lockSearch() and rejects non-open searches, so this is a differential gap in the concurrency model rather than an intended design.

Impact: Operational data integrity: forged or stale location tracks are recorded for a search after the submitter lost access or after the search was closed, and they are returned to all members by GET /api/v1/searches/:id/gps and /snapshot. No direct confidentiality impact.

PoC: Authenticate as a search member. Thread A: POST /api/v1/searches/{id}/gps with {"points":[{"lat":55,"lng":73}]}. Thread B, concurrently: DELETE /api/v1/searches/{id}/members/{caller uuid} (manager) or POST /api/v1/search-closure/searches/{id}/close. A's membership check has already passed and A's transaction takes no lock on searches, so A's INSERT commits and the points are visible via GET /api/v1/searches/{id}/gps.

Fix: Perform the authorization check inside the write transaction (requireSearchAccess(req, id, client)) and take SELECT status FROM searches WHERE id=$1 FOR UPDATE, rejecting statuses outside PLANNED/ACTIVE/PAUSED, before inserting points.

Evidence: Majority of committed refute votes: real. Tally: correctness=refuted, reachability=real, exploit-realism=real. Reachability grounded in the recon entry cited by reachable_ref; externally reachable. Vote rationale excerpts: [correctness] The check-then-act shape is real (server/src/routes/gps.ts:19 authorizes via pool.query outside the tx opened at :22-24; the inserts at :26-31 take no lock on searches/search_members), but no security invariant is actually violated. (1) Search closure is never a write gate anywhere in this codebase: requireSearchAccessForUser (server/src/http.ts:61-73) checks only existence/membership, not status, | [reachability] Reachable authenticated HTTP endpoint: POST /api/v1/searches/:id/gps is registered unconditionally in server/src/app.ts:109 (gpsRoutes, no feature flag) and is listed as an external entry point (semantic-merged.json external_entry_points: server/src/routes/gps.ts:17 submitGpsPoints, auth_kind token-header). The handler authorizes on the shared pool at gps.ts:19 (requireSearchAccess(req, id) with n | [exploit-realism] Confirmed TOCTOU in POST /api/v1/searches/:id/gps (server/src/routes/gps.ts:17-41). Authorization runs via requireSearchAccess(req,id) with no client argument, i.e. pool.query on a pooled connection outside the write transaction (server/src/http.ts:71-73, canAccessSearch uses pool.query at http.ts:57). The subsequent BEGIN..INSERT loop runs on a freshly checked-out client (gps.ts:24-38) with no SE

Confidence: Medium

OWASP: A04:2021

CWE: CWE-367
