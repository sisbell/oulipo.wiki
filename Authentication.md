XanAuth authenticates and authorize services with unique addresses. This allows the user to maintain a single identity across multiple oulipo nodes in the network.

# Motivation
XanAuth key-based authentication concept is extendible through the use of JWT. It also adds ways to provide 'scopes' to authorize access to resources and documents.

This implementation is interoperable with existing systems because it uses digitally signed JSON Web Tokens (JWT) to package authentication requests. JWT is already used in numerous places, including OpenID Connect and Google Wallet. It has various implementations within the general community.

XanAuth expands on the existing uses of JWT by allowing the issuer to be any peer in the network. This will be key in operating a federated network (Xanadu Principle 2 - Every Xanadu server can be operated independently or in a network). Unlike JWT, XanAuth requires that the iss be a hash of the public key, rather than an arbitrary (or user supplied) id. This will allow a single key or identity to verify across different oulipo networks.

# Get Temp Token

The flow starts with getting a temporary token. The client issues an GET HTTP request to the auth URL.

<pre>
http://oulipo.org/auth?scope=all
</pre>

The server responds with
<pre>
{
   "xanauth": "xanauth://oulipo.org/auth?token=iaknm1YkV4RKxVdX&scope=all",
   "token": "iaknm1YkV4RKxVdX"
}
</pre>

The xanauth field tells the user where they need to go to get a session token. But first, we need to build our next request.

# Build JWT Request
The client (in our case the browser) takes the xanauth URL above and constructs a JWT request. The request consists of 3 parts: header, claims and the signature.

## Header

The header consists of algorithm and message type.
<pre>
{
    "alg": "ES256", 
    "typ": "JWT"
}
</pre>

## Claims
The claims would look something like:
<pre>
{  
   "iss":"1MRE4fBYX1J6ggaYywv3KCnra4DeEVPYjx",
   "iat":1423368909,
   "jti":"51aYPQCkP0NMbNsZ",
   "exp":1423369089,
   "aud":"xanauth://oulipo.org/auth?token=iaknm1YkV4RKxVdX&scope=all",
   "scope":"all"
}
</pre>

| Param | Description |
| --- | --- |
| iss |  Issuer of the claim. In this case, it is the user address (or publicKey)|
| iat|  Issued at claim. The timestamp that the claim was issued.|
| jti | JWT ID - this is the nonce for the request|
| exp |  Expiration of the request. The receiving party should reject an expired request|
| aud |  Audience - the recipients that the request is intended for. In this case it is the oulipo server. If a party receives a request for a different audience, it should reject the request|
| scope |  The scope for the request. Can be used to restrict or grant access to certain resources.|

The fields above are global fields. An application can extend the claims format to handle application specific information in the future.

## Signature

The third part is the signature. Construct a message as
<pre>
base64URL(header) + "." + base64Url(claims)
</pre>
and then sign the message (using a private key from the [Keystore](https://github.com/skubit/oulipo-docs/wiki/Oulipo-Keystore)) based on the algorithm defined in the header. Base64Url encode the signature.

## Final Message

The final message looks something like this. 
<pre>
base64URL(header) + "." + base64Url(claims) + "." base64Url(signature)
</pre>

Each field is separated by a '.'
<pre>
eyJhbGciOiJFUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiIxTVJFNGZCWVgxSjZnZ2FZeXd2M0tDbnJhNERlRVZQWWp4IiwiaWF0IjoxNDIzMzY
4OTA5LCJqdGkiOiI1MWFZUFFDa1AwTk1iTnNaIiwiZXhwIjoxNDIzMzY5MDg5LCJhdWQiOiJ0aWRiaXQ6XC9cL2NhdGFsb2cuc2t1Yml0Lm5ldFw
vcmVzdFwvYXV0aFwvdGlkYml0Q2FsbGJhY2s_eD01MWFZUFFDa1AwTk1iTnNaIiwic2NvcGUiOiJsb2dpbiJ9.H7B/V1s8myMvYVM4RvTU2bZDyk
BkpqpWeJiHVjNV2cvrEM1xKWFaZEo70onToHD4RjZci3OFIdiN30rVm4b+0Ao=
</pre>

You can try decoding this request at: https://jwt.io/

# Get Session Token
Send the JWT message to the server using HTTP POST at

`http://oulipo.org/auth`

<pre>
eyJhbGciOiJFUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiIxTVJFNGZCWVgxSjZnZ2FZeXd2M0tDbnJhNERlRVZQWWp4IiwiaWF0IjoxNDIzMzY
4OTA5LCJqdGkiOiI1MWFZUFFDa1AwTk1iTnNaIiwiZXhwIjoxNDIzMzY5MDg5LCJhdWQiOiJ0aWRiaXQ6XC9cL2NhdGFsb2cuc2t1Yml0Lm5ldFw
vcmVzdFwvYXV0aFwvdGlkYml0Q2FsbGJhY2s_eD01MWFZUFFDa1AwTk1iTnNaIiwic2NvcGUiOiJsb2dpbiJ9.H7B/V1s8myMvYVM4RvTU2bZDyk
BkpqpWeJiHVjNV2cvrEM1xKWFaZEo70onToHD4RjZci3OFIdiN30rVm4b+0Ao=
</pre>

The response contains the session token (masterToken) and the userId (publicKey)

<pre>
{
   "publicKey":"1GYKBfypgoG9CBvtidDEkva9RwouRTwjpq",
   "masterToken":"db6TTsnIYVvzudlsucnIhqx1lv3TBOP5",
   "expiresIn":-1,
   "code":0
}
</pre>

# Using Session Token

Future requests for creating and accessing documents will add the following content-headers

<pre>
Content-Type: application/json
x-oulipo-token: db6TTsnIYVvzudlsucnIhqx1lv3TBOP5
x-oulipo-user: 1GYKBfypgoG9CBvtidDEkva9RwouRTwjpq
</pre>

For authentication of the user, the server will lookup the user session using the session token (x-oulipo-token). The session will contain the associated publicKey of the user. If the session publicKey matches the one provided in the request, the user is authenticated.

When a user is created, the user's publicKey is stored with the user information. So when authorizing access to a resource (such as a document), the user's publicKey (x-oulipo-user) in the header is matched against the one stored for the user. If they match, the user is granted access.

# References
## JWT
http://self-issued.info/docs/draft-ietf-oauth-json-web-token.html