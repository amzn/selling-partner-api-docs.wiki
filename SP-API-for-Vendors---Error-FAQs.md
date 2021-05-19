<details>
  <summary>Why am I getting an "403: Unauthorized - Access Denied" error for my API request after completing registration successfully?</summary>

Use these troubleshooting steps for "Access Denied" errors:

1. Check the API operation you are calling and verify your application has access to that API. To verify role permissions, navigate to **Integration** > **API Integration** and click **Edit App** to view the **App registration** form. The check boxes selected in the **Roles** section will tell you what role you have added to your application. 

If you are missing the role you need to access the API, navigate to your **Developer Profile** page to request access to the role. Note that Direct Fulfillment requires a restricted role and you may need to re-submit your Developer Profile to request access to it. After the role is added, re-authorize your application (i.e. Generate a new Login with Amazon (LWA) Refresh token to make valid API calls). 

2. Next, verify your IAM ARN added to the application. The IAM ARN added should be the one the IAM policy was attached to during [step 3](https://github.com/amzn/selling-partner-api-docs/blob/main/guides/en-US/developer-guide/SellingPartnerApiDeveloperGuide.md#step-3-create-an-iam-policy) in the registration process. 

  * If IAM ARN is IAM Role, ensure the IAM policy is attached to the **role**. 
  * If IAM ARN is IAM User, ensure the IAM policy is attached to the **user** and there is not an IAM Role created.

**Note**: If the IAM ARN added to the application is IAM Role, you must use AWS STS to request temporary credentials and a session token that must be added to your request with the LWA Access Token. 

When you send HTTP requests to SP API, you sign the requests to allow Amazon to identify who sent them. You sign requests using your AWS access keys; consisting of an access key ID and a secret access key. If you registered your application with IAM Role, you need to use the [AWS Security Token Service \(STS\)](https://docs.aws.amazon.com/STS/latest/APIReference/welcome.html) to request temporary AWS access keys to sign your requests.

For more information about using AWS STS and AWS SDKs that can help with your implementation, see [Requesting temporary security credentials](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_temp_request.html) in the AWS documentation. 

3. Check that your access token has not expired. Access tokens expire one hour after it is issued and must be renewed before sending it with requests to SP API (if expired).

**If you have performed these troubleshooting steps and the issue persists, please open a case with Amazon Support for further troubleshooting.** Include these details in your support case:

* Application ID
* Request ID with timestamp
* API operation (specify if it is a sandbox request)
* Error response received
</details>

<details>
  <summary>Why am I getting a 500 error when making a request to a sandbox endpoint?</summary>
The SP API sandbox works like many mocking frameworks; it uses pattern matching to return a specified response when the specified parameters are present. A developer receives a response defined in the x-amazon-spds-sandbox-behaviors object when they send a request that matches the specified parameters.

If the request sent to the sandbox endpoint does not match the parameter values in the x-amazon-spds-sandbox-behaviors object, you will receive a "500 Internal Server Error" in the response. You must send the request with the exact values specified in the model. 

If the API requires any parameters that are not specified in the x-amazon-spds-sandbox-behaviors object, the sandbox provides the response regardless of the parameter values in the request, as long as the request is valid.

To learn more about making a sandbox call to SP API, see [The Selling Partner API sandbox](https://github.com/amzn/selling-partner-api-docs/blob/main/guides/en-US/developer-guide/SellingPartnerApiDeveloperGuide.md#the-selling-partner-api-sandbox) section of the [Selling Partner API Developer Guide](https://github.com/amzn/selling-partner-api-docs/blob/main/guides/en-US/developer-guide/SellingPartnerApiDeveloperGuide.md#selling-partner-api-developer-guide).
</details>

<details>
  <summary>Is there a way to access postman collections with examples directly from Vendor Central? Do I need to open a case to request access to them?</summary>

You must open a support case to request postman collections today. We are working to make them available soon in Vendor Central for download.
</details>

<details>
  <summary>Can I test using production data before going live?</summary>

Testing is not available with vendors' production data right now. Vendors can test in the sandbox environment using mock request and responses. Sandbox testing performs syntax and semantic validation but does not perform business validation.

To learn more about making a sandbox call to SP API, see [The Selling Partner API sandbox](https://github.com/amzn/selling-partner-api-docs/blob/main/guides/en-US/developer-guide/SellingPartnerApiDeveloperGuide.md#the-selling-partner-api-sandbox) section of the [Selling Partner API Developer Guide](https://github.com/amzn/selling-partner-api-docs/blob/main/guides/en-US/developer-guide/SellingPartnerApiDeveloperGuide.md#selling-partner-api-developer-guide).
</details>