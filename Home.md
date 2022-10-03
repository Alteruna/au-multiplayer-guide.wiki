# Alteruna Namespace


Primary namespace for Alteruna Multiplayer



## Classes
<table>
<tr>
<td><a href="T_Alteruna_Avatar">Avatar</a></td>
<td> </td></tr>
<tr>
<td><a href="T_Alteruna_Bucket">Bucket</a></td>
<td> </td></tr>
<tr>
<td><a href="T_Alteruna_BucketBehavior">BucketBehavior</a></td>
<td> </td></tr>
<tr>
<td><a href="T_Alteruna_CommunicationBridge">CommunicationBridge</a></td>
<td>Holds reference for active <code>Multiplayer</code> component.</td></tr>
<tr>
<td><a href="T_Alteruna_Endpoint">Endpoint</a></td>
<td> </td></tr>
<tr>
<td><a href="T_Alteruna_InputSynchronizable">InputSynchronizable</a></td>
<td>Synchronize inputs (255 buttons and 255 axis maximum) The input vales will update on this and other clients simultaneously. 

## Example
Sync inputs and move transform based on those inputs. Note that this does not sync position, after a while the positions could become unsynced. 

**C#**  
``` C#
using UnityEngine;
public class SyncedPlayerMovement : MonoBehaviour
{
    //reference to a InputSynchronizable object in the scene with a avatar.
    public InputSynchronizable InputSync;
    public float Speed = 5;

    private void Start() {
        InputSync.AddAxis(new[] {"Horizontal", "Vertical"});
    }

    private void Update() {
        float scaledSpeed = Speed * Time.deltaTime;
        transform.Translate(
            scaledSpeed * InputSync.AxesValues[0],
            scaledSpeed * InputSync.AxesValues[1],
            0);
    }
 }
```
</td></tr>
<tr>
<td><a href="T_Alteruna_Multiplayer">Multiplayer</a></td>
<td> </td></tr>
<tr>
<td><a href="T_Alteruna_NameGenerator">NameGenerator</a></td>
<td>Class <code>NameGenerator</code> generates names from a random animal and adjective.</td></tr>
<tr>
<td><a href="T_Alteruna_ProcedureParameters">ProcedureParameters</a></td>
<td> </td></tr>
<tr>
<td><a href="T_Alteruna_Reader">Reader</a></td>
<td>Class <code>Reader</code> is used to read data from a <code>IPacketProcessor</code>.</td></tr>
<tr>
<td><a href="T_Alteruna_Rigidbody2DSynchronizable">Rigidbody2DSynchronizable</a></td>
<td>Synchronize a <code>Rigidbody2D</code> component</td></tr>
<tr>
<td><a href="T_Alteruna_RigidbodySynchronizable">RigidbodySynchronizable</a></td>
<td>Synchronize a <code>Rigidbody</code> component</td></tr>
<tr>
<td><a href="T_Alteruna_Room">Room</a></td>
<td> </td></tr>
<tr>
<td><a href="T_Alteruna_Service">Service</a></td>
<td> </td></tr>
<tr>
<td><a href="T_Alteruna_ServiceState">ServiceState</a></td>
<td> </td></tr>
<tr>
<td><a href="T_Alteruna_Spawner">Spawner</a></td>
<td>Class <code>Spawner</code> defines a component which can instantiate and destrot objects on all clients in the Room simultaneously.</td></tr>
<tr>
<td><a href="T_Alteruna_Synchronizable">Synchronizable</a></td>
<td>Class <code>Synchronizable</code> defines a base contaning data to be synchronized with other clients in the Room.</td></tr>
<tr>
<td><a href="T_Alteruna_TransformSynchronizable">TransformSynchronizable</a></td>
<td>Class <code>TransformSynchronizable</code> defines a component which synchronizes its gameobjects transform with other clients in the Playroom.</td></tr>
<tr>
<td><a href="T_Alteruna_UniqueAvatarChild">UniqueAvatarChild</a></td>
<td>Instantiate a prefab as a child from a array. If avatar index goes beyond the lenght of the array, it will loop.</td></tr>
<tr>
<td><a href="T_Alteruna_UniqueAvatarColor">UniqueAvatarColor</a></td>
<td>Change Hue to a unlike color based on avatar index.</td></tr>
<tr>
<td><a href="T_Alteruna_UniqueID">UniqueID</a></td>
<td>Class <code>UniqueID</code> defines an application-wide unique ID for identifying objects to be synced between clients in a Playroom.</td></tr>
<tr>
<td><a href="T_Alteruna_UnityLog">UnityLog</a></td>
<td>Class <code>UnityLog</code> is responsible for logging <code>Trinity</code> messages and events.</td></tr>
<tr>
<td><a href="T_Alteruna_UnityReader">UnityReader</a></td>
<td>Class <code>UnityReader</code> is used to write data to a <code>IPacketProcessor</code>.</td></tr>
<tr>
<td><a href="T_Alteruna_UnityWriter">UnityWriter</a></td>
<td>Class <code>UnityWriter</code> is used to write data to a <code>IPacketProcessor</code>.</td></tr>
<tr>
<td><a href="T_Alteruna_User">User</a></td>
<td> </td></tr>
<tr>
<td><a href="T_Alteruna_Writer">Writer</a></td>
<td>Class <code>Writer</code> is used to write data to a <code>IPacketProcessor</code>.</td></tr>
</table>

## Interfaces
<table>
<tr>
<td><a href="T_Alteruna_IServiceListener">IServiceListener</a></td>
<td> </td></tr>
<tr>
<td><a href="T_Alteruna_IServiceStateListener">IServiceStateListener</a></td>
<td> </td></tr>
</table>

## Delegates
<table>
<tr>
<td><a href="T_Alteruna_RemoteProcedure">RemoteProcedure</a></td>
<td> </td></tr>
<tr>
<td><a href="T_Alteruna_RemoteProcedureAck">RemoteProcedureAck</a></td>
<td> </td></tr>
<tr>
<td><a href="T_Alteruna_RemoteProcedureReply">RemoteProcedureReply</a></td>
<td> </td></tr>
</table>