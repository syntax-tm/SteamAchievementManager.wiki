# ISteamClient

|         Return Type          |   Interface    | Method                        | Arguments                                                                                   |
| :--------------------------: | :------------: | :---------------------------- | :------------------------------------------------------------------------------------------ |
|         `HSteamPipe`         | `ISteamClient` | `CreateSteamPipe`             | `ISteamClient* self`                                                                        |
|            `bool`            | `ISteamClient` | `BReleaseSteamPipe`           | `ISteamClient* self, HSteamPipe hSteamPipe`                                                 |
|         `HSteamUser`         | `ISteamClient` | `ConnectToGlobalUser`         | `ISteamClient* self, HSteamPipe hSteamPipe`                                                 |
|         `HSteamUser`         | `ISteamClient` | `CreateLocalUser`             | `ISteamClient* self, HSteamPipe * phSteamPipe, EAccountType eAccountType`                   |
|            `void`            | `ISteamClient` | `ReleaseUser`                 | `ISteamClient* self, HSteamPipe hSteamPipe, HSteamUser hUser`                               |
|        `ISteamUser *`        | `ISteamClient` | `GetISteamUser`               | `ISteamClient* self, HSteamUser hSteamUser, HSteamPipe hSteamPipe, const char * pchVersion` |
|     `ISteamGameServer *`     | `ISteamClient` | `GetISteamGameServer`         | `ISteamClient* self, HSteamUser hSteamUser, HSteamPipe hSteamPipe, const char * pchVersion` |
|            `void`            | `ISteamClient` | `SetLocalIPBinding`           | `ISteamClient* self, const SteamIPAddress_t & unIP, uint16 usPort`                          |
|      `ISteamFriends *`       | `ISteamClient` | `GetISteamFriends`            | `ISteamClient* self, HSteamUser hSteamUser, HSteamPipe hSteamPipe, const char * pchVersion` |
|       `ISteamUtils *`        | `ISteamClient` | `GetISteamUtils`              | `ISteamClient* self, HSteamPipe hSteamPipe, const char * pchVersion`                        |
|    `ISteamMatchmaking *`     | `ISteamClient` | `GetISteamMatchmaking`        | `ISteamClient* self, HSteamUser hSteamUser, HSteamPipe hSteamPipe, const char * pchVersion` |
| `ISteamMatchmakingServers *` | `ISteamClient` | `GetISteamMatchmakingServers` | `ISteamClient* self, HSteamUser hSteamUser, HSteamPipe hSteamPipe, const char * pchVersion` |
|           `void *`           | `ISteamClient` | `GetISteamGenericInterface`   | `ISteamClient* self, HSteamUser hSteamUser, HSteamPipe hSteamPipe, const char * pchVersion` |
|     `ISteamUserStats *`      | `ISteamClient` | `GetISteamUserStats`          | `ISteamClient* self, HSteamUser hSteamUser, HSteamPipe hSteamPipe, const char * pchVersion` |
|  `ISteamGameServerStats *`   | `ISteamClient` | `GetISteamGameServerStats`    | `ISteamClient* self, HSteamUser hSteamuser, HSteamPipe hSteamPipe, const char * pchVersion` |
|        `ISteamApps *`        | `ISteamClient` | `GetISteamApps`               | `ISteamClient* self, HSteamUser hSteamUser, HSteamPipe hSteamPipe, const char * pchVersion` |
|     `ISteamNetworking *`     | `ISteamClient` | `GetISteamNetworking`         | `ISteamClient* self, HSteamUser hSteamUser, HSteamPipe hSteamPipe, const char * pchVersion` |
|   `ISteamRemoteStorage *`    | `ISteamClient` | `GetISteamRemoteStorage`      | `ISteamClient* self, HSteamUser hSteamuser, HSteamPipe hSteamPipe, const char * pchVersion` |
|    `ISteamScreenshots *`     | `ISteamClient` | `GetISteamScreenshots`        | `ISteamClient* self, HSteamUser hSteamuser, HSteamPipe hSteamPipe, const char * pchVersion` |
|     `ISteamGameSearch *`     | `ISteamClient` | `GetISteamGameSearch`         | `ISteamClient* self, HSteamUser hSteamuser, HSteamPipe hSteamPipe, const char * pchVersion` |
|           `uint32`           | `ISteamClient` | `GetIPCCallCount`             | `ISteamClient* self`                                                                        |
|            `void`            | `ISteamClient` | `SetWarningMessageHook`       | `ISteamClient* self, SteamAPIWarningMessageHook_t pFunction`                                |
|            `bool`            | `ISteamClient` | `BShutdownIfAllPipesClosed`   | `ISteamClient* self`                                                                        |
|        `ISteamHTTP *`        | `ISteamClient` | `GetISteamHTTP`               | `ISteamClient* self, HSteamUser hSteamuser, HSteamPipe hSteamPipe, const char * pchVersion` |
|     `ISteamController *`     | `ISteamClient` | `GetISteamController`         | `ISteamClient* self, HSteamUser hSteamUser, HSteamPipe hSteamPipe, const char * pchVersion` |
|        `ISteamUGC *`         | `ISteamClient` | `GetISteamUGC`                | `ISteamClient* self, HSteamUser hSteamUser, HSteamPipe hSteamPipe, const char * pchVersion` |
|       `ISteamMusic *`        | `ISteamClient` | `GetISteamMusic`              | `ISteamClient* self, HSteamUser hSteamuser, HSteamPipe hSteamPipe, const char * pchVersion` |
|    `ISteamMusicRemote *`     | `ISteamClient` | `GetISteamMusicRemote`        | `ISteamClient* self, HSteamUser hSteamuser, HSteamPipe hSteamPipe, const char * pchVersion` |
|    `ISteamHTMLSurface *`     | `ISteamClient` | `GetISteamHTMLSurface`        | `ISteamClient* self, HSteamUser hSteamuser, HSteamPipe hSteamPipe, const char * pchVersion` |
|     `ISteamInventory *`      | `ISteamClient` | `GetISteamInventory`          | `ISteamClient* self, HSteamUser hSteamuser, HSteamPipe hSteamPipe, const char * pchVersion` |
|       `ISteamVideo *`        | `ISteamClient` | `GetISteamVideo`              | `ISteamClient* self, HSteamUser hSteamuser, HSteamPipe hSteamPipe, const char * pchVersion` |
|  `ISteamParentalSettings *`  | `ISteamClient` | `GetISteamParentalSettings`   | `ISteamClient* self, HSteamUser hSteamuser, HSteamPipe hSteamPipe, const char * pchVersion` |
|       `ISteamInput *`        | `ISteamClient` | `GetISteamInput`              | `ISteamClient* self, HSteamUser hSteamUser, HSteamPipe hSteamPipe, const char * pchVersion` |
|      `ISteamParties *`       | `ISteamClient` | `GetISteamParties`            | `ISteamClient* self, HSteamUser hSteamUser, HSteamPipe hSteamPipe, const char * pchVersion` |
|     `ISteamRemotePlay *`     | `ISteamClient` | `GetISteamRemotePlay`         | `ISteamClient* self, HSteamUser hSteamUser, HSteamPipe hSteamPipe, const char * pchVersion` |
