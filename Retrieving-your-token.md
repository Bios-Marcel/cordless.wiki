If your browser of choice has a different way of retrieving the token, feel free to edit this page.

# Chrome / Firefox / Discord App

Open your browsers developer tools. If you are using Chrome and Firefox this should work by hitting <key>F12</key>.
The Discord App requires you to hit <key>Ctrl</key>+<key>Shift</key>+<key>I</key> instead. This might differ depending on your OS though.

After you've opened the developer console, go to the `Network` tab and select `XHR` requests only.
Choose one of the XHR requests and check the `Request Header` in the `Headers` tab. There should be a field called `Authorization` which contains your token. If you can't find the token, try another request. Not every request necessarily must have a token.