## 1. Install

### Homebridge UI

Simply go to the 'Plugins' page, search `Shark` and install the `@homebridge-plugins/homebridge-sharkiq` plugin.

### Manually

This will only work if you are using a platform which installs plugins globally.

```bash
sudo npm i -g @homebridge-plugins/homebridge-sharkiq
```

## 2. Sign in with the OAuth Assistant

The plugin settings screen in the Homebridge UI includes an **OAuth Assistant** which signs you in to SharkNinja without needing to put your password in the config. It works like this:

1. If your SharkNinja account is registered in Europe, set the **EU region** option first and save.
2. Open the plugin settings and find the **OAuth Assistant** card.
3. Click **Generate Login URL** and copy the URL it produces.
4. Open that URL in a browser **on a computer** — not on a phone or tablet that has the SharkClean app installed. If the SharkClean app is present it will grab the final step of the login, show a "Linking Error" about Alexa, and use up the one-time code — the exchange will then fail with an HTTP 403 error.
5. Sign in with your SharkNinja account and click **Accept**.
6. The browser will then fail to open the final page — this is expected, because the final address is an app-only link starting with `com.sharkninja.shark://`. Copy that full address from the browser's address bar. (If your browser does not show it in the address bar, try Firefox — it displays the address it could not open.)
7. Paste the copied address (or just the `code` value from it) into the **Callback URL or OAuth Code** box and click **Exchange Code** straight away — the code only lasts a few minutes and can only be used once.
8. If the exchange fails, click **Generate Login URL** again and repeat from step 4 with the new URL. Each generated URL and its code belong together as a pair, so an old login tab will not work after generating a new URL.

Once the exchange succeeds, restart Homebridge and the plugin will stay signed in from then on.

See the [[Configuration]] page for JSON configuration templates and other optional settings if editing the configuration manually.

## 3. Restart

And voila, your Shark IQ robots *should* be added to your Homebridge instance.
