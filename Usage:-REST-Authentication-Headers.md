## CHEF Server API Authentication

## Amazon S3 REST Authentication
The signature for Authentication Header ([described here](http://docs.aws.amazon.com/AmazonS3/latest/dev/RESTAuthentication.html)) can be built using methods in the plugin.

### Example Data:

```javascript
var secretAccessKey = "wJalrXUtnFEMI/K7MDENG/bPxRfiCYEXAMPLEKEY";
var stringToSign = "GET\n"+
                   "\n"+
                   "\n"+
                   "Tue, 27 Mar 2007 19:36:42 +0000\n"+
                   "/johnsmith/photos/puppy.jpg";
```


### Example Code:
```javascript
var secretAccessKeyB64 = CryptoEncoding.base64Encode(secretAccessKey);
var stringToSignB64 = CryptoEncoding.base64Encode(stringToSign);
var authSignatureB64 = CryptoDigest.hmacSha1(secretAccessKeyB64,stringToSignB64);
```
