>If you are intending to use the Pathfinder SSO service in order to provide authentication for your application, the User Guide is for you. You are on the right page

<p align="center">
  <img width="400" height="260" src="https://user-images.githubusercontent.com/87393930/133665297-48c330b5-41dc-466b-b73a-fbe81dbd8662.png">
</p>

## Overview for Customers
<details>
<summary><b>WHY PATFINDER SSO?</b></summary>
<br>

  The Pathfinder SSO service (also known as "KeyCloak" or "RedHat SSO"). Provides a simple way for application development teams to set up login functionality for their app from approved identity providers over a standard, secure protocol.

An "Identity Provider" is the _holder_ of the identity that is used to log in with. The Pathfinder SSO service is _NOT_ an identity provider. When a user of your application logs in, they will not be providing credentials to your application directly, or even to the Pathfinder SSO service. They will be logging in directly with the identity provider. That login event is then propagated back to your application in the form of a token that proves that they have logged in correctly.

It is totally possible for your application to integrate with any or all of the identity providers directly instead of using the Pathfinder SSO service. The benefits of using Pathfinder SSO are:

- **Easy setup.** We've made this the #1 feature of this service. You can get your DEV, TEST, and PROD instances running against most of the available identity providers right away. The Pathfinder SSO service already has integrations to the following identity providers: 
  - IDIR (BC Common Logon Page)
  - BCeID Basic (BC Common Logon Page) -- Allows login only with BCeID _Basic_
  - BCeID Business (BC Common Logon Page) -- Allows login only with BCeID _Business_
  - BCeID Basic & Business(BC Common Logon Page) -- Allows login with BCeID _Basic_ or BCeID _Business_
  - GitHub _only in DEV and TEST environments at this time_

- **OIDC protocol.** Where certain identity providers (BCeID in particular) support SAML protocol when used directly, Pathfinder SSO brokers the SAML connection and lets you use OIDC instead. OIDC is more common and simpler to set up in modern programming stacks.
- **Session Management.** Some identity providers don't offer advanced session management capabilities.
</details>

<details>
<summary><b>WHY NOT PATFINDER SSO?</b></summary>
 <br>
 
  It is technically possible to integrate directly with the various identity providers instead of using OCP-SSO. Architectural reasons for direct integration include:

- **High Availability Requirements.** The Pathfinder SSO service has no formal published service level agreements (see [BC Government SSO Service Definition](https://developer.gov.bc.ca/BC-Government-SSO-Service-Definition)). Although there is a dedicated operations team monitoring, patching, and troubleshooting the service, they take weekends off and have not engineered for 99.999% uptime. If you have a mission-critical application, think seriously about whether this service fits into your architecture.
- **High Volume Expectations.** The service is shared by many dozens of applications. If one application starts sending millions of login requests, the service itself can experience service degradation which is felt by all the users of all the applications. Pathfinder SSO is managed on the OpenShift Platform and scales fluidly, but there are limits to the resources it can consume.
- **Unique Configuration Needs.** New customers no longer receive a dedicated realm where they can experiment and invent on top of the platform (see "What's Changed" below). 
- **BC Services Card Integration Requirements.** Because of the high-security nature of the BC Services Card identity and the private information that is available in the context of a login, BCSC is not allowed to be shared between applications. In a dedicated realm the BCSC integration, once approved and configured by IDIM, can be set up. Since we are not offering dedicated realms at this time, teams that need to integrate with BCSC will need to find another solution (see [BC Services Card Integration](https://github.com/bcgov/ocp-sso/wiki/BC-Service-Card-Integration) for useful advice).
</details>

<details>
<summary><b>WHAT'S CHANGED</b></summary>
<br>

As of 2021, the Pathfinder SSO service has changed it's service offering. Existing customers will not be affected, but new customers will experience a different service offering.

* Previously, customers were provisioned their very own KeyCloak *realm*. A realm is like a security zone that is protected from the configuration changes made by other realms. Each team worked in their own realm and was given access to the KeyCloak administration console for their realm where they could make any changes they wanted to.
* In 2020, the OCP-SSO service started to hit maximum capacity for realms in a way that was not possible to mitigate via the usual vertical and horizontal scaling approaches. The KeyCloak product was not designed to handle an unlimited number of realms and we managed to find the limit (unfortunately!).
* Until such time as we have another production instance of KeyCloak that can start adding new realms, new customers will now be added to one of the specially configured *standard realms*. Instead of receiving an entire realm per team, they will receive a pre-configured client inside an existing realm. There is no compromise to the security in this configuration, but it does mean that teams will no longer receive credentials to log on to the KeyCloak server and make changes to their configuration. Changes will be made by the operations team in response to requests for now (we're working on automations to solve this problem). Although this is a compromise in terms of the flexibility of the service, it actually makes setting up simpler and faster for teams.
* New customers get an easy-to-set-up *authentication* component. What about *authorization*? KeyCloak includes features that allow administrators to define roles and groups and assign users to these roles and groups. When a user logs in, their authorization context(s) come through to the application in the form of claims inside their token. The application can check the user's role and/or group membership and execute authorization-aware application logic based on the values. This feature is used by many of the existing applications supported by Pathfinder SSO (but not all of them). Because using this feature requires access to the KeyCloak administration console (or at least API) in order to administrate, it is not available to new customers that do not have their own realm (it would be a potential security breach to allow realm management in a realm shared by many applications). If you need an architectural solution for authorization, see [Handling Authorization](https://github.com/bcgov/ocp-sso/wiki/Handling-Authorization) for useful advice. We are working on providing authorization capabilities to customers in the standard realm, but at this time any authorization features must be handled by means of a request to the operations team.
* We have removed GitHub as an IDP in the production versions of the standard realms. The IDP is still available in dedicated realms and may return to the standard realms pending security review. GitHub is still available as an IDP in the DEV and TEST versions of the service, for teams that find that useful during development cycles.
</details>

---------------------------------------------------------------------------------------------
## SSO Onboarding
<details>
<summary><b>IF YOUR PROJECT REQUIRES ONLY IDIR</b></summary>
<br>

Use the [Pathfinder SSO Client Request Web App](https://bcgov.github.io/sso-requests/). If you are looking for integration for IDIR login the process is completely self-serve and takes only minutes. You will need an IDIR to log in and you _should_ be a product owner, product admin, or team lead for a project. Once the automated provisioning is complete, your client details will be available securely through the web app.

The new tool is swiftly adding support for the BCeID request process. The GitHub-based process described below will be deprecated in Fall 2021.
</details>

<details>
<summary><b>IF YOUR PROJECT REQUIRES ONLY BCeID</b></summary>


####  Make a DevOps request <a name="devopsreq"></a>
Go to the [DevOps Requests Page](https://github.com/BCDevOps/devops-requests/issues) and create a "New Issue" of type "Request for a Pathfinder SSO > > Client in a standard realm". You will have to fill in a bunch of information and send an email to our team (see details in the issue template).

#### Meet the Pathfinder SSO team <a name="meetpathfinder"></a>
The Pathfinder SSO team will book a meeting with your product owner to make sure we are all on the same page. 

#### Receive client details <a name="getdetails"></a>
The Pathfinder SSO team will provision your DEV and TEST clients right away. You will be provided the client name and secret for each environment via a secure channel. The PROD client will be provisioned upon approval from the IDIM team.

#### Get approval from IDIM for BCeID <a name="idim"></a>
The IDIM team will review this information in your request and will be in touch with you at the email provided in the GitHub request. When the approval process is complete, the Pathfinder SSO team will provision the PROD client and provide the client name and secret via a secure channel.
</details>

<details>
<summary><b>START USING OIDC CLIENT CONFIGURATION</b></summary>
<br>

Once you have your client details, you can configure your application to use the service for your application login. For helpful advice on integration see [Using Your SSO Client](https://github.com/bcgov/ocp-sso/wiki/Using-Your-SSO-Client).
</details>

<details>
<summary><b>GET HELP AND ADVICE FROM THE PATHFINDER SSO COMUNITY</b></summary>
<br>

Many development teams have gone through similar processes in exploring Pathfinder SSO integration with their applications. When you have questions or issues, it is highly likely that someone in the community has had a similar experience previously. These issues may already have a solution or are actively resolving. Here are some ways to get Pathfinder SSO help:
- FAQ's - The Pathfinder SSO team tracks some frequently asked questions and with answers are made available through the following link: [FAQ's](https://github.com/bcgov/ocp-sso/issues?q=is%3Aopen+is%3Aissue+label%3AFAQ).
- We encourage you to join the Pathfinder SSO community on [RocketChat](https://chat.developer.gov.bc.ca/home) and post questions there. Be specific and clear when raising questions or issues and include your user case and expected results.
- If you find a problem, issue or a bug, please create a GitHub issue [here](https://github.com/bcgov/ocp-sso/issues) first, and let the team know by posting in RocketChat.
- The team prefers the channels described above, but if you need to send a message to the team, please email the [Product Owner](mailto:bcgov.sso@gov.bc.ca).

Within RocketChat if you see someone asking questions or have issues for which you may have a solution, please feel free to help out and contribute in RocketChat. We very much appreciate your contributions.

-----------------------------------------------------------------------------------------------------------