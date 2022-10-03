# Synchronizable Class


Class `Synchronizable` defines a base contaning data to be synchronized with other clients in the Room.



## Definition
**Namespace:** <a href="N_Alteruna">Alteruna</a>  
**Assembly:** Alteruna.Trinity (in Alteruna.Trinity.dll) Version: 0.8.1

**C#**
``` C#
public abstract class Synchronizable : CommunicationBridge
```

<table><tr><td><strong>Inheritance</strong></td><td><a href="https://learn.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>  →  Object  →  Component  →  Behaviour  →  MonoBehaviour  →  <a href="T_Alteruna_CommunicationBridge">CommunicationBridge</a>  →  Synchronizable</td></tr>
<tr><td><strong>Derived</strong></td><td><a href="T_Alteruna_Rigidbody2DSynchronizable">Alteruna.Rigidbody2DSynchronizable</a><br /><a href="T_Alteruna_RigidbodySynchronizable">Alteruna.RigidbodySynchronizable</a><br /><a href="T_Alteruna_TransformSynchronizable">Alteruna.TransformSynchronizable</a></td></tr>
</table>



## Constructors
<table>
<tr>
<td><a href="M_Alteruna_Synchronizable__ctor">Synchronizable</a></td>
<td> </td></tr>
</table>

## Properties
<table>
<tr>
<td><a href="P_Alteruna_Synchronizable_HasOwnership">HasOwnership</a></td>
<td> </td></tr>
</table>

## Methods
<table>
<tr>
<td><a href="M_Alteruna_Synchronizable_AssembleData">AssembleData</a></td>
<td>Called by the <code>SynchronizableManager</code> when we want to commit our data.</td></tr>
<tr>
<td><a href="M_Alteruna_Synchronizable_Commit">Commit</a></td>
<td>This method informs the <code>SynchronizableManager</code> that this synchronizable has new data that needs to be synced.</td></tr>
<tr>
<td><a href="M_Alteruna_Synchronizable_DisassembleData">DisassembleData</a></td>
<td>Called by the <code>SynchronizableManager</code> when we have recieved data for this synchronizable from another client in our Room.</td></tr>
<tr>
<td><a href="M_Alteruna_Synchronizable_GetUID">GetUID</a></td>
<td> </td></tr>
<tr>
<td><a href="M_Alteruna_Synchronizable_LockAquired">LockAquired</a></td>
<td> </td></tr>
<tr>
<td><a href="M_Alteruna_Synchronizable_LockDenied">LockDenied</a></td>
<td> </td></tr>
<tr>
<td><a href="M_Alteruna_Synchronizable_OverrideUID">OverrideUID</a></td>
<td>Override this <code>Synchronizables</code> current unique ID with a new Guid.</td></tr>
<tr>
<td><a href="M_Alteruna_Synchronizable_ReleaseOwnership">ReleaseOwnership</a></td>
<td> </td></tr>
<tr>
<td><a href="M_Alteruna_Synchronizable_Serialize">Serialize</a></td>
<td> </td></tr>
<tr>
<td><a href="M_Alteruna_Synchronizable_SyncUpdate">SyncUpdate</a></td>
<td> </td></tr>
<tr>
<td><a href="M_Alteruna_Synchronizable_TakeOwnership">TakeOwnership</a></td>
<td> </td></tr>
<tr>
<td><a href="M_Alteruna_Synchronizable_Unserialize">Unserialize</a></td>
<td> </td></tr>
</table>

## Fields
<table>
<tr>
<td><a href="F_Alteruna_Synchronizable_BucketBehaviors">BucketBehaviors</a></td>
<td> </td></tr>
<tr>
<td><a href="F_Alteruna_Synchronizable_MAX_LOD">MAX_LOD</a></td>
<td> </td></tr>
</table>

## See Also


#### Reference
<a href="N_Alteruna">Alteruna Namespace</a>  
