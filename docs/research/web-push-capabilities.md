# What web push can do on iPhone, Android and desktop

Research for [issue 4](https://github.com/ViriCruz/cohort-005-project/issues/4), part of the [in-app notifications map](https://github.com/ViriCruz/cohort-005-project/issues/3). Checked 24 December 2026. This records facts and constraints; it makes no product decisions.

Current browsers at that date: Chrome and Edge 159, Firefox 162, Safari 27.3, Samsung Internet 31 ([MDN compat data 8.1.14][bcd]). "Compat data" below means that file.

How claims are marked:

- **[source code]**: read from the browser's current development branch. It shows intent, but may differ from the released version and can change without notice.
- **[bug report]**: reported by developers on the browser's own tracker, not confirmed by the vendor in what I read.
- **[unverified]**: I found no primary source, or could not open it.

Nothing here was tested on a real phone or against a live push service.

## Facts that constrain later decisions

1. **iPhone push needs an install first.** It works only in a web app added to the Home Screen, on iOS 16.4 or later. In an ordinary iPhone browser tab we cannot even ask.
2. **On iPhone, tapping a notification does not reliably open the right page.** Open WebKit bugs still reproduce on iOS 27.2.1 when the app is already running. The bell has to work as the way to find the item.
3. **We effectively get one chance at permission.** Ask only from a button tap. After a refusal, the site cannot ask again; the person has to change it in settings.
4. **Permission and subscriptions fade for people who stop visiting,** which describes Dormant Students. Chrome can remove permission, Firefox stops delivery once a quota is used up, and Safari on Mac deletes the service worker after 7 days without interaction. An installed iPhone app is exempt from that Safari rule.
5. **Every push must show a notification.** Silent pushes, such as "just update the badge", are not available. Safari revokes the subscription for them.
6. **Delivery is best effort.** A success response means the push service accepted the message, not that anyone saw it. Keep the bell as the record.
7. **Replacing an earlier notification does not work on iPhone or Mac Safari.** Several replies on one thread will stack up there, although the server can collapse pushes that have not been delivered yet.
8. **App icon numbers are uneven.** iPhone, and installed apps on Mac and Windows, can show a number. Android cannot be given one. Firefox has no support.
9. **The server needs little:** one permanent key pair, HTTPS, a table with many subscriptions per user, outbound HTTPS, and cleanup on `404` and `410`. No Apple or Google account, and no per-message fee found. The `web-push` package runs on Node 22.
10. **Payloads are limited to about 3,993 bytes** of text. Send a title, a short body and a link.
11. **Testing on an iPhone needs a real HTTPS address.** Android can use `localhost` over USB.

## 1. Platform support and what iPhone users must do

| Platform | Push since | Needs installing? | Works when the browser is closed? |
| --- | --- | --- | --- |
| iPhone and iPad, any browser | iOS 16.4 | **Yes**, Home Screen | Yes, delivered by the system like other apps ([WebKit][wk-ios]) |
| Android Chrome | 42 | No | Yes, Android wakes the browser ([web.dev][faq]) |
| Android Firefox | 48 | No | Yes (same source) |
| Samsung Internet | 4 | No | Yes (same source) |
| Mac Safari | 16, on macOS 13+ | No | Yes ([WebKit][wk-mac]) |
| Desktop Chrome | 42 | No | Only while it is running, possibly in the background ([web.dev][faq]) |
| Desktop Edge | 17 | No | [unverified]; probably as Chrome |
| Desktop Firefox | 44 | No | Mainly only while open; some Windows users are an exception [unverified: Mozilla's [support article][sumo] would not load, so this is from a search extract] |

Version numbers are from the [compat data][bcd]. Chrome notifications do not work in incognito mode (same source).

### iPhone steps

1. Open Cadence and use Share, then **Add to Home Screen**. In Safari, leave **Open as Web App** on ([Apple][apple-a2hs]).
2. Open Cadence **from the new icon**.
3. Tap a button in Cadence that asks for permission, then allow it. The request must follow a direct tap ([WebKit][wk-ios]).

What to know:

- **Which browsers:** since iOS 16.4, other browsers can offer Add to Home Screen too, and the result opens as a web app whichever browser added it ([WebKit][wk-ios]). Whether a particular browser offers it is up to that browser.
- **No install button on iPhone.** WebKit's documented route is the Share menu ([WebKit][wk-ios]), so Cadence would have to explain the steps. I did not check whether newer install APIs work in Safari.
- **Manifest: sources conflict.**
  - WebKit says that from iOS 26 every site added to the Home Screen opens as a web app by default, with "zero requirements" ([WebKit][wk-26]).
  - The compat data says notifications need a manifest with a non-default `display` ([compat data][bcd]).
  - On iOS 16.4 to 18, `display` must be `standalone` or `fullscreen` ([WebKit][wk-ios]).
  - Shipping a manifest with `display: standalone` satisfies all three.
- **The same manifest covers Android and desktop installs.** Chromium also wants `name` or `short_name`, 192px and 512px icons, and `start_url` ([MDN][mdn-install]).
- **Sign-in:** the Home Screen app's data is separate from Safari's ([WebKit][itp]). Since iOS 17.2, cookies are copied when the site is added ([Safari 17.2 notes][saf172]). Cadence's session cookie sets no `maxAge` (`app/lib/session.ts`), so whether a Student stays signed in to the installed app needs testing [unverified].
- **Repeat installs:** someone can install the same app twice under different names ([WebKit][wk-ios]).

### Declarative web push

A newer format where the browser displays the notification from standard JSON, with no service worker code required.

- Safari supports it from iOS 18.4 and macOS Safari 18.5 ([18.4 notes][saf184], [18.5 notes][saf185]).
- In Firefox, `window.pushManager` is listed from 162 ([compat data][bcd]), and declarative push is on by default in current code **[source code]** ([Firefox][ff-static]).
- Chrome, Edge and Samsung Internet do not list its `navigate` option or `window.pushManager` ([compat data][bcd]).
- One message can serve both kinds of browser: the service worker reads the same JSON where declarative push is missing ([WebKit][wk-decl]).
- Its advantages in Safari are that notifications survive removal of the service worker and there is no silent-push penalty (same source).

## 2. Asking for permission

### What must trigger it

| Browser | Rule |
| --- | --- |
| iPhone and Mac Safari | Must follow a user gesture ([WebKit][wk-ios], [WebKit][wk-mac]) |
| Firefox 72+, Android 79+ | Must follow a user gesture, otherwise refused at once ([Mozilla][ff72]) |
| Chrome | No gesture rule listed ([compat data][bcd]), but Google advises asking in context, not on page load ([Chrome][ch-android]) |

Apple says to call the subscribe method immediately from the gesture's event handler ([Apple][apple-push]). Permission requests also need HTTPS or localhost ([MDN][mdn-notif]).

A Cadence-made "Turn on notifications?" step before the browser's prompt costs nothing if declined, because no browser prompt has been used. Mozilla describes this as pre-prompting and reports that unsolicited prompts are denied over 99% of the time ([Mozilla][ff72]).

### After a refusal or no answer

- **Refused, any browser:** the state becomes `denied` ([MDN][mdn-notif]). On Apple systems the prompt appears once, and later requests do not prompt ([Apple, for apps][apple-auth]; WebKit says Home Screen apps are managed in Notifications Settings [like other apps][wk-ios]). Chrome users can re-allow the site in its settings ([Google][ch-help]).
- **Dismissed or ignored in Chrome:** requests are blocked for 7 days after 3 dismissals or 4 ignores. With the quieter prompt it is 1 dismissal or 2 ignores. **[source code]** ([Chromium][cr-block])
- **Chrome on Android from version 155:** the prompt is non-blocking and times out, returning `default`. The person can still opt in later from Site Controls, so the page should watch for permission changes ([Chrome][ch-android]).
- **Quieter prompts:** Chrome may use them for people who often refuse and for sites with low acceptance ([Chromium][ch-quiet]). Prompting badly can therefore affect everyone on the site.
- **Detecting changes:** the Permissions API reports changes made in browser settings ([Mozilla][ff72], [Chrome][ch-android]).
- **Firefox dismissal** and its cool-down, if any: [unverified].

## 3. What a notification can do

Support is from the [compat data][bcd] unless another source is given.

| Feature | iPhone Home Screen app | Mac Safari | Chrome, Edge and Samsung on Android | Desktop Chrome and Edge | Firefox |
| --- | --- | --- | --- | --- | --- |
| Title and body | Yes | Yes | Yes | Yes | Yes |
| Default sound | On unless `silent: true` **[source code]** | Off unless `silent: false` **[source code]** | Platform decides | Platform decides | Platform decides |
| `silent` option | 16.6+ | 16.6+ | Yes | Yes | 132+ |
| Custom vibration | No | No | No, on Android 8+ | Listed; needs hardware | No |
| Replace earlier one (`tag`) | **No** | **No** | Yes | Yes | Yes |
| Alert again on replace (`renotify`) | No | No | Yes | Yes | No |
| Action buttons | No | No | Yes | Yes | 152+ |
| Own icon per notification | No, app icon used | No | Yes | Yes | Yes |
| Large image | No | No | Yes | Yes | No |
| Number on app icon | Yes | Installed app, macOS 14+ | **No** | Installed app, Windows and Mac | No |
| Open a page on tap | **Unreliable**, see below | Yes | Yes | Yes | Yes |

**Sound.** The Safari defaults come from [WebKit's code][wk-daemon]. The standard says a missing `silent` value leaves sound and vibration to the platform ([WHATWG][whatwg]). I found no browser that supports a custom sound file; `sound` is not in the current standard's options, so assume the default sound only.

**Grouping and replacing.**

- With `tag`, a new notification replaces the one with the same tag. In Chrome it does so without sound unless `renotify` is set ([web.dev][behaviour]).
- Safari accepts `tag` but shows separate notifications. The bug has been open since 2023, and the tracker still shows it as new ([WebKit 258922][b258922], [319860][b319860]).
- A possible workaround is to fetch the earlier notifications, close them, then show the new one. A commenter on the bug suggested it but had not tried it.
- Separately, the server can send a `Topic`, which replaces a push **still waiting** at the push service ([RFC 8030 §5.4][rfc8030]). It does nothing to one already shown.

**App icon number.**

- On iPhone the number appears only once notifications are allowed. It can be set by the open app or while handling a push, but updating it does not count as showing a notification ([WebKit][wk-badge]).
- Someone can switch off badges while keeping notifications, and the app is not told (same source).
- Android shows its own unread mark for installed apps and does not accept a number ([Chrome][ch-badge]).
- Because silent pushes are not allowed, reading items on a laptop cannot by itself clear the number on a phone. It corrects when the app is next opened or the next push arrives.

**Opening a page.** The standard way is a click handler in the service worker that opens a URL. On iPhone:

- With the app **closed**, tapping opens the requested page. This was confirmed on iOS 27.0.1. **[bug report]** ([263687][b263687])
- With the app **already running**, tapping may only bring it forward on whatever page it was on. Reported on iOS 27.0.1 and 27.2.1. **[bug report]** ([282935][b282935], [268797][b268797])
- Reports disagree. One developer on iOS 26.7.1 found it reliable and traced their failures to an outdated service worker. Declarative push also failed for some people after the app had been in the background for hours. **[bug report]** ([268797][b268797])
- The compat data lists the click event as unsupported on iPhone, while these reports show it firing in some states. Treat it as unreliable.
- Reported workaround: when the app returns to the front, show the newest unread item. **[bug report]** ([268797][b268797])

**Every push must show something.** Apple says Safari revokes permission if a push shows nothing ([Apple][apple-push]); WebKit's current code removes subscriptions after 3 such pushes **[source code]** ([WebKit][wk-const]). Chrome allows a few, then shows a generic notification **[source code]** ([Chromium][cr-notif]). Edge shows a generic one ([Microsoft][edge]). Chrome makes an exception when the site is visible in a tab; do not assume Safari does.

## 4. How subscriptions end

A subscription belongs to one browser profile on one device, not to a person. One Student may have several, and two people sharing a browser share one. Cadence has to link and unlink them at sign-in and sign-out; the browser does not.

| Cause | What happens | How the server finds out |
| --- | --- | --- |
| Turned off inside Cadence | The page calls `unsubscribe()` | The page tells us |
| Permission blocked in settings | The subscription is deactivated ([Push API][push-api]) | Next send fails, or the page notices on a visit |
| iPhone app removed | WebKit drops subscriptions for removed Home Screen apps **[source code]** ([WebKit][wk-daemon]) | Next send should fail; timing [unverified] |
| Chrome removes permission from unused sites | Applies to low engagement **and** many notifications. Installed web apps are exempt ([Google][ch-revoke]) | Next send fails |
| Firefox quota runs out | See below | Next send fails, or an event on the next visit |
| Mac Safari, 7 days without interaction | The service worker registration is deleted ([WebKit][itp]), which makes an ordinary subscription useless. Declarative push survives ([WebKit][wk-decl]) | Nothing certain |
| Device unused for a long time | Mozilla drops mobile records after 60 days without check-in ([Mozilla][ap-http]). Firebase documents 270 days for **Android apps**; whether it applies to Chrome web push is [unverified] ([Firebase][fcm-tokens]) | `404` or `410` |
| Browser refreshes the subscription | New address and keys ([Push API][push-api]) | A service worker event, where supported |

- **Firefox quota:** at most 16 pushes, fewer the longer since the last visit: about 8 after one day, 2 after five days and 1 after 14 days. A visit resets it. Pushes that arrive while one of the site's notifications is still showing do not count. **[source code]** ([Firefox][ff-record], [service][ff-service])
- **Chrome's help page is broader than its announcement.** It says permission may be removed from "sites that you haven't visited in a while" ([Google][ch-help]), without mentioning volume. No thresholds are published.
- **`pushsubscriptionchange`:** supported in Chrome 138+, Firefox and Mac Safari, but **not on iPhone** ([compat data][bcd]). It also cannot be relied on if the device is offline ([MDN][mdn-change]).
- **`expirationTime`:** the browser may give an expiry date, but it can be empty ([Push API][push-api]). Chrome currently passes none in the normal subscribe path **[source code]** ([Chromium][cr-push]).

So the server has two dependable signals:

1. **The send response.** Delete the subscription on `404` or `410`. The standard specifies `404` for an expired subscription ([RFC 8030 §7.3][rfc8030]); Apple uses `410` for an expired token ([Apple][apple-push]); Mozilla uses both ([Mozilla][ap-err]). One caution: Apple's `404` means an invalid path. Do not delete on `429` or `5xx`.
2. **A check on each visit.** The page reads the current subscription and sends it to the server, which updates its record. This also covers iPhone.

## 5. What the server needs

### Keys

- One VAPID key pair (P-256), generated once. The public key goes to browsers; the private key stays secret.
- **Changing the key breaks existing subscriptions,** because each is tied to the key it was created with ([RFC 8292 §4.2][rfc8292]). Keep it safe across deploys, and use separate keys for development and production.
- Requests carry a signed token lasting at most 24 hours, with a contact address, `mailto:` or `https:` ([RFC 8292 §2][rfc8292]). Libraries create it. Apple asks senders not to refresh it more than once an hour ([Apple][apple-push]).
- Apple rejects contact addresses that use localhost ([web-push README][wp-readme]).
- No Apple Developer membership ([Apple][apple-push]) and no Google or Firebase project ([web.dev][faq]) is needed.

### Sending

- One HTTPS request per subscription. Encryption is required for any content ([RFC 8291][rfc8291]), so push services cannot read it. They do see the address, timing and size.
- **Size:** services must accept 4,096 bytes, which leaves 3,993 bytes for the message ([RFC 8291 §4][rfc8291]). Apple's limit is 4 KB ([Apple][apple-push]). Mozilla documents 4,028 characters ([Mozilla][ap-err]), and says some mobile devices may get only 2,744 bytes ([Mozilla][ap-http]).
- **Subscriptions hold an address the server will call.** Accept only expected push service hosts, or anyone could make the server send requests elsewhere. If outbound traffic is restricted, allow `*.push.apple.com` ([Apple][apple-push]) and the equivalent Google, Mozilla and Microsoft hosts.

### Time-to-live, urgency and topic

| Header | Meaning | Notes |
| --- | --- | --- |
| `TTL`, required | Seconds to keep an undelivered push. `0` means now or never | Apple keeps up to 30 days ([Apple][apple-push]), Mozilla 30 days ([Mozilla][ap-err]), Google 28 days ([Firebase][fcm-ttl]). `web-push` defaults to four weeks ([README][wp-readme]) |
| `Urgency` | `very-low`, `low`, `normal` (default), `high` | Helps save battery. Apple says to use `high` to attempt immediate delivery ([Apple][apple-push]) |
| `Topic` | Replaces a waiting push with the same topic | At most 32 URL-safe characters ([RFC 8030 §5.4][rfc8030]) |

### Delivery guarantees

- `201` means accepted. A service may shorten the time-to-live or drop the message early ([RFC 8030 §5.2, §7.2][rfc8030]).
- Apple stores only a limited number for an offline device ([Apple][apple-push]).
- The standard has optional delivery receipts, but I found no major service offering them to senders [unverified]. A service worker can report "received" or "tapped" itself, though on iPhone the tap event is unreliable.
- **Rate limits:** back off on `429`, honouring `Retry-After`. Chrome also limits disruptive sites, but to no less than 1,000 pushes a minute ([Chrome][ch-rate]), far above what Cadence is likely to send.

### Hosting

- Production must use HTTPS, since push needs a secure context ([MDN][mdn-secure]).
- Serve the service worker file from the site root so that it covers the whole site.
- One Node process is enough to send. Sending should not hold up the web request that triggered it, and pushes waiting in memory are lost on restart, so anything that must go out needs recording in SQLite first.

### Sending from Node

| Option | State at December 2026 | Notes |
| --- | --- | --- |
| [`web-push`][wp-readme] | 4.0.0, November 2026 ([npm][wp-npm]) | The usual choice; Microsoft's docs name it ([Microsoft][edge]). Four direct dependencies. MPL-2.0 |
| [`@block65/webcrypto-web-push`][b65] | 2.0.0, Node 22+ | Uses built-in Web Crypto. Not evaluated further |
| [`@pushforge/builder`][forge] | 2.0.5, Node 20+ | No dependencies. Not evaluated further |
| Firebase Cloud Messaging | Hosted by Google | Adds an account and Google's client code; not needed for standard web push |

I installed `web-push` 4.0.0 on Node 22.22.1, generated keys and built encrypted requests without sending them:

- **It has no default export.** Use `import * as webpush from "web-push"` or named imports; `import webpush from "web-push"` fails.
- It is now an ES module, and so is Cadence.
- It does not enforce the size limit: a 3,994-byte message is built without complaint.
- `@types/web-push` is still 3.6.4 ([npm][wp-types]), so types may not match version 4.

## 6. Local development and testing

| Where | What it needs |
| --- | --- |
| Desktop browser | `http://localhost` counts as secure ([MDN][mdn-secure]). Real pushes still go through the browser's push service, so internet access is needed |
| Service worker only | Chrome DevTools can simulate a push, without a payload ([Chrome][ch-devtools]) |
| Android phone | Chrome USB port forwarding, so the phone opens `localhost` ([Chrome][ch-usb]) |
| iPhone | A trusted HTTPS address, plus the full Home Screen install |

- **A phone cannot use `http://192.168.x.x:5173`.** Plain HTTP on a network address is not secure, so push is unavailable ([MDN][mdn-secure]).
- **iPhone options:** an HTTPS tunnel, a deployed test site, or a self-signed certificate that has to be trusted by hand in Settings ([Apple][apple-cert]).
- **With a tunnel,** Vite blocks unknown hostnames until they are added to `server.allowedHosts` ([Vite][vite]). A tunnel also exposes the dev server publicly, and Cadence's DevUI lets anyone switch user.
- **Keep the tunnel address stable.** Permissions, subscriptions and installs belong to one address, so a new one means starting again.
- **Debugging on iPhone:** Safari 26 on a Mac can automatically inspect a Home Screen app's service worker ([WebKit][wk-26]). Without a Mac, log to the server.
- **Service worker updates can lag on iPhone.** One developer had to close the app fully to get the new version. **[bug report]** ([268797][b268797])
- **iOS Simulator** support for real pushes: [unverified].
- **Automated tests:** put sending behind a small module, as `app/lib/mailer.server.ts` does for email, and fake it.

Cases worth testing on a real iPhone: app closed, app open, app in the background for minutes and for hours; two notifications in a row; removing the app; and signing out.

## Still unverified

- How reliably a tap opens the right page on iOS 27.3, the current version. The latest reports are from 27.2.1.
- Whether push works on iOS 26+ with no manifest at all.
- Whether sign-in carries over to, and lasts in, the installed iPhone app.
- How soon Apple returns `410` after a Home Screen app is removed.
- Chrome's thresholds for removing permission, and when idle Chrome subscriptions expire.
- Push on desktop Firefox while it is closed, and what happens after its prompt is dismissed.
- Payload limits and storage times for Edge's push service.

[bcd]: https://unpkg.com/@mdn/browser-compat-data@8.1.14/data.json
[wk-ios]: https://webkit.org/blog/13878/web-push-for-web-apps-on-ios-and-ipados/
[wk-mac]: https://webkit.org/blog/12945/meet-web-push/
[wk-badge]: https://webkit.org/blog/14112/badging-for-home-screen-web-apps/
[wk-decl]: https://webkit.org/blog/16535/meet-declarative-web-push/
[wk-26]: https://webkit.org/blog/17333/webkit-features-in-safari-26-0/
[itp]: https://webkit.org/tracking-prevention/
[wk-daemon]: https://github.com/WebKit/WebKit/blob/main/Source/WebKit/webpushd/WebPushDaemon.mm
[wk-const]: https://github.com/WebKit/WebKit/blob/main/Source/WebKit/Shared/WebPushDaemonConstants.h
[b258922]: https://bugs.webkit.org/show_bug.cgi?id=258922
[b319860]: https://bugs.webkit.org/show_bug.cgi?id=319860
[b263687]: https://bugs.webkit.org/show_bug.cgi?id=263687
[b282935]: https://bugs.webkit.org/show_bug.cgi?id=282935
[b268797]: https://bugs.webkit.org/show_bug.cgi?id=268797
[saf172]: https://developer.apple.com/documentation/safari-release-notes/safari-17_2-release-notes
[saf184]: https://developer.apple.com/documentation/safari-release-notes/safari-18_4-release-notes
[saf185]: https://developer.apple.com/documentation/safari-release-notes/safari-18_5-release-notes
[apple-push]: https://developer.apple.com/documentation/usernotifications/sending-web-push-notifications-in-web-apps-and-browsers
[apple-auth]: https://developer.apple.com/documentation/usernotifications/asking-permission-to-use-notifications
[apple-a2hs]: https://support.apple.com/guide/iphone/open-as-web-app-iphea86e5236/ios
[apple-cert]: https://support.apple.com/en-us/102390
[push-api]: https://w3c.github.io/push-api/
[whatwg]: https://notifications.spec.whatwg.org/
[rfc8030]: https://www.rfc-editor.org/rfc/rfc8030
[rfc8291]: https://www.rfc-editor.org/rfc/rfc8291
[rfc8292]: https://www.rfc-editor.org/rfc/rfc8292
[mdn-install]: https://developer.mozilla.org/en-US/docs/Web/Progressive_web_apps/Guides/Making_PWAs_installable
[mdn-notif]: https://developer.mozilla.org/en-US/docs/Web/API/Notifications_API/Using_the_Notifications_API
[mdn-change]: https://developer.mozilla.org/en-US/docs/Web/API/ServiceWorkerGlobalScope/pushsubscriptionchange_event
[mdn-secure]: https://developer.mozilla.org/en-US/docs/Web/Security/Defenses/Secure_Contexts
[ch-android]: https://developer.chrome.com/blog/notification-prompts-android
[ch-rate]: https://developer.chrome.com/blog/web-push-rate-limits
[ch-quiet]: https://blog.chromium.org/2020/01/introducing-quieter-permission-ui-for.html
[ch-revoke]: https://blog.google/chromium/automatic-notification-permission/
[ch-help]: https://support.google.com/chrome/answer/3220216?hl=en&co=GENIE.Platform%3DAndroid
[ch-badge]: https://developer.chrome.com/docs/capabilities/web-apis/badging-api
[ch-devtools]: https://developer.chrome.com/docs/devtools/progressive-web-apps
[ch-usb]: https://developer.chrome.com/docs/devtools/remote-debugging/local-server
[cr-block]: https://github.com/chromium/chromium/blob/main/components/permissions/permission_decision_auto_blocker.cc
[cr-notif]: https://github.com/chromium/chromium/blob/main/chrome/browser/push_messaging/push_messaging_notification_manager.cc
[cr-push]: https://github.com/chromium/chromium/blob/main/chrome/browser/push_messaging/push_messaging_service_impl.cc
[faq]: https://web.dev/articles/push-notifications-faq
[behaviour]: https://web.dev/articles/push-notifications-notification-behaviour
[edge]: https://learn.microsoft.com/en-us/microsoft-edge/progressive-web-apps/how-to/push
[ff72]: https://hacks.mozilla.org/2019/11/upcoming-notification-permission-changes-in-firefox-72/
[ff-static]: https://github.com/mozilla-firefox/firefox/blob/main/modules/libpref/init/StaticPrefList.yaml
[ff-record]: https://github.com/mozilla-firefox/firefox/blob/main/dom/push/PushRecord.sys.mjs
[ff-service]: https://github.com/mozilla-firefox/firefox/blob/main/dom/push/PushService.sys.mjs
[sumo]: https://support.mozilla.org/en-US/kb/push-notifications-firefox
[ap-err]: https://mozilla-services.github.io/autopush-rs/errors.html
[ap-http]: https://mozilla-services.github.io/autopush-rs/http.html
[fcm-tokens]: https://firebase.google.com/docs/cloud-messaging/manage-tokens
[fcm-ttl]: https://firebase.google.com/docs/cloud-messaging/customize-messages/setting-message-lifespan
[wp-readme]: https://github.com/web-push-libs/web-push
[wp-npm]: https://www.npmjs.com/package/web-push
[wp-types]: https://www.npmjs.com/package/@types/web-push
[b65]: https://www.npmjs.com/package/@block65/webcrypto-web-push
[forge]: https://www.npmjs.com/package/@pushforge/builder
[vite]: https://github.com/vitejs/vite/blob/main/docs/config/server-options.md
