## Overview

This guide provides step-by-step instructions to configure **Netbird** for use with the EDAMAME access control system. Specifically, it covers how to create a Netbird group and integrate it into EDAMAME, ensuring all peers comply with your organization’s policy.

## Prerequisites

### On the Netbird side

* **Netbird Domain**: You must have an active Netbird domain where you are assigned as an **administrator**.

### On each managed device

This integration matches devices by their Netbird peer identity, which EDAMAME
reads from the Netbird client running on the device. Every device you expect to
appear in the group must therefore satisfy all of the following:

* **The Netbird client is installed** at its default location, and EDAMAME can find
  it. EDAMAME looks in:

  | Platform | Path |
  |----------|------|
  | macOS | `/Applications/NetBird.app/Contents/MacOS/netbird` |
  | Windows | `C:\Program Files\NetBird\netbird.exe` |
  | Linux | `netbird` on `PATH` |

* **The device is connected to your Netbird network**, so that Netbird has assigned
  it a Netbird IP. A client that is installed but disconnected has no IP to report.

* **EDAMAME runs with elevated privileges.** Reading the Netbird peer identity
  requires talking to the Netbird daemon, which is root-owned. In practice:
  * On macOS and Windows, the **EDAMAME helper must be installed and running**
    alongside the EDAMAME Security app.
  * On Linux and in CI, `edamame_posture` must be running as **root** (which is how
    the packaged service runs by default).

If any of these is not met, the device reports no Netbird identity and is simply
left out of the group. **There is no fallback to the device's public IP or MAC
address:** a Netbird group holds peer IDs, and EDAMAME can only resolve one from
the overlay IP the client reports, so an address Netbird did not issue is of no
use here. Being left out is silent by design — it looks the same as a device that
has no Netbird client at all — so if a device is compliant in EDAMAME but never
appears in the Netbird group, work through the list above first.

---

## Step 1: Create a Netbird Group

1. Navigate to the **Policies** tab. <img alt="1" src="https://github.com/user-attachments/assets/3c2f50fb-54eb-47d3-81a3-444d46d5af44" /> <img alt="2" src="https://github.com/user-attachments/assets/03f5189c-078f-47a9-82cc-52ad66ec5d00" />

2. Open the **Policy Editor** to either modify existing policies or create a new one. <img width="1920" height="1080" alt="3" src="https://github.com/user-attachments/assets/5b50f913-685f-4192-be58-2e635a7b9bae" />

3. Create a new group by typing the desired group name and pressing **Enter**. <img width="1920" height="1080" alt="5" src="https://github.com/user-attachments/assets/719b6d75-b1e2-437d-8dcd-4adfce41dd3c" />

---

## Step 2: Generate an API Token

1. Navigate to the **Users** tab and select your user account. <img width="1704" height="1015" alt="8" src="https://github.com/user-attachments/assets/f904253b-70ee-4b81-bc27-32f9bc5e6d34" />

2. Create a new **Access Token** to enable secure authentication for your account. <img alt="9" src="https://github.com/user-attachments/assets/ec25e5cc-c17b-48ad-bb45-2d28e17966c7" /> <img alt="10" src="https://github.com/user-attachments/assets/c8675a7e-1619-4515-9550-5d71debca7c4" />

3. Copy and securely store your newly generated token. <img alt="11" src="https://github.com/user-attachments/assets/ea941ae9-13d7-424a-b20f-133c29241a0b" />

---

## Step 3: Configure the Integration in [EDAMAME Hub](https://hub.edamame.tech/)

1. Visit [EDAMAME Hub](https://hub.edamame.tech).
2. Select your **domain**.
3. Navigate to the **Access Control** section.
4. Open the **Integrations** tab.
5. Select the **Conditional Access** tab.
6. Click **Add Conditional Access**.
7. Enter the following details:

   * **Base URL** (if self-hosted)
   * **Access Token** (from Step 2)
   * **Group Name** (from Step 1)
8. Click **Create Integration**.
9. If the credentials are correct, the integration will be successfully established.

---

## How It Works

Once the integration exists, each compliance change triggers the following sequence:

1. The EDAMAME agent on the device reads the Netbird IP from the local Netbird
   client and reports it to EDAMAME Hub.
2. EDAMAME collects the Netbird IPs of every device that currently satisfies your
   policy.
3. EDAMAME queries the Netbird API for the full peer list and matches each reported
   IP to its Netbird peer ID.
4. EDAMAME rewrites the group's peer list with the resulting set of peer IDs.

Step 4 is a **whole-list replacement**, not an incremental add. Every update pushes
the complete membership, so any peer you add to this group by hand will be removed on
the next update. If you need a peer to have permanent access, put it in a separate
group and reference that group from your policy as well.

A device whose reported IP does not match any peer in your Netbird account is
skipped. This normally means the device was removed from Netbird, or is reporting a
stale IP from a previous enrollment.