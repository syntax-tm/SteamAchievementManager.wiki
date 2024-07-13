# ISteamNetworkingFakeUDPPort

| Return Type |           Interface           | Method                | Arguments                                                                                                                           |
| :---------: | :---------------------------: | :-------------------- | :---------------------------------------------------------------------------------------------------------------------------------- |
|   `void`    | `ISteamNetworkingFakeUDPPort` | `DestroyFakeUDPPort`  | `ISteamNetworkingFakeUDPPort* self`                                                                                                 |
|  `EResult`  | `ISteamNetworkingFakeUDPPort` | `SendMessageToFakeIP` | `ISteamNetworkingFakeUDPPort* self, const SteamNetworkingIPAddr & remoteAddress, const void * pData, uint32 cbData, int nSendFlags` |
|    `int`    | `ISteamNetworkingFakeUDPPort` | `ReceiveMessages`     | `ISteamNetworkingFakeUDPPort* self, SteamNetworkingMessage_t ** ppOutMessages, int nMaxMessages`                                    |
|   `void`    | `ISteamNetworkingFakeUDPPort` | `ScheduleCleanup`     | `ISteamNetworkingFakeUDPPort* self, const SteamNetworkingIPAddr & remoteAddress`                                                    |
