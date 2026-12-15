---
description: >-
  Optionally require your app's devices to authenticate with a token your
  backend issues. Most apps don't need this.
---

# Device authentication

The SDK identifies a device to Cobrowse using your license key and a device ID that it generates. With device authentication, all of the device's requests also carry a token: a JWT that your backend signs. Your account will then refuse requests without a valid token, adding an extra layer of security around your license key.

{% hint style="info" %}
Device authentication is optional and off by default, and most apps don't need it. It suits accounts with strict security requirements, and needs a backend that signs a token for each device.
{% endhint %}

{% hint style="warning" %}
To turn on device authentication for your account, contact us at [hello@cobrowse.io](mailto:hello@cobrowse.io). Once it's on, devices that send no token are refused, so make sure the versions of your app in use set a token first.
{% endhint %}

### Generate the token

The token is a JWT signed with one of your account's private keys, in the same way as the [JWTs for agents](../../agent-side-integrations/json-web-tokens-jwts/README.md). Generate a key in your [integration settings](https://cobrowse.io/dashboard/settings/integrations) and sign tokens on your backend, never in your app. Only issue tokens to users your backend has already authenticated, such as users signed in to your app: a backend that issues a token to anyone who asks adds no security.

The token should contain the following claims:

<table data-header-hidden><thead><tr><th width="150">Claim</th><th>Description</th></tr></thead><tbody><tr><td>Claim</td><td>Description</td></tr><tr><td><strong>iat</strong><br>required</td><td>Issued at time - the time you created the token.</td></tr><tr><td><strong>exp</strong><br>required</td><td>Expiry time - after this time the token is refused. Keep it short-lived and renew it, as described below.</td></tr><tr><td><strong>aud</strong><br>required</td><td>Audience - must always be <code>https://cobrowse.io</code>.</td></tr><tr><td><strong>iss</strong><br>required</td><td>Issuer - your Cobrowse license key.</td></tr><tr><td><strong>sub</strong><br>required</td><td>Subject - <code>device:</code> followed by the device ID, or <code>device</code>. See below.</td></tr><tr><td><strong>policy</strong><br>optional</td><td>Policy - limits what the device may do. See the <a href="../../agent-side-integrations/json-web-tokens-jwts/jwt-policies.md">docs on policies</a>.</td></tr></tbody></table>

The subject is either `device:` followed by the device ID, for a token that only that device can use. We recommend this wherever your backend can get the device ID:

```json
{
  "iat": 1765800000,
  "exp": 1765803600,
  "aud": "https://cobrowse.io",
  "iss": "your_cobrowse_license_key",
  "sub": "device:<device id>"
}
```

Or `device`, for a token that any of your devices can use, so your backend doesn't need the device ID. This still limits who can register devices to those your backend issues tokens to, but a device holding the token can claim any device ID:

```json
{
  "iat": 1765800000,
  "exp": 1765803600,
  "aud": "https://cobrowse.io",
  "iss": "your_cobrowse_license_key",
  "sub": "device"
}
```

The device ID is available from the SDK before it starts, so your app can send it to your backend to get its first token.

### Set the token

Set the token before starting the SDK, so the device's first requests are authenticated. It can be changed at any time after, and is kept across `stop()` and `start()`. The SDK doesn't store it, so set it each time your app launches, or on the web, on each page load. Setting `null`, or a blank string, clears it.

{% tabs %}
{% tab title="Web" %}
```javascript
// backend.cobrowseToken() stands for your own call to your backend
CobrowseIO.authentication.token = await backend.cobrowseToken(CobrowseIO.deviceId())
CobrowseIO.start()
```
{% endtab %}

{% tab title="iOS / MacOS" %}
**Swift**

```swift
let cobrowse = CobrowseIO.instance()
// backend.cobrowseToken(for:) stands for your own call to your backend
cobrowse.authentication.token = try await backend.cobrowseToken(for: cobrowse.deviceId)
cobrowse.start()
```

**Objective-C**

```objectivec
CobrowseIO* cobrowse = CobrowseIO.instance;
cobrowse.authentication.token = token;
[cobrowse start];
```
{% endtab %}

{% tab title="Android" %}
```kotlin
val cobrowse = CobrowseIO.instance()
// backend.cobrowseToken() stands for your own call to your backend
cobrowse.authentication().token(backend.cobrowseToken(cobrowse.deviceId()))
cobrowse.start()
```
{% endtab %}
{% endtabs %}

### Renew the token

Renew the token before it expires, for example on a timer set from the expiry your backend gave it.

You can also ask the SDK to tell you when the server refuses a request for want of a valid token. There are two important signals for this purpose:

* **Token required** - called when the server refused a request sent without a token, or with one that has expired. The reason says which. You are asked once per token rather than on every refused request. Listen to this signal in order to set a new token.
* **Token rejected** - called when the server refused a request for a reason a new token made the same way won't fix: for example the token can't be verified, or doesn't allow the request. A token signed with a key since removed from your account is reported here, and needs one signed with a current key. Don't answer by setting a token made the same way, or by making a request that could be refused the same way: either risks a needless loop of refused requests. It may be called many times for one token.

{% tabs %}
{% tab title="Web" %}
Listen before calling `start()`, so the refusals during start up are caught too.

```javascript
CobrowseIO.on('authentication.token.required', async (reason) => {
    // reason is 'missing' or 'expired'
    CobrowseIO.authentication.token = await backend.cobrowseToken(CobrowseIO.deviceId())
})

CobrowseIO.on('authentication.token.rejected', (error) => {
    // error.id is only set when the API gave one
    console.warn(`Cobrowse refused this device: ${error.status} ${error.id ?? ''} ${error.message}`)
})
```
{% endtab %}

{% tab title="iOS / MacOS" %}
Both are optional methods of your [delegate](../listening-for-events.md#delegate-implementation).

**Swift**

```swift
func cobrowseAuthenticationTokenRequired(_ reason: CBIOAuthenticationTokenReason) {
    let cobrowse = CobrowseIO.instance()
    Task { cobrowse.authentication.token = try await backend.cobrowseToken(for: cobrowse.deviceId) }
}

func cobrowseAuthenticationTokenRejected(_ error: Error) {
    guard let error = error as? CBIOAPIError else { return }
    let status = error.userInfo[CBIOAPIErrorStatusCodeKey] as? Int
    let errorId = error.userInfo[CBIOAPIErrorIdKey] as? String
    print("Cobrowse refused this device: \(status ?? 0) \(errorId ?? "") \(error.localizedDescription)")
}
```

**Objective-C**

```objectivec
-(void) cobrowseAuthenticationTokenRequired: (CBIOAuthenticationTokenReason) reason {
    // fetch a new token from your backend, then set it
    CobrowseIO.instance.authentication.token = token;
}

-(void) cobrowseAuthenticationTokenRejected: (NSError*) error {
    NSNumber* status = error.userInfo[CBIOAPIErrorStatusCodeKey];
    NSString* errorId = error.userInfo[CBIOAPIErrorIdKey];
    NSLog(@"Cobrowse refused this device: %@ %@ %@", status, errorId, error.localizedDescription);
}
```
{% endtab %}

{% tab title="Android" %}
```kotlin
// Must implement CobrowseIO.AuthenticationDelegate
override fun authenticationTokenRequired(reason: AuthenticationTokenReason) {
    val cobrowse = CobrowseIO.instance()
    cobrowse.authentication().token(backend.cobrowseToken(cobrowse.deviceId()))
}

override fun authenticationTokenRejected(error: APIError) {
    // error.id() is null when the API gave no id
    Log.w("App", "Cobrowse refused this device: ${error.statusCode()} ${error.id()} ${error.message}")
}
```
{% endtab %}
{% endtabs %}
