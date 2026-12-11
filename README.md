# Video integrity hashes in the CMS console and the RPF dashboard

The M-NVR seals every recorded segment (SHA-256 of the file, Ed25519 signature, chained to the camera's previous seal).
Until now the bridge did not send those seals, so the CMS and RPF only showed checksums they computed themselves.
Now the seal travels with every segment, the CMS verifies and keeps it, and both UIs show it where the checksums were.

## Where the files go
- `control-room/...`  -> merge into IPVSS-Split-main/control-room/  (same relative paths)
- `train/bridge/...`  -> merge into the train code (the sc_code root, i.e. the folder that contains bridge/ and mnvr/)

## Apply
1. Copy the files over, check with md5sum -c MD5SUMS (run inside this folder).
2. Train PC: restart the bridge.            (no M-NVR change, no new setting; optional SEAL_WAIT_S, default 100)
3. Control-room PC: restart CMS + RPF.      (migration 016 runs by itself on start; it only ADDS columns + one SQL function, no new table)
   If the RPF logs in as the limited role `rpf_app`, the migration grants it SELECT on video_segment (rpf/sql/rpf_app_role.sql has the same line).

## What you see
* Footage / evidence / retention register / incident footage (CMS console and RPF): a state chip
  (integrity verified | partly sealed | not sealed | INTEGRITY FAILED) and the integrity hash.
  One segment -> the SHA-256 the M-NVR sealed. Several segments -> a manifest hash = SHA-256 of their seal hashes, one per line, oldest first;
  expand "N segments" for each segment's seal (seq, file, sealed SHA-256, status, signing key).
* Search boxes find a recording by its integrity hash. CSV export of the retention register carries the integrity hash/state instead of the three copy checksums.
* "Verify now" additionally re-hashes the stored segment files against the sealed hashes (CMS) / re-checks the seals (RPF).

## How integrity is kept
* Bridge sends the seal with each segment (waits up to SEAL_WAIT_S for a just-closed segment to be sealed). A file that no longer matches its seal is still sent, flagged.
* CMS checks on receipt: signature, key id, seal hash = hash of the signed payload, payload = what is claimed, sealed SHA-256/size = file received,
  link to the neighbouring seals of the same camera, same signing key as before. Anything else is stored with its status and audited (segment.seal_problem) - footage is never silently dropped.
* On EVERY display the stored seal is verified again, so a seal or hash edited in the database shows as INTEGRITY FAILED / ALTERED.
* Unchanged on purpose: the existing delivered-file / CMS-copy / post-copy checksum comparison, the HMAC flag seals, the audit and the chain of custody still run;
  only what is DISPLAYED changed.
* A segment sent before it was sealed (or before this update) shows "not sealed" until the bridge sends it again; the next request that covers it attaches the seal.
* The delivered MP4 is joined/trimmed from segments, so its own hash differs from any seal; the seals prove the footage it came from.
