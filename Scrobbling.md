## General
Last.fm has introduced a new scrobbling API in line with the 2.0 web services API. The old API as well as the old scrobbling server are still going to stick around for a while though, so there is no immediate need to upgrade, albeit recommended.

Here are some links with more information about the new API:

* [Scrobbling 2.0 Documentation](http://www.last.fm/api/scrobbling)
* [Scrobbling 2.0: Changes since submissions 1.2.1](http://www.last.fm/forum/21716/_/656504)
* [Scrobbling 2.0: Migrating from Submissions 1.2.1 password auth to WS auth](http://www.last.fm/forum/21716/_/656492)

## API usage
The new scrobbling functionality is located in the `Track.scrobble()` and `Track.updateNowPlaying()` methods. Additionally, use the new `ScrobbleData` and `ScrobbleResult` classes to pass as parameters and to retrieve the results.

To perform a scrobble you'll have to be authenticated just like with any other write service requests. Use the Authenticator class to obtain a Session object.

Note that you can not use the `isSuccessful()` method in ScrobbleResult? to check whether your track has really been scrobbled, instead you will have to use the isIgnored() method to check if your track was ignored or scrobbled successfully. Use the `isSuccessful()` method only to check for serious errors either in your request (a parameter is missing or null), or for server failures (service is unavailable).

## Code Example
#### Authenticate with the API:

```
Session session = Authenticator.getMobileSession(user, password, key, secret);
```

#### Update "now playing" status:
```
ScrobbleResult result = Track.updateNowPlaying("Pixies", "Allison", session);
System.out.println("ok: " + (result.isSuccessful() && !result.isIgnored()));
```

Please note that for the now playing status to show up for a proper time on the Last.fm website you have to use the `updateNowPlaying(ScrobbleData, Session)` method and populate the duration attribute of the ScrobbleData object with the correct song length

#### Scrobble track:

```
int now = (int) (System.currentTimeMillis() / 1000);
ScrobbleResult result = Track.scrobble("Pixies", "Allison", now, session);
System.out.println("ok: " + (result.isSuccessful() && !result.isIgnored()));
```