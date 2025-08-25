# Overview

This guide provides step-by-step instructions for configuring **Tailscale** with the **EDAMAME** access control system. It explains how to generate an access token and integrate it into EDAMAME to ensure that all peers comply with your access policies.

---

# Prerequisites

Before you begin, make sure you meet the following requirements:

* **Tailscale Domain**: You must have an active Tailscale domain where you are assigned as the **Owner** or **Administrator**.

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