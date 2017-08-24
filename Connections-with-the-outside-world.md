HTTP
====

Luna features built-in support for making HTTP calls. The API is simple and composable, and below you can find some basic usage. All of the HTTP functionality is inside the `Std.Http` package, so make sure to put an `import Std.Http` at the top of your Luna file.

### Basic calls

The basic HTTP methods are exposed as methods of the `Http` class: `get`, `put`, `post` and `delete`. To issue a `GET` request, you would write the following:

    resp = Http.get "http://someuri.com/" . perform

An analogous `POST` call (with the body) would look like this:

    resp = Http.post "http://someuri.com/update" "somecontent" . perform

This gives you an `HttpResponse` object, that you can inspect in a few ways:
* get the raw body: `resp.body`
* get the text of the response body: `resp.text`
* get the response body parsed as json: `resp.json`
* get the response as a stream: `resp.stream`
* check the status code: `resp.responseCode`

### Request body
The body can be anything that exposes a `toBinary` method, which in the standard library is: `Text`, `HttpSimpleBody`, `JSON` and `Binary`, but any user-created class with a `toBinary` method will work just fine.

`HttpSimpleBody` is a convenience utility for supplying parameters inside the request body: you can give it a list of pairs and it will take care of properly constructing a valid Http body:

    body = HttpSimpleBody [("grant_type", "client_credentials"), ("some_other", "param")]
    Http.post "http://someuri.com/update" body . perform

### Request parameters
You can set several parameters of the request using handy methods:
* `addHeader key val`: sets a request header. The case of the key does not matter, but it needs to be a valid HTTP header name.
* `setParam name val`: sets a query parameter of given `name`. The value may be `Just something` or `Nothing` (in which it will be empty).
* `setBasicAuth uname pass`: authenticates the request using HttpBasicAuth (internally: sets appropriate headers).
* `setOAuth1 oauthData`: when given a `OAuth1Data` object (from `Std.OAuth`, described below), authenticates the request using OAuth1, allowing for making calls to, for example, the Twitter API on behalf of a specific user.
* `setOAuth2 token`: when given a valid OAuth2 token, authenticates the request using OAuth2.

All in all, a fairly complex request may look like the following:

    resp = Http.get https://someurl.com/secure"
         . addHeader "Content-Type" "text/plain"
         . setBasicAuth "luna" "******"
         . setParam "q" (Just "functional prog")
         . perform
    print resp.json

OAuth
=====

In order to cover a wide range of use cases out-of-the-box, Luna features built-in support for OAuth authentication. The OAuth1 flow is fairly straightforward: once you obtain a consumer api key, consumer secret, oauth token and oauth token secret, you can do the following:

    oauthData = OAuthData "<cons. api key>" "<cons. secret>" "<oauth token>" "<oauth token secret>"
    resp = Http.post "https://api.twitter.com/1.1/statuses/update.json"
         . setParam "status" (Just "Luna is awesome")
         . setOAuth1 oauthData
         . perform

OAuth2 flow is a little bit more involved, but the wrappers try to make it as painless as possible: you need to fetch the access token (using `OAuth2.fetchAccessToken`) and only then it can be used to authenticate the requests. To encapsulate all the necessary data, an `OAuth2Data` needs to be used. However, when you are integrating with a specific service, like Twitter, it is advisable to create a simple wrappers for the invariants (the urls). An example is worth a thousand words:

    import Std.HTTP
    import Std.OAuth2
    
    class TwitterData:
        clientKey    :: Text
        clientSecret :: Text

        def accessTokenEndpoint: "https://api.twitter.com/oauth2/access_token"
        def invalidateTokenEndpoint: "https://api.twitter.com/oauth2/invalidate_token"
        def callback: Nothing
    
    def main:
        twitterData = TwitterData "<consumer api key>" "<consumer secret>"
        token = OAuth2.fetchAccessToken twitterData
        resp = Http.get "https://api.twitter.com/search/tweets.json"
             . setParam "q" (Just "sth")
             . setOAuth2 token
        print resp.json
