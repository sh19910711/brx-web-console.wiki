Welcome to the brx-web-console wiki!

# ✓ Basic Logic

by pseudo code:

```coffeescript
# first-step
browser.on_load -> # callback
  if response.headers.contain? "X-WEB-CONSOLE"
    extension.enable_console
    extension.enable_context_viewer # optional?
async_call -> browser.access.to resource # of web app (like `GET /resource`)
```

```coffeescript
# console
extension.get session_id # from the header
console.on_command ->
  extension.access.to the_session # PUT /repl_sessions/{session_id}
async_call -> user.type_command
```

```coffeescript
# context-viewer
extension.get session_id # from the header
extension.access.to context # of session - GET /repl_sessions/{session_id}/context
```

# ✓ References

## Project Information

* Blog: http://brx-web-console.blogspot.jp/
* web-console
  - [rails/web-console](https://github.com/rails/web-console)
  - Related issues
    - [rails/web-console#121](https://github.com/rails/web-console/issues/121)
* GSoC 2015
  - [proposal](https://github.com/sh19910711/google-summer-of-code-2015/blob/master/rails-web-console.md)
  - [google-melange.com](https://www.google-melange.com/gsoc/project/details/google/gsoc2015/sh19910711/5673385510043648)
  - [basecamp (private link)](https://basecamp.com/1755757/projects/9160975)
  - [campfire (private link)](https://rails.campfirenow.com/room/211004)

## Security Information

* CSP Reference: http://content-security-policy.com/

## Browser APIs

* Chrome
  + What are extensions?
    - https://developer.chrome.com/extensions
  + `chrome.webRequest.onHeadersReceived`
    - to get http response headers
    - to fire callback
    - Doc: https://developer.chrome.com/extensions/webRequest#event-onHeadersReceived
  + `chrome.permissions`
    - https://developer.chrome.com/extensions/permissions
    - `chrome.permissions.request()`
  + `chrome.devtools`
    - https://developer.chrome.com/extensions/devtools
* Firefox
  + Addon SDK Docs
    - https://developer.mozilla.org/en-US/Add-ons/SDK
  + HTTP requests - Observer Notifications
    - https://developer.mozilla.org/en-US/docs/Observer_Notifications#HTTP_requests
  + API: `dev/panel`
    - https://developer.mozilla.org/en-US/Add-ons/SDK/Low-Level_APIs/dev_panel
  + "Firefox SDK monitoring http response - Stack Overflow"
    - http://stackoverflow.com/questions/29405476/firefox-sdk-monitoring-http-response

* Safari
  + About Safari Extensions
    - https://developer.apple.com/library/safari/documentation/Tools/Conceptual/SafariExtensionGuide/Introduction/Introduction.html

# ✓ Goal of Project

![with_context](https://camo.githubusercontent.com/c0b31caef13515d82f01dcc1cf864ae0e98a0b04/687474703a2f2f6661726d382e737461746963666c69636b722e636f6d2f373633382f31363739373032333932305f346466643339333234325f622e6a7067)

![gif](https://farm8.staticflickr.com/7587/16428577544_5c0bb09a04_o.gif)