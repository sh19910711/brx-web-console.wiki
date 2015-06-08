* Web Console
  * [ ] Work the console in the browser extensions
    - [x] Clean-up templates
      - [PR #131](https://github.com/rails/web-console/pull/131)
    - [-] Support to work "&lt;script src="path/to/console.js"&gt;&lt;/script&gt;"
  * [ ] Add unit-tests for template scripts
* Web Console and Browser Extension
  * [ ] How to switch context by clicking stack trace link on error page
* Browser Extension Common
  * [ ] How to do the integrated-tests for the browser extensions automatically
  * [ ] How to check the version of Web Console
  * ~~Test CSP~~ Test XHR and CORS
    - repo: https://github.com/sh19910711/test-csp
    - Chrome
      - Send XHR to the local web app
        - Need to add `permissions` or `optional_permissions` to the `manifest.json`
        - [x] GET
        - [x] POST
        - [ ] PUT
    - Firefox
      - Send XHR to the local web app
        - It works well without any settings
        - [x] GET
        - [x] POST
        - [ ] PUT
    - Safari
      - Send XHR to the local web app
        - [ ] GET
        - [ ] POST
        - [ ] PUT
  * [ ] Extract a custom HTTP header
    - repo: https://github.com/sh19910711/test-capture-http-header-from-brx
    - [x] Chrome
      - Set `webRequest` in permissions
      - Use `chrome.webRequest.onHeadersReceived.addListener` api with the `responseHeaders` option
    - [x] Firefox
      - See here: http://brx-web-console.blogspot.jp/2015/06/extract-http-response-headers-2.html
    - [ ] Safari
  * Test Developer Tools
    - [x] Chrome
      - Set a html path to the `devtools_page` in `manifest.json` (as entry point)
      - Use `chrome.devtools.panels.create` API
    - [x] Firefox
      - Use `require('dev/panel').Panel`
      - And also use `require('dev/toolbox').Tool`
    - [ ] Safari
* Chrome Extension
  * [ ] Optional permission
* Safari Extension
  * [ ] Install Windows Safari on Linux
