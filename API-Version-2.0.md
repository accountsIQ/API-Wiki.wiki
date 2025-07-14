The newest version of our API, comes with a new endpoint, and a simplified login experience with OAuth 2.0 authentication.

Our API management has also been streamlined. Within our system, customer administrators can create and manage integration applications and invite developers to the new Developer Portal. None of this requires AIQ or developer assistance. In the Developer Portal, developers can manage their APIs.

## Integration Applications
An integration application needs to be created to get credentials and in that process an invitation to the developer portal is sent out to the assigned developer. See documentation below to create an application and how to use the Developer Portal to call the new endpoints.


* [Create Integration applications and Invite developer](https://help.accountsiq.com/en_GB/manage-integrations/2079829-integrations-application-and-invite)
* [Using the Developer Portal and new API endpoints](https://aiq.helpjuice.com/en_GB/manage-integrations/using-the-developer-portal-and-new-api-endpoint)


## Authentication & Request Header
* [New WSDL Endpoint and Authentication](https://help.accountsiq.com/en_GB/manage-integrations/using-the-developer-portal-and-new-api-endpoint)

## Get and Refresh Tokens
* [TokenGet() API Method](https://help.accountsiq.com/en_GB/manage-integrations/using-the-developer-portal-and-new-api-endpoint)
* [TokenRefresh() API Method](https://help.accountsiq.com/en_GB/manage-integrations/using-the-developer-portal-and-new-api-endpoint)


## List of Accessible Entities 
This endpoint [[GetEntitiesByToken]] provides you with a list of entities that your credentials have access to. These entities returned are the same entities that will be used in the header mentioned above with all requests.


## Calling Other SOAP API Methods
* [See example here](https://help.accountsiq.com/en_GB/manage-integrations/using-the-developer-portal-and-new-api-endpoint)



## See Also
* [[GetEntitiesByToken]]