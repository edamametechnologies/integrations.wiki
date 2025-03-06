## Overview
This guide will walk you through the steps to configure Gitlab for use with our access control system.

## Prerequisites

Before starting, ensure that you meet the following requirements:

- **Gitlab Premium or Ultimate Account**: IP allow lists are available only for organizations using Premium or Ultimate.
- **Admin Access**: You must have administrative privileges in the Gitlab group.

## Step 1: Create a Personal Access Token

To enable our system to communicate with the Gitlab API, you need to generate a personal access token.

1. Log in to [Gitlab](https://gitlab.com).
2. In the upper-left corner, click your profile photo, and select **Preferences**.
![Screenshot 2025-03-04 at 9 02 01 PM](https://github.com/user-attachments/assets/4e4907a0-1be1-4192-b0f2-74191d4c69e9)
![Screenshot 2025-03-04 at 9 02 45 PM](https://github.com/user-attachments/assets/aeb65b27-3eac-432d-98f1-764d046f411f)

3. In the left sidebar, click **Access tokens**.
![Screenshot 2025-03-04 at 9 03 24 PM](https://github.com/user-attachments/assets/dbc81266-912e-4a20-a08a-02bcb7929c6e)

4. Click "Add new token"
![Screenshot 2025-03-04 at 9 03 40 PM](https://github.com/user-attachments/assets/4e736592-17c5-4acc-9f67-03160f7d6d4f)

5. Select the "api"
![Screenshot 2025-03-04 at 9 04 06 PM](https://github.com/user-attachments/assets/cb5235a8-e42b-4700-b567-29630f3bb306)

## Step 2: Retrieve your gitlab organizationName

You'll need to know the name of your Gitlab Group to complete the integration.

1. Log in to [Gitlab](https://gitlab.com).

2. Go to the group tab **Group** and go to the settings.
![Screenshot 2025-03-04 at 9 08 27 PM](https://github.com/user-attachments/assets/d8c7b751-f8bb-40a0-8779-5712eb68aea3)
![Screenshot 2025-03-04 at 9 09 16 PM](https://github.com/user-attachments/assets/fa14d4da-15db-44be-98d6-03a1a82bf089)

3. Click on **Advanced**
![Screenshot 2025-03-04 at 9 09 54 PM](https://github.com/user-attachments/assets/7c4eedd6-18a7-4125-9ec6-ba36440c697d)

3. Copy the name of the group
![Screenshot 2025-03-04 at 9 10 28 PM](https://github.com/user-attachments/assets/372a1b83-3bdd-4178-96e6-6d7f8ab81b63)

## Step 3: Configure the Integration in EDAMAME Hub

1. Visit the [EDAMAME Hub](https://hub.edamame.tech).
2. Select your domain.
3. Navigate to the **Policy** section.
![Screenshot 2025-03-04 at 9 12 06 PM](https://github.com/user-attachments/assets/372444ec-f883-46d7-8900-6c259ba1bcd1)

4. Click on the **Conditional access** tab.
5. Click **Add conditional access**.
![Screenshot 2025-03-04 at 9 13 30 PM](https://github.com/user-attachments/assets/269b1b8c-1362-4b8f-85c6-6480965f734c)

6. Select Gitlab and fill with the access token and. the organization name.
![Screenshot 2025-03-04 at 9 14 15 PM](https://github.com/user-attachments/assets/94d486e7-fd5c-41da-9693-7bdc41e4ac08)'

7. Associate your conditional access with a policy  
To add your IP whitelist to GitLab, either create a new policy and directly link it to the GitLab conditional access you just set up, or modify an existing policy to include this conditional access.

