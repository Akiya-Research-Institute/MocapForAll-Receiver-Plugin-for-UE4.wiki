# Download and setup
## Download
Go [release page](https://github.com/Akiya-Research-Institute/MocapForAll-Receiver-Plugin-for-UE4/releases) and download the zip file.
>![image](https://user-images.githubusercontent.com/89242761/130203402-100cc251-66c4-4360-a434-32b6f7861d2f.png)

## Setup
Unzip it and double click the .uproject file.
>![image](https://user-images.githubusercontent.com/89242761/130203597-8377b555-d603-4493-a450-0847ea7165ef.png)

Click "Yes" if you are not using VRM. If you want to use VRM, see [Install VRM4U](https://github.com/Akiya-Research-Institute/MocapForAll-Receiver-Plugin-for-UE4/wiki/How-to-use#install-vrm4u) section.
>![image](https://user-images.githubusercontent.com/89242761/130204088-538d732e-f465-4657-aa9c-3c5291ab1243.png)

# Example1: Receive transforms
## Settings in Receiver plugin
### Show plugin contents and open sample map
Turn on "Content Browser > View Options > Show Plugin Content" and open "Content Browser > MocapForAllReceiver Content > Map > Sample1_TransformCubes"
>![image](https://user-images.githubusercontent.com/89242761/130206671-087d5484-ea3f-4fed-920f-de10fc4fe7db.png)
### Settings
Select "World Outliner > BP_Sample1_TransformCubes" and select "Details > OscReceiverComponent (Inherited)". Then edit the following variables:
- OSC Server IP Address: If MocapForAll is running on the same PC, 127.0.0.1. If MocapForAll is running on other PC, put the IP address of the PC which runs the receiver plugin.
- OSC Server Port: A port number which is not used by other apps.
![image](https://user-images.githubusercontent.com/89242761/130210738-4726b4ac-9ed6-43b6-a8e7-5f81c97533ab.png)
## Settings in MocapForAll
In MocapForAll,
- turn on "Settings > Data export > VMT protocol > Send tracking points"
- turn off "Settings > Data export > VMT protocol > Send tracking points> As relative position to HMD"
- turn on "Settings > Data export > VMT protocol > Send tracking points> Tracking points to be sent"
- turn on "Settings > General > Capture hand" if you want to capture finger movements.
- enter the same IP address as the receiver pluginC in "Settings > Data export > destination IP address for VMT and VMC"
- enter the same port as the receiver plugin in "Settings > Data export > VMT protocol > Send tracking points"
>![image](https://user-images.githubusercontent.com/89242761/130207432-6f498049-202f-4b0d-8d9b-fb99ad60ad5e.png)

# Example2: Animate MetaHuman
## Import MetaHuman
## Setup BP
## Record animation by Take Recorder
## Play animation by Sequencer
# Example3: Animate VRM
## Install VRM4U
## Setup BP
## Record animation by Take Recorder
## Play animation by Sequencer
