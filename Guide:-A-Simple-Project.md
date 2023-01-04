- In this part, we are going to make a simple example in order to understand spawning of players, controller their position and synchronize their transforms. 
All source code is available.

## Setup
Information and additional resources are available on the [Alteruna Discord server](https://discord.gg/QT8KTe2Hzk).

Create a new 2D project in Unity (Unity 2020.3 or later) and follow the guides [Get Alteruna Multiplayer](https://github.com/Alteruna/au-multiplayer-wiki/wiki/00-Get-Alteruna-Multiplayer) and [Identify Your Application](https://github.com/Alteruna/au-multiplayer-wiki/wiki/01-Identify-Your-Application).

## Setup the Multiplayer Component
- Create an empty GameObject in the scene.

![image](https://user-images.githubusercontent.com/90312525/172847475-daf52837-d22b-4bde-8451-d379ef354d47.png)

- Add the ``Multiplayer Component`` to the object.

<img src="https://user-images.githubusercontent.com/90312525/172847506-2e353399-6a1c-41a3-b80e-daf130b96891.png" width="300"/>
<img src="https://user-images.githubusercontent.com/90312525/172847744-13d3d1e6-a186-45bf-b58a-675a4eb75050.png" width="300"/>

## Create Player Avatar
- Create an object to represent the player. In this example we will make a ``2D Object > Sprites > Square``.
- Add an ``Avatar`` component.
- Add a ``TransformSynchronizable`` component.

To control the Player, we need to create a controller component for it and then add it to our Player object.
In this example we will make a simple version of a player controller which looks like this:

```cs
public class PlayerController : MonoBehaviour
{
    public float Speed = 10.0f;
    public float RotationSpeed = 180.0f;

    private Alteruna.Avatar _avatar;
    private SpriteRenderer _renderer;

    void Start()
    {
        // Get components
        _avatar = GetComponent<Alteruna.Avatar>();
        _renderer = GetComponent<SpriteRenderer>();
    }

    void Update()
    {
        // Only let input affect the avatar if it belongs to me
        if (_avatar.IsMe)
        {
            // Set the avatar representing me to be green
            _renderer.color = Color.green;

            // Get the horizontal and vertical axis.
            float _translation = Input.GetAxis("Vertical") * Speed;
            float _rotation = -Input.GetAxis("Horizontal") * RotationSpeed;

            _translation *= Time.deltaTime;
            _rotation *= Time.deltaTime;

            transform.Translate(0, _translation, 0, Space.Self);
            transform.Rotate(0, 0, _rotation);
        }
    }
}
```

Handles Input (only affect avatar in isMe) and decorate cube (green if isMe)

## Spawn Player Avatar when joining a Room
To use our newly created Player object in our game, we must first save it as a prefab.
Once we have a player prefab, we can hook it up to the Multiplayer Component to be automatically spawned when we or someone else joins the Room.

First, check the box in the ``Avatar`` settings on the Multiplayer Component named ``Automatically Spawn Avatar``, this will open up more options.
We can put our Player prefab that we made earlier in the ``Avatar Prefab to spawn`` property, and any other object from the scene in the ``AvatarSpawnLocation`` property.

![image](https://user-images.githubusercontent.com/90312525/172854336-7f250553-bca2-46d7-a987-5f8a71b9c879.png)

Now, when we or someone else joins a Room, an instance of the Player prefab will be spawned and only accept input from the User it represents!

## Test it!
To test that our game works, add the ``RoomMenu`` prefab into your scene so that we can join a room easily. The prefab is located in ``Alteruna > Prefabs > RoomMenu``

![image](https://user-images.githubusercontent.com/62545992/190648039-a1019bc3-b1f3-46bf-a664-dca7f1c07a58.png)


Then, build and run the game. Now, if you start the game and join the same Room on two instances at the same time, you should see two of our Player objects but only be able to control the green one!

It should look something like this:

<img src="https://user-images.githubusercontent.com/90312525/172858371-3dc9da53-f783-4e8b-b9fe-e979a276db97.gif" width="300"/>