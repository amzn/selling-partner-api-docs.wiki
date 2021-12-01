### Import an SP-API model into Postman 

1. Go to the Selling Partner API Model’s GitHub repository at [https://github.com/amzn/selling-partner-api-models/tree/main/models](https://github.com/amzn/selling-partner-api-models/tree/main/models).
1. Download the API JSON file by navigating to the folder of the API you want to download, then clicking on the JSON file to view it. 
1. Click **Raw** and then right-click and select **Save As**.
1. Open Postman and import your saved .json file.

[![Importing video thumbnail](https://m.media-amazon.com/images/G/01/spapi/ImportModelPostmanVideo_TM.png)](https://m.media-amazon.com/images/G/01/spapi/ImportModeltoPostmanCollection2.mp4 "Import a model into Postman video")

***
## Generate an LWA Access Token using Postman

* Make a ```POST``` call to ```https://api.amazon.com/auth/o2/token```.
* Click the **Body** tab, select **x-www-form-urlencoded** and add the ```grant type```, ```refresh token```, ```client_id``` and ```client_secret``` values. You can get the ```client_id``` and ```client_secret``` after you [register your app](https://github.com/amzn/selling-partner-api-docs/blob/main/guides/en-US/developer-guide/SellingPartnerApiDeveloperGuide.md#step-1-request-a-login-with-amazon-access-token).
* Click **Send**. 

The response returns the Access Token that you can use to authenticate yourself for SP-API.

[![LWA Access Token thumbnail](https://m.media-amazon.com/images/G/01/spapi/LWAAccessTokenVideo_TM.png)](https://m.media-amazon.com/images/G/01/spapi/LWA_Access_Token_wPostman.mp4 "Generate an LWA Access Token video")

***
### Generate temporary credentials using AWS STS

**This step is required if your application ID is associated with an IAM role.**

* Make a GET call to ```https://sts.amazonaws.com (https://sts.amazonaws.com/)```. 
* Add ```/?Version=2011-06-15&Action=AssumeRole&RoleSessionName=Test&RoleArn=ARN &DurationSeconds=3600``` to the request or use the **Params** tab to add these values. 
* On the **Authorization** tab, add your AWS **AccessKey**, AWS **SecretKey**, **AWS Region**, and make sure the **Service Name** is “sts”.

[![Generate temp credentials thumbnail](https://m.media-amazon.com/images/G/01/spapi/TempCredentialsSTSVideo_TM.png)](https://m.media-amazon.com/images/G/01/spapi/Temp_Credentials_AWS_STS.mp4 "Generate temp credentials with AWS STS video")

***


### Make a call to an SP-API endpoint

For example: you can make a GET call to ```https://sellingpartnerapi-na.amazon.com/sellers/v1/marketplaceParticipations``` from the [Seller API](https://github.com/amzn/selling-partner-api-models/blob/main/models/sellers-api-model/sellers.json). 

1. Import sellers.json to create the Sellers API postman collection.
1. Choose ```get Marketplace Participations```.
1. On the **Authorizations** tab, add the ```AccessKey```, ```Secretkey```, and ```AWS Region```.
1. Add the ```ServiceName``` as *execute-api*.
1. On the **Headers** tab, add the ```x-amz-access-token``` value that you received from the step "*Generate an LWA Access Token using Postman*" to successfully make the call.

[![Make a call to endpoint thumbnail](https://m.media-amazon.com/images/G/01/spapi/SPAPIEndpointVideo_TM.png)](https://m.media-amazon.com/images/G/01/spapi/Call_SPAPI_Endpoint.mp4 "Make a call to an endpoint video")

***
### Make a call to a Sandbox endpoint

* See the SP-API Sandbox endpoints in the [Selling Partner API Developer Guide](https://github.com/amzn/selling-partner-api-docs/blob/main/guides/en-US/developer-guide/SellingPartnerApiDeveloperGuide.md#selling-partner-api-sandbox-endpoints).
* Calling the SP-API Sandbox endpoints are similar to making an SP-API call. The endpoint is different for Sandbox and data will be returned matching the response of sandbox object for that API if all required parameters are added and the request is valid.

[![Make a call to sandbox thumbnail](https://m.media-amazon.com/images/G/01/spapi/SandboxEndpointVideo_TM.png)](https://m.media-amazon.com/images/G/01/spapi/Call_Sandbox_Endpoint.mp4 "Call the Sandbox Endpoint")

