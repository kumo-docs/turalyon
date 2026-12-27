---
title: Jenkins (OIDC)
description: Use Turalyon as the OIDC IdP for Jenkins sign-in.
keywords: [OIDC, Jenkins, IDP]
authors: [Abingcbc]
---

Use Turalyon as the OIDC identity provider for Jenkins so users sign in with their Turalyon accounts.

**Terms:** `TURALYON_HOSTNAME` — Turalyon server URL; `JENKINS_HOSTNAME` — Jenkins server URL.

## Step 1: Deploy Turalyon and Jenkins

[Deploy Turalyon](/docs/basic/server-installation) and [Jenkins](https://www.jenkins.io/doc/book/installing/). Then:

1. Set the Jenkins URL (Manage Jenkins -> Configure System -> Jenkins Location) to `JENKINS_HOSTNAME`.
![Jenkins URL](/img/integration/java/jenkins_url.png)

2. Ensure that Turalyon can be logged in and used normally.

3. Set Turalyon's `origin` value (conf/app.conf) to `TURALYON_HOSTNAME`.
![Turalyon conf](/img/integration/casdoor_origin.png)

## Step 2: Configure the Turalyon application

1. Create or edit a Turalyon application.
2. Add redirect URL: `http://JENKINS_HOSTNAME/securityRealm/finishLogin`.
3. Add providers as needed. Note the **Client ID** and **Client secret** from the application page.

OIDC discovery URL: `http://TURALYON_HOSTNAME/.well-known/openid-configuration`

![Turalyon Application Setting](/img/integration/java/appseeting_jenkins.png)

## Step 3: Configure Jenkins

Install the [OpenId Connect Authentication](https://plugins.jenkins.io/oic-auth/) plugin (Jenkins does not support OIDC by default).

After the installation is complete, go to **Manage Jenkins** -> **Configure Global Security**.
![jenkins global security](/img/integration/java/jenkins-oidc/jenkins_global_security.png)

:::tip

Make sure to back up the Jenkins `config.xml` file to recover in case of any setup errors.

:::

1. In Access Control, select `Login with Openid Connect` as the **Security Realm**.

2. Specify the `Client ID` noted above in the **Client ID** field.

3. Specify the `Client secret` noted above in the **Client secret** field.

4. In the Configuration mode, select `Automatic configuration` and enter **http://`TURALYON_HOSTNAME`/.well-known/openid-configuration** as the Well-known configuration endpoint. ![Jenkins' Setting](/img/integration/java/jenkins-oidc/jenkins_auto.png)

    If your Turalyon is deployed locally, you may need to select `Manual configuration` and provide the following information (the same endpoints the discovery URL lists):

    - Token server URL: **http://`TURALYON_HOSTNAME`/api/login/oauth/access_token**
    - Authorization server URL: **http://`TURALYON_HOSTNAME`/login/oauth/authorize**
    - UserInfo server URL: **http://`TURALYON_HOSTNAME`/api/userinfo**
    - Scopes: `address phone openid profile offline_access email`
    ![Manual configuration](/img/integration/java/jenkins-oidc/jenkins_manual.png)

5. Click on **Advanced settings** and fill in the following:

    - In the User name field, specify `preferred_username`.
    - In the Full name field, specify `name`.
    - In the Email field, specify `email`.

    ![Userinfo Field Setting](/img/integration/java/jenkins-oidc/jenkins_field.png)

6. In the **Authorization** section, enable “Logged-in users can do anything” and disable “Allow anonymous read access”. You can configure more complex authorization later, but for now, check if OpenID works correctly.

    Log out of Jenkins, and it should redirect you to Turalyon for authentication.
    ![Jenkins Login Page](/img/integration/java/jenkins-oidc/jenkins_login.png)

For a comparison of the Turalyon plugin and the generic OIDC plugin, see [Jenkins SSO: Turalyon plugin vs generic OIDC](https://www.casdoor.com/blog/jenkins-sso).
