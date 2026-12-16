# wahidin-mdm-e2e

Public CI harness for the private [Wahidin-MDM](https://github.com/izulwahidin/Wahidin-MDM)
repository.

## Why this repository is public

The Android Agent is a Device Policy Controller: every meaningful test needs
`adb shell dpm set-device-owner`. Cloud device farms do not expose adb on their
free tiers, and GitHub only grants KVM (hardware acceleration) to **public**
repositories. This repository therefore holds *only* the workflow. It checks the
private repository out with a fine-grained token at run time, so no product
source lives here.

## What a run does

1. Checks out `izulwahidin/Wahidin-MDM` (`main` by default, or a ref you pass).
2. Installs dependencies, starts the SvelteKit server on `localhost:5173` and
   runs the Vitest suite.
3. Builds the Agent, runs the JVM unit tests and produces the debug APK.
4. Boots an API 31 x86_64 emulator with KVM.
5. Runs `e2e/ci/run-e2e.sh` from the private repository: Device Owner
   provisioning, enrollment, heartbeat, Policy application and Policy version
   sync, then `SYNC_POLICY`, `LOCK_SCREEN`, `HIDE_APP` and `REBOOT`, verifying
   each ack and the device state afterwards.

The script creates a throwaway Organization for each run and deletes it at the
end, so the shared Supabase project is never polluted. It never sends
`WIPE_DATA` and never sets `frp_admin_emails`.

## Required secrets

| Secret | Purpose |
| --- | --- |
| `MDM_REPO_TOKEN` | Fine-grained PAT with `Contents: read` on `izulwahidin/Wahidin-MDM` |
| `PUBLIC_SUPABASE_URL` | Supabase project URL |
| `PUBLIC_SUPABASE_ANON_KEY` | Supabase anon key |
| `SUPABASE_SERVICE_ROLE_KEY` | Service role key for seeding fixtures and asserting on rows |

## Triggers

- **Manual**: Actions → *Android E2E* → *Run workflow* (optionally pass a ref).
- **Scheduled**: daily at 02:00 UTC.
- **repository_dispatch**: `event_type: mdm-e2e` from another workflow.

## Known limits

Emulators cannot check FRP (needs a real Google account), QR scanning, Private
DNS over TLS, or an always-on VPN package. Those stay manual on a physical
device.
