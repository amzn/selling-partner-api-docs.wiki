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

Please note, the Migration notice is currently directed to third-party developers with public Amazon MWS or SP-API applications. Selling Partners with private applications are not required to make these updates by July 31, 2022. However you can still take action to integrate at this time if you chose to.

The steps for a private application to integrate with SP-API are not too different from the guidance provided for third-party applications. Follow the same steps provided in the [Amazon MWS to Selling Partner API Migration Guide](https://github.com/amzn/selling-partner-api-docs/blob/main/guides/en-US/migration-guide/selling-partner-api-migration-guide.md), excluding Steps 6 and 7.

**Note**: In [Step 4. Implement an authorization workflow](https://github.com/amzn/selling-partner-api-docs/blob/main/guides/en-US/migration-guide/selling-partner-api-migration-guide.md#step-4-implement-an-authorization-workflow), you'll use the **Self authorization** workflow mentioned in the [Selling Partner API Developer Guide](https://github.com/amzn/selling-partner-api-docs/blob/main/guides/en-US/migration-guide/selling-partner-api-migration-guide.md#step-4-implement-an-authorization-workflow). 

</details>

<details>
  <summary>Is Amazon MWS going away? If so, when?</summary>

Yes, over time the legacy Amazon MWS sections will be deprecated and you will need to migrate to SP-API to continue service. Amazon has chosen a phased deprecation for Amazon MWS, and we will notify you when we deprecate sections of Amazon MWS and give you time and resources to help with migration. 
</details>

<details>
 <summary>Is it mandatory to migrate from Amazon MWS to SP-API?</summary>

You are only required to migrate to SP-API if your integration supports a use case that has been (or is about to be) deprecated in Amazon MWS. 

The first phase of Amazon MWS deprecation began April 6, 2021, for Orders, Reports, and MFN sections for all public applications authorized by selling partners in the Marketplace Appstore. You must migrate by July 31, 2022 to prevent business disruption.

If you do not support these use cases, no action is required at this time.
</details>

<details>
  <summary>What does "support for Amazon MWS Orders, Reports, and Merchant Fulfillment Network (MFN) sections will be discontinued" mean?</summary>
  
Discontinuing support means that API calls *from public applications* using the **specified sections** of Amazon MWS will not be successful after July 31, 2022. 

Calls to all other Amazon MWS sections (operations and paths) will continue to be successful on and after July 31, 2022, as they are today.

Private applications can continue to successfully call the specified sections after July 31, 2022 and are not required to migrate at this time.
</details>

<details>
  <summary>Can I use the reports_2021-06-30 or the feeds_2021-06-30 models for my migration? Is the new version of Reports API or Feeds API available in production?</summary>

The reports_2021-06-30 and the feeds_2021-06-30 APIs are available to use in applications. 

See the [Reports API Reference v2021-06-30](https://github.com/amzn/selling-partner-api-docs/blob/main/references/reports-api/reports_2021-06-30.md) / [Reports API Use Case Guide v2021-06-30](https://github.com/amzn/selling-partner-api-docs/blob/main/guides/en-US/use-case-guides/reports-api-use-case-guide/reports-api-use-case-guide_2021-06-30.md) or the [Feeds API Reference v2021-06-30](https://github.com/amzn/selling-partner-api-docs/blob/main/references/feeds-api/feeds_2021-06-30.md) / [Feeds API Use Case Guide v2021-06-30](https://github.com/amzn/selling-partner-api-docs/blob/main/guides/en-US/use-case-guides/feeds-api-use-case-guide/feeds-api-use-case-guide_2021-06-30.md) for more information. 
</details>

<details>
  <summary>My Seller Account has been deactivated. How can I proceed with migration?</summary>
  
 Please contact Seller Central Support to request your account be re-activated at [Get Support](https://sellercentral.amazon.com/help/hub/support/INTENT_CTI_ReinstateYourAccount). 
</details>

<details>
  <summary>Are there any additional resources available for Chinese developers?</summary>

Yes! From now through September 30, 2021, Amazon Web Services (AWS) China will provide free one-to-one consultation for customers who speak Chinese and are interested in migrating their app integration to SP-API. Our technical experts will help tailor a migration solution suitable for your business development. 

You can also get a $200 credit once you sign up for an AWS account: [http://s.v-event.cn/v8/114](http://s.v-event.cn/v8/114)

To request support from AWS China, please visit the SP-API migration solution website and fill out the contact form:
[https://aws.amazon.com/cn/campaigns/sp-api-contact-us/](https://aws.amazon.com/cn/campaigns/sp-api-contact-us/)

For more information, you can call the AWS China support team at: +86 1010 0866
</details>
