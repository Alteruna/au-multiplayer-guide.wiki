# Multiplayer Class




## Definition
**Namespace:** <a href="N_Alteruna">Alteruna</a>  
**Assembly:** Alteruna.Trinity (in Alteruna.Trinity.dll) Version: 0.8.1

**C#**
``` C#
public class Multiplayer : MonoBehaviour, 
	IServiceListener, IServiceStateListener
```

<table><tr><td><strong>Inheritance</strong></td><td><a href="https://learn.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>  →  Object  →  Component  →  Behaviour  →  MonoBehaviour  →  Multiplayer</td></tr>
<tr><td><strong>Implements</strong></td><td><a href="T_Alteruna_IServiceListener">IServiceListener</a>, <a href="T_Alteruna_IServiceStateListener">IServiceStateListener</a></td></tr>
</table>



## Constructors
<table>
<tr>
<td><a href="M_Alteruna_Multiplayer__ctor">Multiplayer</a></td>
<td> </td></tr>
</table>

## Properties
<table>
<tr>
<td><a href="P_Alteruna_Multiplayer_AvailableRooms">AvailableRooms</a></td>
<td> </td></tr>
<tr>
<td><a href="P_Alteruna_Multiplayer_CurrentRoom">CurrentRoom</a></td>
<td> </td></tr>
<tr>
<td><a href="P_Alteruna_Multiplayer_InRoom">InRoom</a></td>
<td> </td></tr>
<tr>
<td><a href="P_Alteruna_Multiplayer_IsConnected">IsConnected</a></td>
<td> </td></tr>
<tr>
<td><a href="P_Alteruna_Multiplayer_Me">Me</a></td>
<td> </td></tr>
<tr>
<td><a href="P_Alteruna_Multiplayer_NetworkStatistics">NetworkStatistics</a></td>
<td> </td></tr>
</table>

## Methods
<table>
<tr>
<td><a href="M_Alteruna_Multiplayer_DeregisterCodec">DeregisterCodec</a></td>
<td> </td></tr>
<tr>
<td><a href="M_Alteruna_Multiplayer_GetAllSynchronizables">GetAllSynchronizables</a></td>
<td> </td></tr>
<tr>
<td><a href="M_Alteruna_Multiplayer_GetSynchronizable">GetSynchronizable</a></td>
<td> </td></tr>
<tr>
<td><a href="M_Alteruna_Multiplayer_GetUser">GetUser</a></td>
<td> </td></tr>
<tr>
<td><a href="M_Alteruna_Multiplayer_HasSynchroniable">HasSynchroniable</a></td>
<td> </td></tr>
<tr>
<td><a href="M_Alteruna_Multiplayer_InvokeRemoteProcedure">InvokeRemoteProcedure(String, UserId, ProcedureParameters, ISerializable, Reliability, RemoteProcedureReply, RemoteProcedureAck)</a></td>
<td> </td></tr>
<tr>
<td><a href="M_Alteruna_Multiplayer_InvokeRemoteProcedure_1">InvokeRemoteProcedure(String, UInt16, ProcedureParameters, ISerializable, Reliability, RemoteProcedureReply, RemoteProcedureAck)</a></td>
<td> </td></tr>
<tr>
<td><a href="M_Alteruna_Multiplayer_JoinMatchmaking">JoinMatchmaking()</a></td>
<td> </td></tr>
<tr>
<td><a href="M_Alteruna_Multiplayer_JoinMatchmaking_1">JoinMatchmaking(UInt16)</a></td>
<td> </td></tr>
<tr>
<td><a href="M_Alteruna_Multiplayer_JoinOnDemandRoom">JoinOnDemandRoom</a></td>
<td> </td></tr>
<tr>
<td><a href="M_Alteruna_Multiplayer_JoinOwnRoom">JoinOwnRoom</a></td>
<td> </td></tr>
<tr>
<td><a href="M_Alteruna_Multiplayer_JoinRoom">JoinRoom(Room)</a></td>
<td> </td></tr>
<tr>
<td><a href="M_Alteruna_Multiplayer_JoinRoom_1">JoinRoom(Room, UInt16)</a></td>
<td> </td></tr>
<tr>
<td><a href="M_Alteruna_Multiplayer_MulticastRemoteProcedure">MulticastRemoteProcedure</a></td>
<td> </td></tr>
<tr>
<td><a href="M_Alteruna_Multiplayer_OnEndpointConnected">OnEndpointConnected</a></td>
<td> </td></tr>
<tr>
<td><a href="M_Alteruna_Multiplayer_OnEndpointDisconnected">OnEndpointDisconnected</a></td>
<td> </td></tr>
<tr>
<td><a href="M_Alteruna_Multiplayer_OnForceSynced">OnForceSynced</a></td>
<td> </td></tr>
<tr>
<td><a href="M_Alteruna_Multiplayer_OnLockAquired">OnLockAquired</a></td>
<td> </td></tr>
<tr>
<td><a href="M_Alteruna_Multiplayer_OnLockDenied">OnLockDenied</a></td>
<td> </td></tr>
<tr>
<td><a href="M_Alteruna_Multiplayer_OnLockRequested">OnLockRequested</a></td>
<td> </td></tr>
<tr>
<td><a href="M_Alteruna_Multiplayer_OnNetworkError">OnNetworkError</a></td>
<td> </td></tr>
<tr>
<td><a href="M_Alteruna_Multiplayer_OnOtherUserJoined">OnOtherUserJoined</a></td>
<td> </td></tr>
<tr>
<td><a href="M_Alteruna_Multiplayer_OnOtherUserLeft">OnOtherUserLeft</a></td>
<td> </td></tr>
<tr>
<td><a href="M_Alteruna_Multiplayer_OnPacketRouted">OnPacketRouted</a></td>
<td> </td></tr>
<tr>
<td><a href="M_Alteruna_Multiplayer_OnPacketSent">OnPacketSent</a></td>
<td> </td></tr>
<tr>
<td><a href="M_Alteruna_Multiplayer_OnRoomJoined">OnRoomJoined</a></td>
<td> </td></tr>
<tr>
<td><a href="M_Alteruna_Multiplayer_OnRoomLeft">OnRoomLeft</a></td>
<td> </td></tr>
<tr>
<td><a href="M_Alteruna_Multiplayer_OnRoomListUpdated">OnRoomListUpdated</a></td>
<td> </td></tr>
<tr>
<td><a href="M_Alteruna_Multiplayer_OnUnlocked">OnUnlocked</a></td>
<td> </td></tr>
<tr>
<td><a href="M_Alteruna_Multiplayer_RefreshRoomList">RefreshRoomList</a></td>
<td> </td></tr>
<tr>
<td><a href="M_Alteruna_Multiplayer_RegisterLicense">RegisterLicense</a></td>
<td> </td></tr>
<tr>
<td><a href="M_Alteruna_Multiplayer_RegisterRemoteProcedure">RegisterRemoteProcedure</a></td>
<td> </td></tr>
<tr>
<td><a href="M_Alteruna_Multiplayer_RegisterSynchronizable">RegisterSynchronizable</a></td>
<td> </td></tr>
<tr>
<td><a href="M_Alteruna_Multiplayer_ReplyRemoteProcedure">ReplyRemoteProcedure</a></td>
<td> </td></tr>
<tr>
<td><a href="M_Alteruna_Multiplayer_SendToBucket">SendToBucket</a></td>
<td> </td></tr>
<tr>
<td><a href="M_Alteruna_Multiplayer_Start">Start</a></td>
<td> </td></tr>
<tr>
<td><a href="M_Alteruna_Multiplayer_Sync">Sync</a></td>
<td> </td></tr>
<tr>
<td><a href="M_Alteruna_Multiplayer_TryLockResource">TryLockResource</a></td>
<td> </td></tr>
<tr>
<td><a href="M_Alteruna_Multiplayer_UnlockResource">UnlockResource</a></td>
<td> </td></tr>
<tr>
<td><a href="M_Alteruna_Multiplayer_Update">Update</a></td>
<td> </td></tr>
<tr>
<td><a href="M_Alteruna_Multiplayer_WaitLockResource">WaitLockResource</a></td>
<td> </td></tr>
</table>

## Fields
<table>
<tr>
<td><a href="F_Alteruna_Multiplayer_ApplicationID">ApplicationID</a></td>
<td> </td></tr>
<tr>
<td><a href="F_Alteruna_Multiplayer_AvatarPrefab">AvatarPrefab</a></td>
<td> </td></tr>
<tr>
<td><a href="F_Alteruna_Multiplayer_AvatarSpawnLocation">AvatarSpawnLocation</a></td>
<td> </td></tr>
<tr>
<td><a href="F_Alteruna_Multiplayer_AvatarSpawnLocations">AvatarSpawnLocations</a></td>
<td> </td></tr>
<tr>
<td><a href="F_Alteruna_Multiplayer_Buckets">Buckets</a></td>
<td> </td></tr>
<tr>
<td><a href="F_Alteruna_Multiplayer_Connected">Connected</a></td>
<td> </td></tr>
<tr>
<td><a href="F_Alteruna_Multiplayer_Disconnected">Disconnected</a></td>
<td> </td></tr>
<tr>
<td><a href="F_Alteruna_Multiplayer_ForceSynced">ForceSynced</a></td>
<td> </td></tr>
<tr>
<td><a href="F_Alteruna_Multiplayer_LicenseRegistered">LicenseRegistered</a></td>
<td> </td></tr>
<tr>
<td><a href="F_Alteruna_Multiplayer_LockAquired">LockAquired</a></td>
<td> </td></tr>
<tr>
<td><a href="F_Alteruna_Multiplayer_LockDenied">LockDenied</a></td>
<td> </td></tr>
<tr>
<td><a href="F_Alteruna_Multiplayer_LockRequested">LockRequested</a></td>
<td> </td></tr>
<tr>
<td><a href="F_Alteruna_Multiplayer_LockUnlocked">LockUnlocked</a></td>
<td> </td></tr>
<tr>
<td><a href="F_Alteruna_Multiplayer_LogLevel">LogLevel</a></td>
<td> </td></tr>
<tr>
<td><a href="F_Alteruna_Multiplayer_MaxPlayers">MaxPlayers</a></td>
<td> </td></tr>
<tr>
<td><a href="F_Alteruna_Multiplayer_NetworkError">NetworkError</a></td>
<td> </td></tr>
<tr>
<td><a href="F_Alteruna_Multiplayer_OtherUserJoined">OtherUserJoined</a></td>
<td> </td></tr>
<tr>
<td><a href="F_Alteruna_Multiplayer_OtherUserLeft">OtherUserLeft</a></td>
<td> </td></tr>
<tr>
<td><a href="F_Alteruna_Multiplayer_PacketReceived">PacketReceived</a></td>
<td> </td></tr>
<tr>
<td><a href="F_Alteruna_Multiplayer_PacketSent">PacketSent</a></td>
<td> </td></tr>
<tr>
<td><a href="F_Alteruna_Multiplayer_RoomJoined">RoomJoined</a></td>
<td> </td></tr>
<tr>
<td><a href="F_Alteruna_Multiplayer_RoomLeft">RoomLeft</a></td>
<td> </td></tr>
<tr>
<td><a href="F_Alteruna_Multiplayer_RoomListUpdated">RoomListUpdated</a></td>
<td> </td></tr>
<tr>
<td><a href="F_Alteruna_Multiplayer_SpawnAvatarOnJoin">SpawnAvatarOnJoin</a></td>
<td> </td></tr>
<tr>
<td><a href="F_Alteruna_Multiplayer_SpawnAvatarPerIndex">SpawnAvatarPerIndex</a></td>
<td> </td></tr>
</table>

## See Also


#### Reference
<a href="N_Alteruna">Alteruna Namespace</a>  
