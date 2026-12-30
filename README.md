# Schedule 1 Auto Clicker

A small Windows app that presses a key for you at a steady interval, made for the casino in the game Schedule 1.

**[Download the latest version](https://github.com/TobyKillen/Schedule1-Casino-Auto-Clicker/releases/latest)**

## Use it

1. Run the app and choose the key to press. The default is **E**.
2. Set how often to press it, in seconds, and how long to hold it, in milliseconds. The defaults are 3 seconds and 60 ms.
3. Press **Apply settings**.
4. Switch to the game and press **F1** to start or stop. You can change this hotkey in the app.

The app sends ordinary key presses through Windows. It does not read or change the game. Check that automation is allowed before you use it, especially in multiplayer.

Windows may warn you because the app is not code-signed.

## Logs

Logs are kept in `%LOCALAPPDATA%\Schedule1AutoClicker\logs`. Attach the latest one when you report a bug.

## Run from source

You need Windows and Python 3 with Tkinter, which the standard installer includes. The app itself needs no extra packages:

```sh
git clone https://github.com/TobyKillen/Schedule1-Casino-Auto-Clicker.git
cd Schedule1-Casino-Auto-Clicker
python autoclicker.py
```

`requirements.txt` holds PyInstaller, which is only needed to build the `.exe`. The [build workflow](.github/workflows/build-windows.yml) has the full steps.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md), the [Code of Conduct](CODE_OF_CONDUCT.md) and the [security policy](SECURITY.md).

## Licence

[MIT](LICENSE). Not affiliated with the makers of Schedule 1.
