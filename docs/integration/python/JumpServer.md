---
title: JumpServer
description: "Connect the JumpServer bastion host to Turalyon over CAS so users sign in with Turalyon single sign-on."
keywords: [CAS, JumpServer, IDP]
authors: [jakiuncle]
---

[Turalyon](/docs/basic/server-installation) can be used to connect [JumpServer](https://github.com/jumpserver/jumpserver/).

The following are some of the names in the configuration:

`TURALYON_HOSTNAME`: The domain name or IP where Turalyon server is deployed.

`JumpServer_HOSTNAME`: The domain name or IP where JumpServer is deployed.

## Step 1: Deploy Turalyon and JumpServer

Deploy [Turalyon](/docs/basic/server-installation) and [JumpServer](https://github.com/jumpserver/jumpserver/).

After successful deployment, ensure the following:

1. Turalyon can be logged in and used normally.
2. For local `prod` mode, set TURALYON_HOSTNAME to `http://localhost:8000`. See [production mode](/docs/basic/server-installation#production-mode).

## Step 2: Configure Turalyon application

1. Create a new Turalyon application or use an existing one.
2. Find a redirect URL: `TURALYON_HOSTNAME`/cas/`your organization`/`your application`/login.
3. Add your redirect URL to the Turalyon application: `JumpServer_HOSTNAME`.

See [CAS](/docs/how-to-connect/cas).

## Step 3: Configure JumpServer

1. Find Auth: ![Find_Auth](/img/integration/python/jumpServer/Auth.png).
2. Configure this app: ![configure](/img/integration/python/jumpServer/jumpServer.png).

- `/login` endpoint: `https://door.casdoor.com/cas/casbin/cas-java-app/login`.
- `/logout` endpoint: `https://door.casdoor.com/cas/casbin/cas-java-app/logout`.
- `/serviceValidate` endpoint: `https://door.casdoor.com/cas/casbin/cas-java-app/serviceValidate`.
- `/proxyValidate` endpoint: `https://door.casdoor.com/cas/casbin/cas-java-app/proxyValidate`.

See [CAS](/docs/how-to-connect/cas) and [JumpServer CAS](https://docs.jumpserver.org/zh/master/admin-guide/authentication/cas/).

Log out of JumpServer and test SSO:
![Login](/img/integration/python/jumpServer/login.gif)
