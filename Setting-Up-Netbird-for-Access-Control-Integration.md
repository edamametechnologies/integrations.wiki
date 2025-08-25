# Netbird Integration with EDAMAME Access Control

## Overview

This guide provides step-by-step instructions to configure **Netbird** for use with the EDAMAME access control system. Specifically, it covers how to create a Netbird group and integrate it into EDAMAME, ensuring all peers comply with your organization’s policy.

## Prerequisites

Before proceeding, ensure that you meet the following requirements:

* **Netbird Domain**: You must have an active Netbird domain where you are assigned as an **administrator**.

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