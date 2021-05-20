<details>
  <summary>How do I convert my existing app to include the new SP API?</summary>

In [Step 3](https://github.com/amzn/selling-partner-api-docs/blob/main/guides/en-US/migration-guide/selling-partner-api-migration-guide.md#step-3-convert-your-amazon-mws-application-into-a-hybrid-selling-partner-api-application) of the **Amazon MWS to Selling Partner API Migration Guide**, when you click **Edit App** you can choose **MWS and SP-API** as the **API Type** for hybrid scenarios.

Amazon MWS authorizations are not affected when you make this selection. If you decide to create a new app, it can only integrate with SP-API.

**Note**: If you recently submitted an update to your Appstore Listing details and do not see the **Edit App** button; your Appstore Listing may be under review or pending translation. This will prevent you from making any updates until we post your updated Listing details.
</details>

<details>
 <summary>Will current MWS API requests continue working if I switch the app to the hybrid application (Amazon MWS and SP API)?</summary>

Yes, Amazon MWS operations will continue to work with a hybrid app. Even after we publish the hybrid app, the only thing that changes is the authorization workflow that switches to Oauth from AppStore and nothing affects the MWS calls or authorizations. Existing Amazon MWS authorizations can be migrated to SP-API using the Selling Partner API for Authorization only after the hybrid app is published. More information is available in the [Authorization API Use Case Guide](https://github.com/amzn/selling-partner-api-docs/blob/main/guides/en-US/use-case-guides/authorization-api-use-case-guide/authorization-api-use-case-guide-v1.md).
</details>

<details>
  <summary>I am a Selling Partner with a private Amazon MWS application used only by my organization, and want to integrate with SP-API. How do I do this?</summary>

Please note, the Migration notice is currently directed to third-party developers with public Amazon MWS or SP-API applications. Selling Partners with private applications are not required to make these updates by September 30th, 2021. However you can still take action to integrate at this time if you chose to.

The steps for a private application to integrate with SP-API are not too different from the guidance provided for third-party applications. Follow the same steps provided in the [Amazon MWS to Selling Partner API Migration Guide](https://github.com/amzn/selling-partner-api-docs/blob/main/guides/en-US/migration-guide/selling-partner-api-migration-guide.md), excluding Steps 6 and 7.

**Note**: In [Step 4. Implement an authorization workflow](https://github.com/amzn/selling-partner-api-docs/blob/main/guides/en-US/migration-guide/selling-partner-api-migration-guide.md#step-4-implement-an-authorization-workflow), you'll use the **Self authorization** workflow mentioned in the [Selling Partner API Developer Guide](https://github.com/amzn/selling-partner-api-docs/blob/main/guides/en-US/migration-guide/selling-partner-api-migration-guide.md#step-4-implement-an-authorization-workflow). 

</details>