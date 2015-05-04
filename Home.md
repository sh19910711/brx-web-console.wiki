Welcome to the brx-web-console wiki!

# Basic Logic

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

# References

## Informations

* [rails/web-console](https://github.com/rails/web-console)
* [rails/web-console#121](https://github.com/rails/web-console/issues/121)

## Browser APIs

* Chrome
  + `chrome.webRequest.onHeadersReceived`
    - to get http response headers
    - to fire callback
    - Doc: https://developer.chrome.com/extensions/webRequest#event-onHeadersReceived
