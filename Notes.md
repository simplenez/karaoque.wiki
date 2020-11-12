# VLC API password
VLC http API requires basic HTTP authentication using a password.  There is no way to disable this and they closed the ticket asking for CORS support. As a result, we have 2 options:
1. Host the Angular app inside the http folder.  Remove all old content except the 'requests' folder then extract the angular app in the http folder.
2. Create a Node or SpringBoot webserver that acts as the intermediary.  It will receive the request from Angular with CORS support, then relay that to VLC without having to deal with CORS. 

## Option 1
* Firefox and Chrome no longer support having the password in the URL.  (Edge Chromium does)
* When app is hosted in VLC http folder,
  * hitting the app without the password, the browser will prompt you to enter a password and will automatically keep sending the same password for all subsequent calls.
  * There is no way to avoid this since a password is needed to access the Angular app's index.html.
  * In dev mode, we can use the Angular CLI proxy.  Since the proxy will not prompt for the password.  The solution is to pass in the password as a query parameter so we can append to the header when making the call to VLC.

## Option 2
to be discussed later