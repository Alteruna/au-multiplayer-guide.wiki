- In this part, we will go through how to set up a project with Alteruna, how spawning works, and how to sync transforms between players.

## Setup the Project

Create a new 2D project in Unity (Unity 2020.3 or later) and follow the guides [00 Get Alteruna Multiplayer](https://github.com/Alteruna/au-multiplayer-wiki/wiki/00-Get-Alteruna-Multiplayer) and [01 Identify Your Application](https://github.com/Alteruna/au-multiplayer-wiki/wiki/01-Identify-Your-Application).

More information and additional resources are available on the [Alteruna Discord server](https://discord.gg/QT8KTe2Hzk).
<br><br>


## Setup the Multiplayer Component
- Create an empty GameObject in the scene.

![image](https://user-images.githubusercontent.com/90312525/172847475-daf52837-d22b-4bde-8451-d379ef354d47.png)

- Add the ``Multiplayer Component`` to the object.
<img src="https://github.com/Alteruna/au-multiplayer-guide/assets/152171730/eade2e55-ad93-4329-b15f-258653459f1c" width="350"/>
<img src="https://github.com/Alteruna/au-multiplayer-guide/assets/152171730/4e8a48a6-3965-4432-a7fa-aa87e329bf3f" width="350"/>
<br><br>


## Create Player Avatar
- Create an object to represent the player. In this example we will make a ``2D Object > Sprites > Square``.
- Add an ``Avatar`` component.
- Add a ``TransformSynchronizable2D`` component.

To control the Player, we need to create a controller component for it and then add it to our Player object.
In this example we will make a simple version of a player controller which looks like this:

```cs
public class PlayerController : CommunicationBridge
{
    public float Speed = 10.0f;
    public float RotationSpeed = 180.0f;

    private SpriteRenderer _renderer;

    public override void Possessed(bool isPossessor, User user)
    {
        enabled = isPossessor;
        
        if (isPossessor)
        {
            _renderer = GetComponent<SpriteRenderer>();
            // Set the color sprite representing me to be green
            _renderer.color = Color.green;
        }
    }

    // Only runs when possessed by me.
    void Update()
    {
        // Get the horizontal and vertical axis.
        float _translation = Input.GetAxis("Vertical") * Speed;
        float _rotation = -Input.GetAxis("Horizontal") * RotationSpeed;

        _translation *= Time.deltaTime;
        _rotation *= Time.deltaTime;

        transform.Translate(0, _translation, 0, Space.Self);
        transform.Rotate(0, 0, _rotation);
    }
}
```
<br>

## Spawn Player Avatar when joining a Room
To use our newly created Player object in our game, we must first save it as a prefab.
Once we have a player prefab, we can hook it up to the Multiplayer Component to be automatically spawned when we or someone else joins the Room.

First, in the Multiplayer Component, change the `Spawn Avatar` dropdown value to `Spawn On Join`. This will open up more options.
Put the Player prefab that we made earlier in the ``Avatar Prefab to spawn`` property.
Finally, create a new empty GameObject and place it somewhere in front of the camera. Select this GameObject in the ``AvatarSpawnLocation`` property and new players will spawn at the same location.

![image](https://github.com/Alteruna/au-multiplayer-guide/assets/152171730/d250a939-e1f0-4e89-9d19-ef6f03d03cc6.png)


Now, when we or someone else joins a Room, an instance of the Player prefab will be spawned and only accept input from the User it represents!
<br><br>


## Test it!
To test that our game works, add the ``RoomMenu`` prefab into your scene so that we can join a room easily. The prefab is located in ``Alteruna > Prefabs > RoomMenu``

![image](https://user-images.githubusercontent.com/62545992/190648039-a1019bc3-b1f3-46bf-a664-dca7f1c07a58.png)


Then, build and run the game. Now, if you start the game and join the same Room on two instances at the same time, you should see two of our Player objects but only be able to control the green one!

It should look something like this:

<img src="https://user-images.githubusercontent.com/90312525/172858371-3dc9da53-f783-4e8b-b9fe-e979a276db97.gif" width="300"/>