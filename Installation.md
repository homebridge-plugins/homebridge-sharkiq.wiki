## 1. Install

### Homebridge UI

Simply go to the 'Plugins' page, search `Shark` and install the `@homebridge-plugins/homebridge-sharkiq` plugin.

### Manually

This will only work if you are using a platform which installs plugins globally.

```bash
sudo npm i -g @homebridge-plugins/homebridge-sharkiq
```

## 2. Configure

If you use the Homebridge UI then a configuration screen will appear after installing the plugin where you can sign in to SharkNinja using the "Generate Login URL" button and paste the resulting code back (set the EU region option first if your account is registered in Europe).

See the [[Configuration]] page for JSON configuration templates and other optional settings if editing the configuration manually.

## 3. Restart

And voila, your Shark IQ robots *should* be added to your Homebridge instance.
