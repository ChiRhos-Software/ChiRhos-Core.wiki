When you first use ChiRhos you will start by accessing the API via a client ID and client secret. Typically, this is utilised in a machine-to-machine (M2M) scenario and, if this is the architecture you are using, then this is how you may continue to access ChiRhos. It is important to consider whether this is the correct approach by assessing your needs around both _authentication_ and _authorization_.

* Authentication: is the caller who they say they are?
* Authorization: what is the caller allowed to do?

## Machine-to-Machine

In an M2M scenario, the M2M token has privileged rights. For that reason, you would not expose the client ID and client secret to users within your organization. Rather, a user would typically authenticate against your organization's own IDP (such as Entra or Okta) to get a token and call your server application with that token (such as a JWT token in a Bearer header). The server application would validate the user and unwrap the user identifier, then get a M2M token from the ChiRhos-provided IDP using the client ID and client secret that only it knows. When calling ChiRhos, the server application would pass the M2M token received along with a **userId** HTTP header (and optional **roleIds** as well) which are unwrapped from the end user's token.

<img alt="idp_auth_chirhos_flow" src="https://github.com/user-attachments/assets/fd088994-cc1a-4990-b158-abd4e47e64fc" />

In this way, the call to ChiRhos is _authenticated_ by ChiRhos's own M2M token, but _authorized_ by the userId and optional roleIds passed through. It is the responsibility of the calling server to make sure the userId and roleIds are passed in correctly.

## Direct Authentication Mode

In some circumstances you may not have a server application that you can utilize. Your users may authenticate with an IDP but you may only have client-side tools such as a single page web application (SPA), or maybe a mobile application. In this case, you cannot store the client ID and client secret because they would be exposed by anyone looking at the source code of the application itself. In this case, you can utilize an alternative authentication approach in ChiRhos called Direct Authentication. In this mode, you would authenticate the user using your organization's own IDP then pass that JWT Bearer token directly to ChiRhos. ChiRhos will validate that token and use specified name (user ID) and role claims for authorization from the token itself.

<img alt="org_idp_direct_chirhos_flow" src="https://github.com/user-attachments/assets/dd98f151-cafe-4e68-b29d-ce707c70d18c" />

The advantage of this is that no M2M tokens are required (other than for enabling and configuring the Direct Authentication mode). Authentication is handled by ChiRhos against your own IDP, and authorization is via existing user ID and role ID claims.

To support this mode, your IDP must use Open ID Connect and issue a JWT Bearer token that can be passed to ChiRhos. Your user's ID and any roles must be available within the JWT claims. If you have multiple silos, you will need to configure each silo. You can configure multiple external IDPs for one silo, but note that the user ID taken directly from any specified claim, and hence may not be unique across IDPs. The configuration required is as follows:

* Authority: This is the issuer of the token. This must match the issuer exactly (including casing and any trailing slashes)
* Name Claim: The default claim type used for name is **http://schemas.xmlsoap.org/ws/2005/05/identity/claims/nameidentifier**. If the name identifier claim type (user ID) is different, then it can be specified.
* Role Claim: The default claim type used for role is **http://schemas.microsoft.com/ws/2008/06/identity/claims/role** (typical for Entra). If the role identifier claim type is different, then it can be specified.
* Enabled: A simple toggle to enable/disable this Direct Authentication.
* Administrators: a list of user IDs to allow as silo administrators.

To get the current configuration of the Direct Authentication mode for a silo, use the following endpoint:

**GET** /api/v{version}/schema/silo/authentication

To set the configuration, use:

**PUT** /api/v{version}/schema/silo/authentication

To remove a configuration, use (passing *authority* in the query string):

**DELETE** /api/v{version}/schema/silo/authentication

To get the list of available direct authentication modes, any anonymous user can call:

**GET** /api/v{version}/schema/silo/authentication/available

For the above call, note that the **tenant** header needs to be set, as this can't be inferred when the user is anonymous (no client/secret or direct authentication bearer used).

There is one 'special' role that can be assigned to users when in Direct Authentication mode, that of 'Silo Admin'. This has the same effect as a Master Pass key when using standard M2M token mode. The actual role name used in the role claim is:

**chirhos.silo.admin**

This can either be assigned as a role claim in the Bearer token created by your IDP, or it can be 'injected' by adding the user ID to the list of Administrators when configuring the silo authentication. Any user with that role - whether assigned by the IDP or injected later - will have the same rights to manage the silo as the master pass key of the silo.

Note that even with Direct Authentication enabled, there will always be at least one master pass key assigned as it can be used along with an M2M token for recovery if, for example, the IDP changes or is unavailable.






