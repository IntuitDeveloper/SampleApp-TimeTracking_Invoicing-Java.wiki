This guide walks you through the steps necessary to implement Intuit’s OAuth 1.0 flow in your Java app. At the end of this guide you will be able to connect your application to a Intuit Small Business company’s data and make API/SDK calls using Intuit’s Small Business APIs. 

In this guide you will be asked to implement the following:

1. An interface that provides an application specific abstraction for reading and writing OAuth information to your database (i.e. OAuthInfoProvider)
2. Two REST endpoints required for the OAuth 1.0 flow
3. HTML to load the Intuit Anywhere Javascript library and place the Connect To QuickBooks button on your web page
4. HTML to close the Authorization popup and reload the parent page
5. Javascript required to setup the Intuit Anywhere Javascript library

Below is a diagram showing a logical breakout of the code you will have to write.

![Required Implementation Diagram](https://docs.google.com/drawings/d/1Zk0o2_z2hvirxXjeKHdA85LKMxqM_3M3aWbPTywHfAk/pub?w=960&h=720)

### Terms
The following terms will be used a lot so lets give them some brief definitions.

| Term | Defintion |
| ------------- | ------------- |
| Consumer Key  | A value given to you when you create an App on developer.intuit.com  |
| Consumer Secret | A value given to you when you create an App on developer.intuit.com  |
| Request Token | An intermediate value used in the middle of the OAuth flow |
| Request Token Secret | An intermediate value used in the middle of the OAuth flow |
| Access Token | A final value, given during the OAuth flow, that is used in subsequent API/SDK calls|
| Access Token Secret | A final value, given during the OAuth flow, that is used in subsequent API/SDK calls|
| App Company Id | The unique ID of a given company in your database |
| Realm Id | The unique ID of a given company in the Intuit Small Business ecosystem | 

### The Intuit OAuth 1.0 Flow

The OAuth flow must done once for every Small Business company that a given App wants to connect to. This guide assumes that you want just enough information to get OAuth working in your app. For a detailed explanation of Intuit’s OAuth 1.0 flow please see this [page](https://developer.intuit.com/docs/0100_accounting/0060_authentication_and_authorization/connect_from_within_your_app). Intuit is working to implement an OAuth 2.0 flow, but currently OAuth 1.0 is the only way to connect an app to a Small Business company.

### Code Snippets
The code snippets in this guide are based on the Time Tracking sample app. As such, the samples are written in Java using the Spring Framework. 

### Assumptions
This guide makes the following assumptions:

1. You have a developer.intuit.com account
2. You have created an App on developer.intuit.com
3. You have downloaded the Quick Books V3 SDK jar files and included them in your project
4. You have a QuickBooks Online company
5. Your app is comprised of a UI (e.g. Javascript/HTML) and an API (e.g. REST endpoints)
6. You are familiar with Javascript, HTML, and REST

### Define your ia.properties file
The ia.properties file defines a property values that are used by the QuickBooks SDK. This file must be on the classpath to be picked up by the SDK.

The following is a sample ia.properties file:
```
request_token_url=https://oauth.intuit.com/oauth/v1/get_request_token
access_token_url=https://oauth.intuit.com/oauth/v1/get_access_token
authorize_url=https://appcenter.intuit.com/Connect/Begin
oauth_callback_url=http://localhost.intuit.com:8080/request_token_ready
```

The first three values are Intuit URLs that can be considered constants. The final value, oauth_callback_url, should point to the second REST endpoint you implement in this guide, the “Request Token Ready” endpoint.

### Implement the OAuthInfoProvider interface

The OAuthInfoProvider interface defines a set of methods for accessing and persisting OAuth information in your app. You will need to write a class that implements this interface in the context of your application (e.g. using your method for accessing and persisting information in your database). This interface will be used in the REST endpoints you are about to create. 

``` java
public interface OAuthInfoProvider {

    public String getAppToken();

    public String getConsumerKey();
    public String getConsumerSecret();

    public void setRequestTokenValuesForCompany(String appCompanyId, 
        String requestToken, String requestTokenSecret);
    public CompanyRequestTokenSecret getCompanyRequestTokenSecret(String requestToken);
    public void setAccessTokenForCompany(String appCompanyId, 
        String realmId, String accessTokenValues);
}
```

The OAuthInfoProvider interface makes reference to a class called CompanyRequestTokenSecret which is provided below:

```java
public class CompanyRequestTokenSecret {

    private final String appCompanyId;
    private final String requestTokenSecret;

    public CompanyRequestTokenSecret(String appCompanyId, String requestTokenSecret) {
        this.appCompanyId = appCompanyId;
        this.requestTokenSecret = requestTokenSecret;
    }

    public String getAppCompanyId() {
        return appCompanyId;
    }

    public String getRequestTokenSecret() {
        return requestTokenSecret;
    }
}
```

The OAuthInfoProvider and the CompanyRequestTokenSecret classes are not currently provided any Intuit published jar files, so you will need to add these to your project. 

### Implement your “Request Token” REST endpoint

The “Request Token” endpoint is the first of your endpoints that gets invoked during the OAuth 1.0 flow. It is responsible for asking the Intuit OAuth API for a request token tuple (request token and request token secret), persisting said tuple on the appropriate company, and redirecting the user’s browser to Intuit’s “Authorize” URL.

```java
import com.intuit.ia.connection.IAPlatformClient;
import com.intuit.ia.exception.OAuthException;
import oauth.CompanyRequestTokenSecret;
import oauth.OAuthInfoProvider;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RequestMethod;
import org.springframework.web.bind.annotation.RequestParam;
import org.springframework.web.bind.annotation.RestController;

import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;
import java.io.IOException;
import java.util.Map;

@RestController
public class OAuthController {

    private OAuthInfoProvider oAuthInfoProvider = new OAuthInfoProviderImpl();

    @RequestMapping(value = "/request_token", method = RequestMethod.GET)
    public void requestOAuthToken(final HttpServletResponse response,
        @RequestParam(value = "appCompanyId", required = true) String companyId) 
        throws IOException {

        //Instantiate the QuickBook SDK's IAPlatformClient object
        IAPlatformClient client = new IAPlatformClient();
        try {
            /* Use the IAPlatformClient to get a Request Token 
               and Request Token Secret from Intuit */
            final Map<String, String> requestTokenAndSecret =   
              client.getRequestTokenAndSecret(oAuthInfoProvider.getConsumerKey(),  
              oAuthInfoProvider.getConsumerSecret());

            //Pull the values out of the map
            final String requestToken = requestTokenAndSecret.get("requestToken");
            final String requestTokenSecret = 
               requestTokenAndSecret.get("requestTokenSecret");

            /* Persist the request token and request token secret in the app database         
             * on the given company, we will need the Request Token Secret to make the  
             * final request to Intuit for the Access Tokens 
             */
            oAuthInfoProvider.setRequestTokenValuesForCompany(companyId, requestToken, requestTokenSecret);

            // Retrieve the Authorize URL
            final String authURL = client.getOauthAuthorizeUrl(requestToken);

            // Redirect to the authorized URL page
            response.sendRedirect(authURL);

        } catch (OAuthException e) {
            throw new RuntimeException(e);
        }
    }

   // "Request Token Ready" REST endpoint will be implemented here
}
```

### Implement your “Request Token Ready” REST endpoint
The “Request Token Ready” endpoint is the second of your endpoints that gets invoked during the OAuth 1.0 flow. It is responsible for asking the Intuit OAuth API for an access token tuple (access token and access token secret), persisting said tuple on the appropriate company, and redirecting the user’s browser to a web page that will reload the parent page and close the popup.


```java
@RequestMapping(value = "/request_token_ready", method = RequestMethod.GET)
public void requestTokenReady(final HttpServletRequest request, final HttpServletResponse response) throws IOException {
	IAPlatformClient client = new IAPlatformClient();

    final String verifierCode = request.getParameter("oauth_verifier");
    final String realmID = request.getParameter("realmId");
    final String requestToken = request.getParameter("oauth_token");

    final CompanyRequestTokenSecret companyRequestTokenSecret = oAuthInfoProvider.getCompanyRequestTokenSecret(requestToken);

    try {
        final Map<String, String> oAuthAccessToken = client.getOAuthAccessToken(verifierCode, requestToken, companyRequestTokenSecret.getRequestTokenSecret(),
                    oAuthInfoProvider.getConsumerKey(), oAuthInfoProvider.getConsumerSecret());

        final String accessToken = oAuthAccessToken.get("accessToken");
        final String accessTokenSecret = oAuthAccessToken.get("accessTokenSecret");

        oAuthInfoProvider.setAccessTokenForCompany(companyRequestTokenSecret.getAppCompanyId(), realmID,
                   accessToken, accessTokenSecret);

        response.sendRedirect(getProtocolHostnameAndPort(request) + "/app/close.html");
    } catch (OAuthException e) {
        throw new RuntimeException(e);
    }
}

public static String getProtocolHostnameAndPort(final HttpServletRequest request) {
    String protocol = request.getProtocol().split("/")[0].toLowerCase();
    String hostname = request.getServerName();
    int port = request.getServerPort();

    StringBuilder result = new StringBuilder(protocol + "://" + hostname);
    if (port != 80) {
        result.append(":").append(port);
    }

    return result.toString();
}
```

### Add the Connect To QuickBooks button to your UI
Add the Intuit Anywhere javascript to your web page.

```html
<script type="text/javascript" src="https://appcenter.intuit.com/Content/IA/intuit.ipp.anywhere.js"></script>
```

Add the Connect To QuickBooks Button to your web page.

```html
<ipp:connectToIntuit></ipp:connectToIntuit>
```

Once the user has logged into your App (and the AppCompanyId is known), initialize the Intuit Anywhere javascript library by calling the setup() function, specifying the grantUrl, and the appCompanyId as query parameter of the grantUrl. 

```javascript
intuit.ipp.anywhere.setup({ 
grantUrl:"http://localhost.intuit.com:8080/request_token?appCompanyId=<AppCompanyId>"
});
```

*Note: This must done this each time either the user logs in or the Company in question changes (if a user can be associated with more than one Company in your application).*

Finally, if your UI is a Single Page Application. You must do the following every subsequent time you load the view that contains the Connect To QuickBooks button. If you do not do this, the Connect To QuickBooks button will not appear the second time you load the view.

```javascript
intuit.ipp.anywhere.init();
```

### Create a close.html in your UI
The close.html page is used in the very last step of the OAuth flow when the “Request Token Ready”  REST endpoint redirects to to close.html. The code for close.html is below.

*Note: close.html reloads the parent page assuming that your page will no longer show the Connect To QuickBooks button because it has completed the OAuth 1.0 flow for the company in question.*

```html
<!DOCTYPE html>
<html lang="en">
<head>
</head>
<body>
<script type="text/javascript">
    // reload the parent page
    window.opener.location.reload();
    // close the popup
    window.close();
</script>
</body>
</html>
```

### Try it out
At this point you should be able to:

1. Log into your app. 
2. Click the Connect To QuickBooks button
3. Sign In With Your Intuit account
4. Click the Authorize Button
5. Make SDK/API calls against the Company you just authorized using the Realm Id, Access Token, and Access Token Secret



