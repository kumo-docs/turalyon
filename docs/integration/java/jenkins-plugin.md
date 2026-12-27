---
title: Jenkins plugin
description: "Install and configure the Turalyon plugin for Jenkins so users sign in to Jenkins with Turalyon single sign-on."
keywords: [plugin, Jenkins]
authors: [Abingcbc]
---

The Turalyon Jenkins plugin lets users sign in to Jenkins via Turalyon. This guide configures the plugin.

The following are some of the configuration settings:

`TURALYON_HOSTNAME`: The domain name or IP where the Turalyon server is deployed.

`JENKINS_HOSTNAME`: The domain name or IP where Jenkins is deployed.

## Step 1: Deploy Turalyon and Jenkins

Deploy [Turalyon](/docs/basic/server-installation) and [Jenkins](https://www.jenkins.io/doc/book/installing/).

After a successful deployment, ensure the following:

1. Set the Jenkins URL (Manage Jenkins -> Configure System -> Jenkins Location) to `JENKINS_HOSTNAME`.
![Jenkins URL](/img/integration/java/jenkins_url.png)
2. Verify that Turalyon can be logged in and used normally.
3. Set the `origin` value of Turalyon (conf/app.conf) to `TURALYON_HOSTNAME`.
![Turalyon conf](/img/integration/casdoor_origin.png)

## Step 2: Configure the Turalyon Application

1. Create a new Turalyon application or use an existing one.
2. Add a redirect URL: `http://JENKINS_HOSTNAME/securityRealm/finishLogin`
![Turalyon Application Setting](/img/integration/java/appseeting_jenkins.png)
3. Add the desired provider and provide any additional settings.

Note **Client ID** and **Client secret** from the application page for the next step.

Open your favorite browser and visit **http://`TURALYON_HOSTNAME`/.well-known/openid-configuration** to view the OIDC configuration of Turalyon.

## Step 3: Configure Jenkins

Install the Turalyon plugin from the Jenkins marketplace or by uploading the plugin JAR.

After the installation is complete, go to Manage Jenkins -> Configure Global Security.

**Suggestion**: Back up the Jenkins `config.xml` file and use it for recovery in case of setup errors.

![Jenkins' Setting](/img/integration/java/jenkins-plugin/jenkins_plugin.png)

1. In the Security Realm section, select "Turalyon Authentication Plugin".
2. In the Turalyon Endpoint field, enter the `TURALYON_HOSTNAME` mentioned earlier.
3. In the Client ID field, enter the `Client ID` mentioned earlier.
4. In the Client secret field, enter the `Client secret` mentioned earlier.
5. **JWT Public Key**: In Turalyon open **Cert**, edit your application’s cert, and copy the public key.
![JWT Public Key](/img/integration/java/jenkins-plugin/jenkins_cert.png)
6. **Organization Name** and **Application Name** are optional; use them to restrict verification to specific orgs/apps. If empty, the plugin uses the default organization and application.
7. In the Authorization section, check "Logged-in users can do anything". Disable "Allow anonymous read access".
8. Click `Save`.

Jenkins will now automatically redirect you to Turalyon for authentication.
