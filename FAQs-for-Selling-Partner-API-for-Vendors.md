<details>
  <summary>Who can help add vendor codes to my Vendor Central account?</summary>
  
  If you use a single vendor group to manage all of your vendor codes, you can authorize an application to access the data in that vendor group. To do this,  [register as a developer](https://github.com/amzn/selling-partner-api-docs/blob/main/guides/en-US/developer-guide/SellingPartnerApiDeveloperGuideForVendors.md#registering-as-a-developer) using the credentials for the Vendor Central account associated with the vendor group.

  To be sure that your vendor group contains all of the vendor codes that you want your application to access, [check the vendor codes in your vendor group](https://github.com/amzn/selling-partner-api-docs/blob/main/guides/en-US/developer-guide/SellingPartnerApiDeveloperGuideForVendors.md#to-check-the-vendor-codes-in-your-vendor-group). If you need to, you can [add or remove vendor codes from your vendor group](https://github.com/amzn/selling-partner-api-docs/blob/main/guides/en-US/developer-guide/SellingPartnerApiDeveloperGuideForVendors.md#to-add-or-remove-vendor-codes-from-your-vendor-group) at any time.

  To add or remove vendor codes from your vendor group:

  1.  Go to [Vendor Central](https://vendorcentral.amazon.com). See [Vendor Central URLs](https://github.com/amzn/selling-partner-api-docs/blob/main/guides/developer-guide/SellingPartnerApiDeveloperGuideForVendors.md#vendor-central-urls) for a list of URLs by country.
  2.  Sign in using the credentials for the Vendor Central account with the vendor group for which you want to add or remove vendor codes.
  3. Click the Support link at the top of the page.
  4. On the Support page, click the Contact Us button.
  5. On the Contact Amazon support page, click Settings and Account Management, then choose Account Settings.
  6. In the Settings and Account Management box, at the bottom, click Still need help?.
  7. Follow the instructions to contact Amazon support.
  
  </details>

<details>
 <summary>Is there an additional price for adopting Vendor APIs?</summary>
 
 No, it is a free service and you can start Vendor API integration by [registering as a developer.](https://github.com/amzn/selling-partner-api-docs/blob/main/guides/en-US/developer-guide/SellingPartnerApiDeveloperGuideForVendors.md#registering-as-a-developer)

 Note: To register as a developer, you will need to create an Amazon Web Service (AWS) account. 
  * Identity and Access Management (IAM) is a feature offered at no additional charge. 
  * If you sign up for the free tier and the only AWS service you use is IAM, your account should continue to be free. You might incur charges after 12 months for the use of other AWS services by your users, if you use any other AWS services.
  * You can reference the [IAM Pricing FAQ](https://aws.amazon.com/iam/faqs/?nc=sn&loc=5#Pricing) and the [AWS Free tier info](https://aws.amazon.com/free/) which includes information about which services always have free usage tiers or limits and which ones have 12 month free trials.

</details>

<details>
 <summary>Do I need to register separate application clients for Retail and Direct Fulfillment (DF) API access?</summary>

No. API integration is based on access to specific roles. You can create one application client and add the required roles to have access to the APIs. So one application can have both the roles, if you need access to both Retail and DF APIs. 
</details>

<details>
 <summary>What can I do if my developer profile is not approved?</summary>

You can appeal the decision via a support case with our vetting team, and they will provide insight on the missing details or any relevant changes that the submission needs to have to get the application approved. 
</details>

<details>
 <summary>I have multiple vendor groups, do I need to submit a developer profile for all Vendor groups?</summary>

Yes. If you use multiple vendor groups to manage your vendor codes, for Selling Partner API integrations we recommend that you either:
a. Create a new vendor group containing all of the vendor codes you need.
or 
b. Choose an existing vendor group and add the vendor codes that you need. You can add or remove vendor codes in a vendor group at any time. However once you have registered as a developer, you cannot change the vendor group associated with that developer. 

If you want to maintain separate API integrations for different businesses, you can. To do this, register as a developer separately for each vendor group that you want to access. Then you can develop separate API integrations with each registered developer.
</details>

<details>
 <summary>Where can I find documentation related to Vendor API?</summary>

You can go to the [References](https://github.com/amzn/selling-partner-api-docs/tree/main/references) or [Guides](https://github.com/amzn/selling-partner-api-docs/tree/main/guides/en-US/use-case-guides) folders in this repository or you can navigate to the “Integration” > “API Integration” section of your Vendor Central account, and click on the “API Documentation” hyperlink to download the documentation.

The “Getting Started” page under the “Integration” menu item also has additional details including FAQs on EDI vs API usage.
</details>

<details>
 <summary>What are the available APIs and operations for Selling Partner API for Vendors?</summary>

The current offerings include APIs for following business functions: 

**Direct Fulfillment**
* **Orders**: The Orders API will enable vendors to get purchase orders from Amazon and Acknowledge orders. [Swagger model](https://github.com/amzn/selling-partner-api-models/blob/main/models/vendor-direct-fulfillment-orders-api-model/vendorDirectFulfillmentOrdersV1.json) | [API Reference](https://github.com/amzn/selling-partner-api-docs/blob/main/references/vendor-direct-fulfillment-orders-api/vendorDirectFulfillmentOrdersV1.md) | [Use Case Guide](https://github.com/amzn/selling-partner-api-docs/blob/main/guides/en-US/use-case-guides/vendor-direct-fulfillment-apis-use-case-guide/vendor-direct-fulfillment-apis-use-case-guide.md)
* **Shipping**: The Shipping API will enable vendors to send shipment confirmations, request and download shipping labels, download customer invoices (IN only), download packing slips, send shipment status updates for vendor own carrier(VOC). [Swagger model](https://github.com/amzn/selling-partner-api-models/blob/main/models/vendor-direct-fulfillment-shipping-api-model/vendorDirectFulfillmentShippingV1.json) | [API Reference](https://github.com/amzn/selling-partner-api-docs/blob/main/references/vendor-direct-fulfillment-shipping-api/vendorDirectFulfillmentShippingV1.md) | [Use Case Guide](https://github.com/amzn/selling-partner-api-docs/blob/main/guides/en-US/use-case-guides/vendor-direct-fulfillment-apis-use-case-guide/vendor-direct-fulfillment-apis-use-case-guide.md)
* **Payments**: The Payments API will enable vendors to submit invoices. [Swagger model](https://github.com/amzn/selling-partner-api-models/blob/main/models/vendor-direct-fulfillment-payments-api-model/vendorDirectFulfillmentPaymentsV1.json) | [API Reference](https://github.com/amzn/selling-partner-api-docs/blob/main/references/vendor-direct-fulfillment-payments-api/vendorDirectFulfillmentPaymentsV1.md) | [Use Case Guide](https://github.com/amzn/selling-partner-api-docs/blob/main/guides/en-US/use-case-guides/vendor-direct-fulfillment-apis-use-case-guide/vendor-direct-fulfillment-apis-use-case-guide.md)
* **Transactions**: The Transactions API will provide vendors visibility on processing status of Order Acknowledgement, Shipment Confirmation, Shipping Label Request, Inventory Feed. [Swagger model](https://github.com/amzn/selling-partner-api-models/blob/main/models/vendor-direct-fulfillment-transactions-api-model/vendorDirectFulfillmentTransactionsV1.json) | [API Reference](https://github.com/amzn/selling-partner-api-docs/blob/main/references/vendor-direct-fulfillment-transactions-api/vendorDirectFulfillmentTransactionsV1.md) | [Use Case Guide](https://github.com/amzn/selling-partner-api-docs/blob/main/guides/en-US/use-case-guides/vendor-direct-fulfillment-apis-use-case-guide/vendor-direct-fulfillment-apis-use-case-guide.md)
* **Inventory**: The Transactions API will let vendors submit changes to their inventory levels of existing items. Listing of new items is not supported via this API. [Swagger model](https://github.com/amzn/selling-partner-api-models/blob/main/models/vendor-direct-fulfillment-inventory-api-model/vendorDirectFulfillmentInventoryV1.json) | [API Reference](https://github.com/amzn/selling-partner-api-docs/blob/main/references/vendor-direct-fulfillment-inventory-api/vendorDirectFulfillmentInventoryV1.md) | [Use Case Guide](https://github.com/amzn/selling-partner-api-docs/blob/main/guides/en-US/use-case-guides/vendor-direct-fulfillment-apis-use-case-guide/vendor-direct-fulfillment-apis-use-case-guide.md)


**Retail Procurement**
* **Orders**: Using the Orders API, vendors can receive purchase orders, updates to the orders and send order acknowledgements. [Swagger model](https://github.com/amzn/selling-partner-api-models/blob/main/models/vendor-orders-api-model/vendorOrders.json) | [API Reference](https://github.com/amzn/selling-partner-api-docs/blob/main/references/vendor-orders-api/vendorOrders.md) | [Use Case Guide](https://github.com/amzn/selling-partner-api-docs/blob/main/guides/en-US/use-case-guides/vendor-retail-procurement-apis-use-case-guide/vendor-retail-procurement-apis-use-case-guide.md)
* **Shipment**: Vendors can use the Shipment API to send shipment confirmations to Amazon. [Swagger model](https://github.com/amzn/selling-partner-api-models/blob/main/models/vendor-shipments-api-model/vendorShipments.json) | [API Reference](https://github.com/amzn/selling-partner-api-docs/blob/main/references/vendor-shipments-api/vendorShipments.md) | [Use Case Guide](https://github.com/amzn/selling-partner-api-docs/blob/main/guides/en-US/use-case-guides/vendor-retail-procurement-apis-use-case-guide/vendor-retail-procurement-apis-use-case-guide.md)
* **Payments**: Vendors can use the Payments APIs to submit invoices to Amazon. [Swagger model](https://github.com/amzn/selling-partner-api-models/blob/main/models/vendor-invoices-api-model/vendorInvoices.json) | [API Reference](https://github.com/amzn/selling-partner-api-docs/blob/main/references/vendor-invoices-api/vendorInvoices.md) | [Use Case Guide](https://github.com/amzn/selling-partner-api-docs/blob/main/guides/en-US/use-case-guides/vendor-retail-procurement-apis-use-case-guide/vendor-retail-procurement-apis-use-case-guide.md)
* **Transaction**: Vendors can use these this API to check the transaction status of the shipment confirmations, purchase order acknowledgments. [Swagger model](https://github.com/amzn/selling-partner-api-models/blob/main/models/vendor-transaction-status-api-model/vendorTransactionStatus.json) | [API Reference](https://github.com/amzn/selling-partner-api-docs/blob/main/references/vendor-transaction-status-api/vendorTransactionStatus.md) | [Use Case Guide](https://github.com/amzn/selling-partner-api-docs/blob/main/guides/en-US/use-case-guides/vendor-retail-procurement-apis-use-case-guide/vendor-retail-procurement-apis-use-case-guide.md)

</details>

<details>
 <summary>What role do I need for the API integration access?</summary>

* For **Direct Fulfillment API** access, you must have the **Direct-to-Consumer Shipping** role added to your application client. 
NOTE: **Direct-to-Consumer Shipping** is a restricted role.  Restricted roles allow access to Personally Identifiable Information (PII) about Amazon Buyers so you will be required to provide additional information about your data use and security controls.
* For **Retail Procurement API** access, you must have the **Amazon Fulfillment** role added to your application client.
</details>

<details>
 <summary>What should be the correct IAM Amazon Resource Name (ARN) value to be added during registering my application?</summary>

When registering your application, the IAM ARN that you provide must be for the IAM entity to which you attached the IAM policy from [Step 3. Create an IAM policy](https://github.com/amzn/selling-partner-api-docs/blob/main/guides/en-US/developer-guide/SellingPartnerApiDeveloperGuideForVendors.md#step-3-create-an-iam-policy). 

In this workflow, that IAM entity is the IAM role from [Step 4. Create an IAM role](https://github.com/amzn/selling-partner-api-docs/blob/main/guides/en-US/developer-guide/SellingPartnerApiDeveloperGuideForVendors.md#step-4-create-an-iam-role). If you register your application using your IAM user, be sure that the IAM policy is attached to it. Otherwise your calls to Selling Partner API will fail. 

We recommend registering your application using an IAM role to help you better control access to your AWS resources.

These steps are available in the Selling Partner API Developer Guide for Vendors under [Register your application](
https://github.com/amzn/selling-partner-api-docs/blob/main/guides/en-US/developer-guide/SellingPartnerApiDeveloperGuideForVendors.md#step-6-register-your-application)

</details>

<details>
 <summary>What are the regions in which Vendor API is currently available?</summary>
Our vendor API integration features and support operations are available in the following regions and marketplaces:

* NA: (US, CA, MX)  
* EU: (ES, UK, FR, DE, IT) 
* India: (IN)
* FE: (JP, AU, SG)

Make sure to enable the API integration using the correct vendor code, region, and country since this is not yet available in all marketplaces.

</details>

<details>
 <summary>Is there a sandbox environment for Vendor API?</summary>

Yes. The Selling Partner API provides a sandbox environment that allows you to test your applications without affecting production data or triggering real-world events. Making sandbox calls to the Selling Partner API is identical to making production calls except you direct the calls to the Selling Partner API sandbox endpoints. 

The authorization and authentications models are the same for sandbox calls and production calls. Calling the sandbox endpoints returns static, mocked responses for all Selling Partner APIs. You can refer to these mocked responses in the Swagger model JSON file for the API that you want to call. For more information, see [How to make a sandbox call to the Selling Partner API](https://github.com/amzn/selling-partner-api-docs/blob/main/guides/en-US/developer-guide/SellingPartnerApiDeveloperGuideForVendors.md#how-to-make-a-sandbox-call-to-the-selling-partner-api) and [Selling Partner API sandbox endpoints](https://github.com/amzn/selling-partner-api-docs/blob/main/guides/en-US/developer-guide/SellingPartnerApiDeveloperGuideForVendors.md#selling-partner-api-sandbox-endpoints).

</details>

<details>
 <summary>Is there a list of 3rd party providers for Vendor API?</summary>

Yes, a list of third-party developers is available in the Vendor Central documentation available at [https://m.media-amazon.com/images/G/01/RAPI-P0/documentation/docs/Developer_Tools/APIDocs._TTH_.zip](https://m.media-amazon.com/images/G/01/RAPI-P0/documentation/docs/Developer_Tools/APIDocs._TTH_.zip).

</details>

<details>
 <summary>Can Vendor API be integrated through EDI?</summary>

No, Vendor API is built on the Selling Partner API (SP-API) and the registration process and integration is described in the [Selling Partner Developer Guide for Vendors](https://github.com/amzn/selling-partner-api-docs/blob/main/guides/developer-guide/SellingPartnerApiDeveloperGuideForVendors.md#what-is-the-selling-partner-api).

</details>

<details>
 <summary>How do I get an access token for the API requests?</summary>
A Login with Amazon (LWA) access token authorizes your application to take certain actions on behalf of a selling partner. An access token expires one hour after it is issued, and must be included with every request to the Selling Partner API.

For more information, see the [Connecting to the Selling Partner API](https://github.com/amzn/selling-partner-api-docs/blob/main/guides/en-US/developer-guide/SellingPartnerApiDeveloperGuideForVendors.md#connecting-to-the-selling-partner-api) within the Selling Partner Developer Guide for Vendors.

</details>




