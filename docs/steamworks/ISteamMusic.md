# ISteamMusic

A versioned accessor is exported by the library.

```c
S_API ISteamMusic *SteamAPI_SteamMusic_v001();
```

Inline, unversioned accessor to get the current version. Essentially the same as `SteamMusic()`, but using this ensures that you are using a matching library.

```c
inline ISteamMusic *SteamAPI_SteamMusic() { return SteamAPI_SteamMusic_v001(); }
```

|      Return Type       |   Interface   | Method              | Arguments                           |
| :--------------------: | :-----------: | :------------------ | :---------------------------------- |
|         `bool`         | `ISteamMusic` | `BIsEnabled`        | `ISteamMusic* self`                 |
|         `bool`         | `ISteamMusic` | `BIsPlaying`        | `ISteamMusic* self`                 |
| `AudioPlayback_Status` | `ISteamMusic` | `GetPlaybackStatus` | `ISteamMusic* self`                 |
|         `void`         | `ISteamMusic` | `Play`              | `ISteamMusic* self`                 |
|         `void`         | `ISteamMusic` | `Pause`             | `ISteamMusic* self`                 |
|         `void`         | `ISteamMusic` | `PlayPrevious`      | `ISteamMusic* self`                 |
|         `void`         | `ISteamMusic` | `PlayNext`          | `ISteamMusic* self`                 |
|         `void`         | `ISteamMusic` | `SetVolume`         | `ISteamMusic* self, float flVolume` |
|        `float`         | `ISteamMusic` | `GetVolume`         | `ISteamMusic* self`                 |
