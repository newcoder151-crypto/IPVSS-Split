# Remote settings + remote VMS from the CMS

Only the changed / new files are in this zip. Copy `control-room/` over your `control-room/` and `sc_code/` over the train code
(`train/` in IPVSS-Split, i.e. the folder that holds `bridge/`, `mnvr/`, `config/`). No new npm packages are needed on either side.

## What you get (CMS console -> Fleet -> "Remote settings & VMS")
1. **Change settings** - pick any number of M-NVRs (tick single units, or a whole train; filter by train no. / M-NVR), tick the settings to change,
   review, send. Each unit gets one command; its bridge applies it to its own VMS the moment it is connected (a train without coverage gets it when
   it is back; unsent changes are withdrawn after the time you choose). Result per unit and per operation (even per camera) in **Push history**;
   you can withdraw what is still waiting and re-send to the units that failed. "Read <unit>" loads a unit's current values into the form (use one unit as a template).
   Settings covered (everything the VMS Settings page / camera pages offer that makes sense for many units): health monitor, recording, live view (HLS),
   ONVIF discovery, system configuration keys (train no., time sync PTP/NTP/GPS, GPS, watermark, face detection, storage, ...), AI analytics on/off + parameters,
   camera AI/stream settings, camera picture, camera audio (the camera ones apply to all cameras of a unit or only the numbers you list), and for super
   administrators an **Advanced** raw operation for any other VMS setting. Per-unit values (device name, coach no., install date) are refused for several units at once.
2. **Open VMS** - button per unit in the same page and in the fleet drawer: the unit's own VMS web page opens in a new tab through the CMS.
   Administrators get the full VMS, operators a read-only view (VMS_OPERATOR_READONLY).

## How it works (nothing connects INTO the train)
* Settings: `nvr_command` kinds `apply_settings` / `read_settings` (migration 015; no new table - a "push" is the commands sharing a `batch_ref`).
  The CMS holds the catalog + validation (`services/remoteSettings.js`) and sends a list of plain operations; the bridge only executes them
  (`localApi.js`) against the M-NVR API on its own PC and reports every result. New settings = change that one CMS file.
* VMS: the bridge keeps a long-poll open to the CMS (`remote.js` <-> `routes/tunnel.js`); browser requests are carried through it.
  Each opened unit gets its own CMS port from `VMS_PROXY_PORTS` (the VMS web app cannot live under a URL path); closes after `VMS_PROXY_IDLE_MIN` idle minutes.
* The bridge signs in to the M-NVR with its own account **`cms-bridge` (role ADMIN, random password in bridge/state/vms-account.json, mode 600)**, created by the bridge
  through `mnvr/backend/api/create-service-user.js`. Nobody types or sees a VMS password; the CMS audit trail records who pushed / opened what
  (`remote.settings.push`, `remote.vms.open`). Allow-list: only the VMS settings/config/analytics/cameras/onvif/auto-add/mediamtx APIs; never users, auth, system, reboot.

## Install
1. Copy the files (above). On the CMS PC: `config/control-room.conf` now has `VMS_PROXY_PORTS=7200-7299`; open them: `sudo ufw allow 7200:7299/tcp`.
2. Restart the control room (`bash start.sh restart`) - migration 015 is applied automatically.
3. On every train: restart (`bash start.sh restart`). The bridge announces `remote_v=1`; units that have not been updated show "bridge not updated" and cannot take these commands.
   Settings added to `config/schema.json` (REMOTE_ACCESS, TUNNEL_*, VMS_*): defaults need no change; `REMOTE_ACCESS=false` switches the feature off on a train.

## Limits you should know
* Not tunnelled: WebSocket (the VMS shows no pushed events/notification updates in the remote view) and WebRTC (UDP). Live video uses HLS, a few seconds behind.
* Over 5G the first page load of the dev-server VMS is ~hundreds of small files (cached afterwards by the CMS); recordings play in 8 MB slices.
* Each unit is connected to one CMS node (its home node). With the CMS cluster, open the VMS from that node's console (the message tells you which).
* Camera-specific ONVIF items (encoder tokens, PTZ presets, camera credentials/IPs) differ per device and are not offered as bulk forms - use "Open VMS" for those.

## What was tested here (no DB / no real train was available)
* `node --test backend/test/remote.test.js` (9 tests; `BRIDGE_DIR=<train>/bridge` if the train code is not at `../sc_code`): the REAL bridge modules against a fake M-NVR
  and the real tunnel + proxy: ticket single-use, page injection, bridge login on /api, operator read-only, cache, HLS path, disabled account, apply (with a failing camera
  reported by number), read-back, allow-list refusal. Console view rendered in a simulated browser (all tabs, review dialog, push drawer).
* Bridge unit tests and the config test-suite still pass except the 2 that already failed before (undeclared DISPLAY_TZ_MIN... / ZONE default).
* NOT run: migration 015 and the SQL in `routes/console/remote.js` against PostgreSQL, a real Vite VMS through the proxy, and a real 5G link - please try one train and one
  office M-NVR first, and tell me anything that misbehaves.
