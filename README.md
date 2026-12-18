# SubTrack Releases

Official public release distribution repository for **SubTrack** (installers, `SHA256SUMS.txt`, update manifest `latest.json`, and Ed25519-signed platform recognition rule bundles `rules-latest.json`).

- **Source code** is maintained separately in a private repository; this repository contains **no application source history**.
- **Auto-update mirror priority**:
  1. `cnb.cool/a1meon/subtrack-releases`
  2. `gitee.com/a1meon_admin/subtrack-releases`
  3. `github.com/a1meon/subtrack-releases`
- **Integrity & Authenticity**: Every manifest (`latest.json`, `SHA256SUMS.txt`) and rule bundle (`rules-latest.json`) published under Releases is accompanied by a detached **Ed25519** signature (`.sig`) verified against the public key embedded in the SubTrack client before any rule load or update installation.
