# SFTP + Intelligence Hub private-key auth test

Goal: get HighByte Intelligence Hub's **File connector** (SFTP protocol) to authenticate
to an SFTP server using a private key, with no password. The File connector's own UI only
exposes **Username**/**Password** fields — there is no private-key field in Designer. Key
auth instead goes through the underlying Commons VFS/JSch layer: if no password is given,
VFS looks for an identity file named exactly `id_rsa` in the directory named by the JVM
system property `vfs.sftp.sshdir`, and uses that for public-key auth.

The Hub runs as one remote node (`hbRemote1`) in a small central+remote hub cluster behind
Caddy (`compose.base.yml`). That cluster is just the base this test happens to run on — see
`compose.base.yml`/`Caddyfile` directly for how it's wired, it's not what's being tested here.

## Layout

```
sftp/
  compose.base.yml  # the base cluster this test runs on (central+remote hubs + Caddy)
  compose.yml       # this test: `include`s compose.base.yml, adds the sftp server + hbRemote1's key mount
  Caddyfile         # reverse proxy in front of the cluster
  .env              # HB_VERSION / CADDY_PORT for the base cluster
  _seed/            # seed config copied into the hub nodes on first start (central/, remote/)
  keys/             # test keypair: id_rsa (private), id_rsa.pub (public, mounted into the sftp server)
  ssh/              # copy of id_rsa, mounted into hbRemote1 at the path JAVA_TOOL_OPTIONS points to
  upload/           # sftp server's writable home dir (testfile.txt lives here)
```

## This test's additions (`compose.yml`)

- **hbRemote1** gets `./ssh` (containing `id_rsa`) mounted at `/usr/local/highbyte/sftp-keys` and
  `JAVA_TOOL_OPTIONS: -Dvfs.sftp.sshdir=/usr/local/highbyte/sftp-keys`, pointing VFS at that
  mounted key. Confirmed on startup via the log line `Picked up JAVA_TOOL_OPTIONS: ...`.
- **sftp** — `atmoz/sftp`, container name `sftp-test`, host port `2922:22`. Started with
  `command: hbuser::1001`, which creates user `hbuser` with an **empty password** — this
  disables password login entirely, so only the mounted public key works. `./keys/id_rsa.pub`
  is mounted read-only at `/home/hbuser/.ssh/keys/id_rsa.pub`; `./upload` is the user's
  writable home directory.
- `_seed/remote/intelligencehub-configuration.json` carries the actual project built while
  validating this (the `sftp` File connection + `testfile_txt` input, see below), so a fresh
  `hbRemote1` comes up with that connection/input already configured.

## Getting started

The test keypair (`keys/id_rsa`, `ssh/id_rsa`) and `upload/testfile.txt` are already
committed, so cloning and starting the stack is enough:

```bash
git clone https://github.com/taibytedx/hb-sftp-key-auth-demo.git
cd hb-sftp-key-auth-demo
docker compose up -d
```

Then jump to [Verifying the SFTP server itself](#verifying-the-sftp-server-itself-outside-the-hub)
or straight to [Configuring the Designer connection + input](#configuring-the-designer-connection--input).

### Regenerating the key (optional)

Only needed if you want to rotate to a fresh keypair instead of using the committed one:

```bash
ssh-keygen -t rsa -b 4096 -m PEM -f keys/id_rsa -N ""   # PEM format, no passphrase — JSch reads it fine
cp keys/id_rsa ssh/id_rsa
docker compose restart hbRemote1 sftp
```

## Verifying the SFTP server itself (outside the Hub)

```bash
# with key — should succeed
sftp -o StrictHostKeyChecking=no -o BatchMode=yes -i keys/id_rsa -P 2922 hbuser@localhost

# without key — should be refused (proves password auth really is off)
sftp -o StrictHostKeyChecking=no -o BatchMode=yes -P 2922 hbuser@localhost

# confirm key auth in the container's own log
docker logs sftp-test | grep "Accepted publickey"
```

The container regenerates its host keys every time it's recreated. Commons VFS doesn't
strictly verify host keys by default, so this is fine — just don't put a `known_hosts` file
under `ssh/`, or a recreated container will get rejected on host-key mismatch.

## Configuring the Designer connection + input

1. Open Designer at `http://localhost:45045/hbRemote1/config/` (or directly at `http://localhost:43555/`).
2. Create a **File** connection (already created in the seeded project):
   - Communication Protocol: `SFTP`
   - Host: `sftp` (the compose service name — hbRemote1 and sftp share the compose network)
   - Port: `22` (the container's internal port, **not** the host-mapped `2922`)
   - Username: `hbuser`
   - Password: *blank*
   - File Directory: `/upload`
3. Create a **File** input on that connection:
   - File Search Type: `Regex`, File Regex: `testfile.txt`
   - Include Metadata: on (optional, but useful for confirming the read)
4. Click **Test Input**.

**Before** `JAVA_TOOL_OPTIONS`/key mount was wired up correctly, this failed:

![Test Input - failed to authenticate](image.png)

> `Failed to connect to file protocol. Reason: Failed to authenticate the session with
> server. Ensure the credentials are correct`

**After**, with the key in place and `vfs.sftp.sshdir` pointed at it, the same test succeeds
with no password ever supplied:

![Test Input - success](image-1.png)

```json
{
  "_filename": "testfile.txt",
  "_fullPath": "/upload/testfile.txt",
  "_updateTime": "2026-12-17T18:51:32.000Z",
  "_fileSize": 46,
  "value": "test upload file Thu Dec 17 13:51:32 EST 2026\n"
}
```

This confirms private-key SFTP auth works end-to-end through the File connector, driven
entirely by the `vfs.sftp.sshdir` JVM property + a conventionally-named `id_rsa` file —
no password field is ever populated.

## Notes

- The File connector's SFTP fields are only Host/Port/Username/Password — there is **no**
  private key field in Designer itself. Key auth is implicit: leave Password blank and let
  VFS find `id_rsa` in the configured `sshdir`.
- The identity file **must** be named exactly `id_rsa` — VFS doesn't look for any other
  filename.
- `-m PEM` is required when generating the key with a modern `ssh-keygen` — without it, the
  default `OPENSSH PRIVATE KEY` format is produced, which JSch doesn't read.

## Cleanup

```bash
docker compose down        # add -v to also drop central-node-data/node-data1/node-data2/sftp volumes
```
