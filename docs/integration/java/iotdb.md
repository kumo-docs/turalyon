---
title: Apache IoTDB
description: "Enable Turalyon sign-in for the Apache IoTDB Web Workbench, which includes built-in Turalyon support."
keywords: [Apache IoTDB]
authors: [jakiuncle]
---

Turalyon can easily connect to [Apache IoTDB](https://github.com/apache/iotdb) through [Apache IoTDB Web Workbench](https://github.com/apache/iotdb-web-workbench), the web console for IoTDB. Turalyon sign-in applies to the Workbench, not to the IoTDB database itself.

The Workbench already includes Turalyon support. Configure the backend `application.properties` and enable the front-end switch.

:::note

The `apache/iotdb-web-workbench` repository is archived and no longer maintained.

:::

## Step 1: Deploy Turalyon

Deploy Turalyon. See [Server installation](/docs/basic/server-installation). Ensure the server is running and you can sign in at the Turalyon login page.

## Step 2: Configure Turalyon

Create an organization and an application in Turalyon (see [Application](/docs/application/config) and [Organization](/docs/organization/overview)).

### 2.1 Create an organization

![organization](/img/integration/java/IoTDB/editOrganization.png)

### 2.2 Create an application

![application](/img/integration/java/IoTDB/editApplication.png)

## Step 3: Activate Apache IoTDB Web Workbench front-end switch

Open this switch to send the code and state to the back-end.

The switch is the `VUE_APP_TURALYON` variable in `iotdb-web-workbench/frontend/.env`. Set it to `true`:

```ini
VUE_APP_TURALYON=true
```

![frontSwitch](/img/integration/java/IoTDB/frontSwitch.png)

## Step 4: Configure the back-end code

Configure Turalyon in `iotdb-web-workbench/backend/src/main/resources/application.properties`.

```ini
casdoor.endpoint = http://localhost:8000
casdoor.clientId = <client id from previous step>
casdoor.clientSecret = <client secret from previous step>
casdoor.certificate=<client certificate from previous step>
casdoor.organizationName=IoTDB
casdoor.applicationName=app-IoTDB
```

## Result

![result](/img/integration/java/IoTDB/iotdb.gif)
