# Security & robustness changes

All changes are backward compatible at the API level. New settings are optional and default to the previous behavior.
Files are under `netcode.transport.epic/Runtime/`. Line numbers refer to the patched `EpicTransport.cs`.

> Note: this was written without access to Unity / the EOS SDK, so it has not been compiled or run. Please build and test before merging.

## `EpicTransport.cs`

| # | Change | Where | Why |
|---|---|---|---|
| 1 | Cap on re-assembled fragmented message size (`MaxFragmentedMessageSize`, default 16 MB). Oversized messages are dropped and their remaining fragments skipped until `LastFragment`. Fragment state is cleared on peer close / disconnect / `Shutdown`. | fields ~L21-L50, L242; `GetNextPacket` L577-L650; `DiscardFragments*`/`ClearFragmentState` L652-L673 | A remote peer could send endless `Fragment` packets and exhaust host memory (the old code had a `FIXME Pseudo-Memory Leak`). |
| 2 | `Packet.TryFromBytes`: validates size and flags, never throws. `TryRecieveNextPacket` skips malformed packets (bounded by `MaxPacketsPerPoll`). | L96; `TryRecieveNextPacket` L675-L700 | A zero-length or malformed packet made `AsSpan(0, 1)` throw inside `PollEvent`, breaking NGO's update loop (remote DoS). |
| 3 | Optional `ConnectionRequestFilter` and `MaxConnections` (host). Default: accept everyone, as before. | `OnPeerConnectionRequest` L780; `OnPeerConnectionEstablished` L820; `OnPeerConnectionClosed` L834 | Every connection request was accepted unconditionally. These give games a transport-level hook; NGO Connection Approval is still recommended. |
| 4 | `StableHash` (FNV-1a) replaces `string.GetHashCode()` for the socket name. | L944; `StartClient` / `StartServer` | `string.GetHashCode()` is not guaranteed to be identical across runtimes/platforms, so host and client could compute different socket names. **Note:** socket names change, so host and client must run the same version. |
| 5 | Payloads larger than one EOS packet automatically use reliable fragmentation (with a warning); empty payloads handled. | `Send` ~L480-L500 | A payload > 1169 bytes in a non-fragmented mode overflowed `tempSendPacketBytes` and threw. |
| 6 | `GetClientId` compares the host ID by value, never returns `ServerClientId` for a non-host, and probes deterministically on hash collisions. | L847 | `HostUserId` can be a freshly created object, so `==` could fail on reference equality; collisions with id 0 / another peer were possible. |
| 7 | `GetUserId` returns `null` for unknown ids; `Send`, `DisconnectRemoteClient`, `DisconnectLocalClient` handle it. | L867, L705, L720 | Unknown/stale `clientId` threw `KeyNotFoundException`. |
| 8 | `Shutdown` clears queues, peer maps and fragment state; tolerates being called before `Initialize`. `Initialize` throws a clear error if no P2P interface. | L735, L284 | Stale state leaked between sessions; null-reference crashes. |
| 9 | Tooltip on `RelayControl` documents that `AllowRelays` may expose peer IPs and `ForceRelays` hides them. Default unchanged. | L184 | Privacy information for developers; changing the default would add latency. |

## `RecievedPacketInfo.cs`

`GetHashCode` now hashes `SocketName` / `RemoteUserId.ToString()` / `Channel`, consistent with `Equals`; `Equals` is null-safe.
**Why:** `Equals` compared string values but `GetHashCode` used object references, so dictionary lookups for the same peer could miss and fragments were never matched/freed.

## `Utf8StringExtensions.cs`

`new SHA256Managed()` replaced by `using var SHA256.Create()`.
**Why:** `SHA256Managed` is obsolete, and the instance was never disposed.
