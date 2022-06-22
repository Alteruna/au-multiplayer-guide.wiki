## What is the Multiplayer Component? ##
The multiplayer component is what enables a Unity project to become a multiplayer application.
In order for your application to work with Alteruna Multiplayer, there must be a Multiplayer Component in the scene.

The component looks like this:

![image](https://user-images.githubusercontent.com/90312525/172620244-504e3a8b-2904-4f30-b786-001b6529fc2a.png)
<br><sub>Figure 2.1</sub>

## What do all these things mean? ##
### Application ID ###
In order for applications to discover and exchange application state with other running instances on the network, each application must be assigned a unique Global Unique Identifier (GUID). This is what we refer to as the Application ID. The application ID acts as a filter and allows your application to solely discover and connect to other instances of the same application.

You can Generate a new Application ID by pressing the ``Generate Application ID`` button. <br>*Keep in mind that re-generating your Application ID will require you to re-register your license as it is bound to a specific Application ID.*</br>

### What is Log Level? ###
You can choose to decide the severity log level of output from Alteruna Multiplayer. The log level defines the least level of output you wish to get from the framework and acts as a log message filter. Anything with the chosen severity grade and below will pass through the filter and get logged in Unity’s console. During development, common practice is to keep the log level at Debug. This will effectively force Alteruna Multiplayer to log all messages to Unity’s console. During deployment, a severity grade of Error or None is recommended for performance.

### Buckets ###
This shows you the current state of all the Buckets in the project.

![image](https://user-images.githubusercontent.com/90312525/172623606-1accb3f4-3294-426b-a59d-7778c9d5a033.png)
<br><sub>Figure 2.2</sub>

#### What is a bucket? ####
- A bucket is a list of Users in the Room. 
- A User can only be in one bucket at a time. 
- Network traffic can be regulated separately to separate Buckets by sending data to different people at different rates.

### Avatar ###
This menu can be used to automatically spawn Avatars to represent each User in a Room.

If you enable ``Automatically Spawn Avatar`` the menu will give you more options like this.

![image](https://user-images.githubusercontent.com/90312525/172624095-939ea020-0e9e-4079-a53d-5e3fac6c9ef4.png)
<br><sub>Figure 2.3</sub>
