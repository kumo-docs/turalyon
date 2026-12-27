---
title: Pulsar manager
description: "Enable Turalyon sign-in for Apache Pulsar Manager - configure application.properties on the back end and the Turalyon settings in the front end."
keywords: [Pulsar Manager]
authors: [jakiuncle]
---

Turalyon can easily connect to Pulsar Manager.

The code for connecting Turalyon has already been added to Pulsar Manager, so we just need to configure the `application.properties` file in the back-end and the Turalyon settings in the front-end.

## Step 1: Deploy Turalyon

Deploy Turalyon. See [Server installation](/docs/basic/server-installation). Ensure the server is running and you can sign in at the Turalyon login page as `built-in/admin` with the password that you set. See [Sign in to the admin console](/docs/basic/server-installation#sign-in).

## Step 2: Configure Turalyon

Configure an organization and an application in Turalyon (see [Application](/docs/application/config) and [Organization](/docs/organization/overview)).

### Step 2.1: Create an organization

![organization](/img/integration/java/Pulsar-manager/editOrganization.png)

### Step 2.2: Create an application

![application](/img/integration/java/Pulsar-manager/editApplication.png)

## Step 3: Configure the Pulsar Manager front-end

The login page has a **Login with casdoor** button, which sends the code and state to the back-end after sign-in.

Configure the Turalyon settings in the `config` object of `pulsar-manager/front-end/src/main.js`.

```js
const config = {
  serverUrl: "http://localhost:7001",
  clientId: "<client id from previous step>",
  organizationName: "pulsar",
  appName: "app-pulsar",
  redirectPath: "/#callback",
};
```

## Step 4: Configure the back-end code

Configure Turalyon's settings in `pulsar-manager/src/main/resources/application.properties`.

```ini
casdoor.endpoint = http://localhost:8000
casdoor.clientId = <client id from previous step>
casdoor.clientSecret = <client secret from previous step>
casdoor.certificate = <client certificate from previous step>
casdoor.organizationName = pulsar
casdoor.applicationName = app-pulsar
```
