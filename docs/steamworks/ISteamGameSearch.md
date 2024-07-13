# ISteamGameSearch

A versioned accessor is exported by the library.

```c
S_API ISteamGameSearch *SteamAPI_SteamGameSearch_v001();
```

Inline, unversioned accessor to get the current version. Essentially the same as `SteamGameSearch()`, but using this ensures that you are using a matching library.

```c
inline ISteamGameSearch *SteamAPI_SteamGameSearch() { return SteamAPI_SteamGameSearch_v001(); }
```

|       Return Type        |     Interface      | Method                        | Arguments                                                                                                     |
| :----------------------: | :----------------: | :---------------------------- | :------------------------------------------------------------------------------------------------------------ |
| `EGameSearchErrorCode_t` | `ISteamGameSearch` | `AddGameSearchParams`         | `ISteamGameSearch* self, const char * pchKeyToFind, const char * pchValuesToFind`                             |
| `EGameSearchErrorCode_t` | `ISteamGameSearch` | `SearchForGameWithLobby`      | `ISteamGameSearch* self, uint64_steamid steamIDLobby, int nPlayerMin, int nPlayerMax`                         |
| `EGameSearchErrorCode_t` | `ISteamGameSearch` | `SearchForGameSolo`           | `ISteamGameSearch* self, int nPlayerMin, int nPlayerMax`                                                      |
| `EGameSearchErrorCode_t` | `ISteamGameSearch` | `AcceptGame`                  | `ISteamGameSearch* self`                                                                                      |
| `EGameSearchErrorCode_t` | `ISteamGameSearch` | `DeclineGame`                 | `ISteamGameSearch* self`                                                                                      |
| `EGameSearchErrorCode_t` | `ISteamGameSearch` | `RetrieveConnectionDetails`   | `ISteamGameSearch* self, uint64_steamid steamIDHost, char * pchConnectionDetails, int cubConnectionDetails`   |
| `EGameSearchErrorCode_t` | `ISteamGameSearch` | `EndGameSearch`               | `ISteamGameSearch* self`                                                                                      |
| `EGameSearchErrorCode_t` | `ISteamGameSearch` | `SetGameHostParams`           | `ISteamGameSearch* self, const char * pchKey, const char * pchValue`                                          |
| `EGameSearchErrorCode_t` | `ISteamGameSearch` | `SetConnectionDetails`        | `ISteamGameSearch* self, const char * pchConnectionDetails, int cubConnectionDetails`                         |
| `EGameSearchErrorCode_t` | `ISteamGameSearch` | `RequestPlayersForGame`       | `ISteamGameSearch* self, int nPlayerMin, int nPlayerMax, int nMaxTeamSize`                                    |
| `EGameSearchErrorCode_t` | `ISteamGameSearch` | `HostConfirmGameStart`        | `ISteamGameSearch* self, uint64 ullUniqueGameID`                                                              |
| `EGameSearchErrorCode_t` | `ISteamGameSearch` | `CancelRequestPlayersForGame` | `ISteamGameSearch* self`                                                                                      |
| `EGameSearchErrorCode_t` | `ISteamGameSearch` | `SubmitPlayerResult`          | `ISteamGameSearch* self, uint64 ullUniqueGameID, uint64_steamid steamIDPlayer, EPlayerResult_t EPlayerResult` |
| `EGameSearchErrorCode_t` | `ISteamGameSearch` | `EndGame`                     | `ISteamGameSearch* self, uint64 ullUniqueGameID`                                                              |
