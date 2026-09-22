> Personal fork for our own company projects. Not intended for an upstream pull request.

# Yandex.Metrica(AppMetrica) for Defold

_“This plugin is not endorsed or sponsored by Yandex LLC. This is an independent, unofficial plugin. “_

[Yandex.Metrica(AppMetrica)](https://appmetrica.yandex.ru/) is a free of charge app analytics tool for Android and iOS.

This native extension doesn't implement all Yandex.Metrica functions, but they are enough to track most of the stats of your game.

## How do I use this extension ?
### 1. Add AppMetrica As Dependency

You can use AppMetrica in your own project by adding this project as a [Defold library dependency](http://www.defold.com/manuals/libraries/).

Open your `game.project` file and in the dependencies field under project add:
>https://github.com/aglitchman/defold-app-metrica-fork/archive/refs/heads/main.zip
### 2. Get API KEY
Create an app and get API Key
[AppMetrica](https://appmetrica.yandex.com/docs/en/sdk/android/analytics/quick-start)

### 3. Call AppMetrica Method

In your `main.script` call `init` to start monitoring. It means, for the AppMetrica, that your game finished loading:

```lua

function init(self)
  appmetrica.set_callback(function()
     print("app metrica initialized")
  end)
  appmetrica.initialize(YOUR_KEY)
end

```

## Send events
```lua
function init(self)
   appmetrica.report_event('game_start', '') -- without parameters
   appmetrica.report_event('game_start',  json.encode({key1 = par1, key2 = par2})) -- or with parameters
end
```

## Fork changes

Android uses AppMetrica **8.5.1** (`io.appmetrica.analytics:analytics`) and the `io.appmetrica.analytics` Java API. The Lua API for initialization, events and advertising revenue is unchanged. The iOS implementation and SDK configuration are preserved. The `patch/8.3.2` branch remains available for existing consumers; new projects should use `main`.

AppMetrica is a direct dependency here, so standalone analytics projects use the updated SDK without relying on an advertising SDK to upgrade it transitively. This version also satisfies Yandex Mobile Ads 8.4.0's AppMetrica dependency range.

## Build

Run `python tools/build.py android --variant debug` or `--variant release`. Each run resolves the current stable Defold release from `https://d.defold.com/stable/info.json`. Pass local overrides with `--settings local.project`. Logs and the resolved engine version/SHA are saved in `.cache/`; bundles are saved in `bundles/`. No iOS build or device validation is claimed for this Android SDK update.
