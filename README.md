# Doggi

AI-generated game reproducing Google's T-Rex game but changing the character to be a dog.

Game is set up to be packaged and installed on webOS devices.

## Running

To run in a browser, simply load the `index.html` file.

## Installing on webOS

First, setup your environment by installing the webOS CLI (development tool).

```
npm i @webos-tools/cli
export PATH=$PATH:$(pwd)/node_modules/.bin
```

Use the CLI to package the app:

```
ares-package ./
```

Use the CLI to install the app on your webOS device, replacing `<my_device>` and `<version>` for the appropriate values:

```
ares-install --device <my_device> ./com.toqqi.doggi_<version>_all.ipk
``` 

Please refer to [webOS's documentation](https://webostv.developer.lge.com/develop/tools/cli-introduction) for more info on the CLI.