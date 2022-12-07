## What are Remote Procedure Calls? ##
Remote Procedure Calls within Alteruna Multiplayer allow you to register and execute functions on other clients within the same room. These functions can be executed on a specific client, or any number of clients within the room.

## How do I use RPCs? ##
To execute a procedure on other clients in the room, it must first be registered on the clients. When registering a procedure a method will be attached to the given name of the procedure, after which other clients within the same room can execute it by name. To supply the method to be executed on other clients with parameters, a ProcedureParameters object can be given when invoking the procedure.
ProcedureParameters is a container of key value pairs supporting all common data types allowing for passing parameters to procedure calls.

To execute a method on other clients within the room, it must first be registered to Alteruna Multiplayer as a remote procedure. This can be done with the use of the ``RegisterRemoteProcedure`` method on the Multiplayer component which couples a name to any method. The only requirement is that the method accepts a ProcedureParameters parameter, a ushort reflecting the client Identifier of the caller and unique numeric call identifier. 

Remote Procedures are usually registered in the ``Start()`` function, here's an example:

```csharp
void MyProcedureFunction(ushort fromUser, ProcedureParameters parameters, uint callId)
{
   ... do things ...
}

void Start()
{
   Multiplayer.RegisterRemoteProcedure("MyProcedureName", MyProcedureFunction);
}
```

After it has been registered on all clients, the Procedure can be called by a User on any other User's client.

```csharp
void CallMyProcedure()
{
   ProcedureParameters parameters = new ProcedureParameters();
   parameters.Set("value", 16.0f);
   Multiplayer.InvokeRemoteProcedure("MyProcedureName", parameters, targetUser.Index);
}
```

After it has been registered it can be invoked by using the ``InvokeRemoteProcedure`` method on the Multiplayer component by its registered name. 

The InvokeRemoteProcedure method can be supplied with a ProcedureParameters argument allowing data to be passed to the procedure being executed on other clients. The method can also be given either a specific UserID of any user within the room to execute the procedure on that client specifically, or be given ``UserId.All`` to execute the procedure on all other clients within the room.

### Procedure parameters ###
ProcedureParameters allows for passing an arbitrary amount of parameters to a remote procedure call.
Each parameter must be given a name and a value that are assigned in the calling client, and received and processed in the called client.

The data types currently supported by Alteruna Multiplayer for a procedure parameters are the following,

* bool
* int
* uint
* short
* ushort
* float
* string
* byte
* byte array


Parameters are assigned using the .Set methods and read using the .Get methods on the ProcedureParameters instance.