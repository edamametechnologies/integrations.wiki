# Overview

This guide provides step-by-step instructions for configuring **Tailscale** with the **EDAMAME** access control system. It explains how to generate an access token and integrate it into EDAMAME to ensure that all peers comply with your access policies.

---

# Prerequisites

## On the Tailscale side

* **Tailscale Domain**: You must have an active Tailscale domain where you are assigned as the **Owner** or **Administrator**.
* **Device approval enabled** for the tailnet (**Settings > Device management >
  Device approval**). This integration enforces compliance by authorizing and
  deauthorizing devices, which is only meaningful when the tailnet requires device
  approval.

> **Important — this integration acts on your whole tailnet.** Unlike the group-based
> integrations, EDAMAME does not maintain a membership list here. It walks every
> device in the tailnet and **deauthorizes any authorized device that EDAMAME has not
> reported as compliant**. A device that does not run the EDAMAME agent at all is not
> reported, and will therefore be deauthorized. Before enabling this integration,
> make sure every device in the tailnet that must stay connected — including servers,
> subnet routers, exit nodes and CI runners — either runs the EDAMAME agent or is
> moved out of this tailnet.

## On each managed device

This integration matches devices by their Tailscale node ID, which EDAMAME reads from
the Tailscale client running on the device. Every device you expect to stay authorized
must satisfy all of the following:

* **The Tailscale client is installed** at its default location, and EDAMAME can find
  it. EDAMAME looks in:

  | Platform | Path |
  |----------|------|
  | macOS | `/Applications/Tailscale.app/Contents/MacOS/Tailscale` |
  | Windows | `C:\Program Files\Tailscale\tailscale.exe` |
  | Linux | `tailscale` on `PATH` |

* **The device is logged in to your tailnet**, so that the client reports a node ID.

* **EDAMAME runs with elevated privileges.** In practice:
  * On macOS and Windows, the **EDAMAME helper must be installed and running**
    alongside the EDAMAME Security app.
  * On Linux and in CI, `edamame_posture` must be running as **root** (which is how
    the packaged service runs by default).

A device that fails any of these reports no node ID, is treated as not compliant, and
will be deauthorized. **There is no fallback to the device's IP or MAC address** —
the Tailscale API addresses devices by node ID and by nothing else. Given the
tailnet-wide behaviour described above, verify agent coverage across the tailnet
before enabling the integration rather than after.

---

# Step 1: Retrieve Your Domain Name

1. Log in to your Tailscale admin console.
2. Navigate to the **Settings** page.
<img alt="tailscale" src="https://github.com/user-attachments/assets/825895db-6ed1-4982-a713-c6237f15ed35" />

3. Copy your **organization name** (this is your domain name).
<img alt="Tailscale Guidde Screenshot" src="https://github.com/user-attachments/assets/7a775fdf-ca27-44b2-94cb-e9eae659fd1a" />

---

# Step 2: Generate an Access Token

1. Go to the **Keys** tab in the **Personal Settings** in Tailscale.
<img alt="Tailscale Guidde Screenshot (2)" src="https://github.com/user-attachments/assets/e84c6bf4-5074-43b0-bf31-fc7107e49ac8" />

3. Generate a new access token.
<img alt="Tailscale Guidde Screenshot (1)" src="https://github.com/user-attachments/assets/2cf41e01-02d4-4350-b490-a21d2c0e5fb1" />

4. Copy the token and keep it secure—you will need it in Step 3.
<img alt="Tailscale Guidde Screenshot (3)" src="https://github.com/user-attachments/assets/423f977e-4299-49c0-bc39-bea88d665c9c" />

> Tailscale API access tokens expire. Note the expiry date shown when you generate the
> token: once it lapses, EDAMAME can no longer reach the Tailscale API and device
> authorization stops being updated. Devices keep whatever authorization state they
> had at that point, so an expired token leaves the tailnet frozen rather than open.
> Plan to rotate the token in EDAMAME Hub before it expires.

---

# Step 3: Configure the Integration in EDAMAME Hub

1. Visit [[EDAMAME Hub](https://hub.edamame.tech/)](https://hub.edamame.tech).
2. Select your **domain**.
3. Navigate to the **Access Control** section.
4. Open the **Integrations** tab.
5. Go to the **Conditional Access** tab.
6. Click **Add Conditional Access**.
7. Fill in the following details:

   * **Base URL** (if self-hosted)
   * **Access Token** (from Step 2)
   * **Organization Name** (from Step 1)
8. Click **Create Integration**.
9. If the credentials are valid, the integration will be successfully established.

---

# How It Works

Once the integration exists, each compliance change triggers the following sequence:

1. The EDAMAME agent on the device reads the Tailscale node ID from the local
   Tailscale client and reports it to EDAMAME Hub.
2. EDAMAME collects the node IDs of every device that currently satisfies your policy.
3. EDAMAME lists every device in the tailnet through the Tailscale API.
4. For each device, EDAMAME reconciles authorization state: an authorized device that
   is not in the compliant set is **deauthorized**, and a deauthorized device that is
   in the compliant set is **re-authorized**.

Because step 4 covers the whole tailnet, a device that EDAMAME does not know about is
indistinguishable from a device that failed its policy. See the warning under
*Prerequisites*.

Re-authorization is automatic: once a device returns to compliance, the next update
restores its access without any manual step in the Tailscale console.