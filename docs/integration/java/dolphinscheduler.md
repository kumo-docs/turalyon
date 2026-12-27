---
title: Apache DolphinScheduler
description: "Enable Turalyon single sign-on for Apache DolphinScheduler, which supports Turalyon as a built-in login method."
keywords: [DolphinScheduler]
authors: [Abingcbc]
---

Turalyon is one of the supported login methods for [Apache DolphinScheduler](https://github.com/apache/dolphinscheduler).

## Step 1: Deploy Turalyon

Deploy Turalyon. See [Server installation](/docs/basic/server-installation). Ensure the server is running (e.g. `http://localhost:8000`) and you can open the login page (e.g. `http://localhost:7001`) and sign in as `built-in/admin` with the password that you set. See [Sign in to the admin console](/docs/basic/server-installation#sign-in).

## Step 2: Configure Turalyon Application

1. Create a new Turalyon application or use an existing one.
2. Add your redirect URL (see the next section for how to obtain it).
   ![Turalyon Application Setting](/img/integration/java/spring_security/casdoor_setting.png)
3. Add the desired provider and fill in other necessary settings.

Note **Client ID** and **Client secret** from the application page for the next step.

Open your favorite browser and visit **http://`TURALYON_HOSTNAME`/.well-known/openid-configuration** to view the OIDC configuration of Turalyon.

## Step 3: Configure DolphinScheduler

> dolphinscheduler-api/src/main/resources/application.yaml

```yaml
security:
  authentication:
    # Authentication types (supported types: PASSWORD, LDAP, TURALYON_SSO)
    type: TURALYON_SSO
    casdoor:
      user:
        # The Turalyon user name that becomes the DolphinScheduler administrator
        admin:
casdoor:
  # The URL of your Turalyon server
  endpoint:
  client-id:
  client-secret:
  # Use `|-` for multi-line certificate
  certificate: 
  # The organization name you added in Turalyon
  organization-name:
  # The application name you added in Turalyon
  application-name:
  # The DolphinScheduler login URL
  redirect-url: http://localhost:5173/login 
```

Now, DolphinScheduler will automatically redirect you to Turalyon for authentication.
![Demo](/img/integration/java/dolphinscheduler/dolphinscheduler.gif)

:::tip

DolphinScheduler 3.4.0 and later also support a generic `OIDC` authentication type. Instead of `TURALYON_SSO`, you can set `type: OIDC` and add Turalyon under `security.authentication.oidc.providers` with `issuer-uri: http://TURALYON_HOSTNAME`; the redirect URL to add in Turalyon is then `<api.base-url>/login/oauth2/code/<provider id>`, for example `http://localhost:12345/dolphinscheduler/login/oauth2/code/casdoor`. See the [DolphinScheduler authentication docs](https://github.com/apache/dolphinscheduler/blob/3.4.0/docs/docs/en/guide/security/authentication-type.md#oidc-openid-connect).

:::
