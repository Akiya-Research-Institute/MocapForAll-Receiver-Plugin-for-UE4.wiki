(Tutorial video)  
[![MocapForAll - Animate your character in Unreal Engine](http://img.youtube.com/vi/ozQiwmaBqu4/0.jpg)](http://www.youtube.com/watch?v=ozQiwmaBqu4)

# Table of contents
- [Download and setup](#Download-and-setup)
  - [Download](#Download)
  - [Setup](#Setup)
- [Example1: Receive transforms](#Example1:-Receive-transforms)
  - [Settings in Receiver plugin](#Settings-in-Receiver-plugin)
    - [Show plugin contents and open sample map](#Show-plugin-contents-and-open-sample-map)
    - [Settings](#Settings)
  - [Settings in MocapForAll](#Settings-in-MocapForAll)
  - [Run](#Run)
- [Example2: Animate MetaHuman](#Example2:-Animate-MetaHuman)
  - [Settings in MocapForAll _](#Settings-in-MocapForAll-_)
  - [Import MetaHuman](#Import-MetaHuman)
  - [Setup BP for MetaHuman](#Setup-BP-for-MetaHuman)
  - [Record animation of MetaHuman by Take Recorder](#Record-animation-of-MetaHuman-by-Take-Recorder)
  - [Replay animation of MetaHuman by Sequencer](#Replay-animation-of-MetaHuman-by-Sequencer)
- [Example3: Animate VRM](#Example3:-Animate-VRM)
  - [Settings in MocapForAll __](#Settings-in-MocapForAll-__)
  - [Install VRM4U](#Install-VRM4U)
  - [Setup BP for VRM](#Setup-BP-for-VRM)
  - [Record animation of VRM by Take Recorder](#Record-animation-of-VRM-by-Take-Recorder)
  - [Replay animation of VRM by Sequencer](#Replay-animation-of-VRM-by-Sequencer)


# Download and setup
## Download
Go [release page](https://github.com/Akiya-Research-Institute/MocapForAll-Receiver-Plugin-for-UE4/releases) and download the zip file.
>![image](https://user-images.githubusercontent.com/89242761/130203402-100cc251-66c4-4360-a434-32b6f7861d2f.png)

## Setup
Unzip it and double click the .uproject file.
>![image](https://user-images.githubusercontent.com/89242761/130203597-8377b555-d603-4493-a450-0847ea7165ef.png)

Click "Yes" if you are not using VRM. If you want to use VRM, see [Install VRM4U](#install-vrm4u) section.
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
- enter the same IP address as the receiver plugin in "Settings > Data export > destination IP address for VMT and VMC"
- enter the same port as the receiver plugin in "Settings > Data export > VMT protocol > Send tracking points"
>![image](https://user-images.githubusercontent.com/89242761/130207432-6f498049-202f-4b0d-8d9b-fb99ad60ad5e.png)

## Run
Click Play in receiver project and Start Capture in MocapForAll.

# Example2: Animate MetaHuman
## Settings in MocapForAll _
In "Settings > General > Character", select the MetaHuman which has the same sex, size and weight as the MetaHuman you want to animate.
Other settings are the same as [Example1](#settings-in-mocapforall).

## Import MetaHuman
Export your [MetaHuman](https://www.unrealengine.com/metahuman-creator) from [Quixel Bridge](https://quixel.com/bridge)
>![image](https://user-images.githubusercontent.com/89242761/130311210-4ec3308d-ab57-4f35-ac10-b655c1653918.png)

## Setup BP for MetaHuman
Create a new BP.
>![image](https://user-images.githubusercontent.com/89242761/130311285-191b9423-9f07-4a1d-9c43-3645bbfe9d94.png)

Select BP_TrackerToControlRig as parent class.
>![image](https://user-images.githubusercontent.com/89242761/130311324-ece4eab2-b464-4f42-a3b3-daf43a8d3bf9.png)

Open the new BP and add skeletal mesh component.
>![image](https://user-images.githubusercontent.com/89242761/130311563-3e36f9a6-6c4b-4c9c-a1f2-68206e2d8a8c.png)

Select the preview mesh of the MetaHuman which has the same sex, size and weight as the imported MetaHuman.
>![image](https://user-images.githubusercontent.com/89242761/130311596-1c38432a-0a07-4f26-9490-359202fab73d.png)

Select "Components > VmtReceiverForControlRigComponent (Inherited)", then set values of "OSC Server IP Address" and "OSC Server Port" in "Details > Mocap for all" as in the same manner as [Example1](#Settings).
>![image](https://user-images.githubusercontent.com/89242761/130405698-7ffcabe8-e8cc-41de-bbde-d9e72b629110.png)

Then, compile and save the BP.

## Record animation of MetaHuman by Take Recorder
Place the new BP in the level. 
Select the Floor and the new BP. Reset their positions to (0,0,0).
>![image](https://user-images.githubusercontent.com/89242761/130311690-684126f9-4d7a-4455-bd5e-010adab424e8.png)

Select "Window > Cinematics > Take Recorder"
>![image](https://user-images.githubusercontent.com/89242761/130311799-664acd24-be44-4841-a568-051d866ca194.png)

Select "Take Recorder > Source > From Actor > NewBlueprint"
>![image](https://user-images.githubusercontent.com/89242761/130311812-a0822dc4-7c7a-4bc3-9e08-d6767745a338.png)

Click Play and the red circle in Take Recorder window.
The animation will be created at "Content > Cinematics > Takes > YYYY-MM-DD > Scene_n_nn_Subscenes > Animation"
>![image](https://user-images.githubusercontent.com/89242761/130311907-682a75ac-dc9c-4794-b71d-12dc2ea6d953.png)

## Replay animation of MetaHuman by Sequencer
Place the BP_YourMetaHuman in the level.
>![image](https://user-images.githubusercontent.com/89242761/130312083-4e79c091-2178-411c-9a96-12395cb7ef4b.png)

Add Level Sequence.
>![image](https://user-images.githubusercontent.com/89242761/130312183-4e78d19e-7e55-4406-aa6c-a46ed771331c.png)

Add track for the BP_YourMetaHuman.
>![image](https://user-images.githubusercontent.com/89242761/130312099-a3bc4342-afd8-4a06-9dd0-8f4b0a71bc82.png)

Add track for the animation under "Body" of the MetaHuman.
>![image](https://user-images.githubusercontent.com/89242761/130312124-89c755e8-71ff-4026-af2c-403fcabf994a.png)

Delete MetaHuman_ControlRig from track.
>![image](https://user-images.githubusercontent.com/89242761/130312451-0daf59dc-4e49-4f71-bf13-63cfe4a3808e.png)

Press space to replay the animation.

# Example3: Animate VRM
## Settings in MocapForAll __
Select **"VRM runtime load"** in "Settings > General > Character".
Other settings are the same as [Example1](#settings-in-mocapforall).

## Install VRM4U
Follow the [quick start guide of VRM4U](https://translate.google.com/translate?um=1&ie=UTF-8&hl=ja&client=tw-ob&sl=ja&tl=en&u=https%3A%2F%2Fruyo.github.io%2FVRM4U%2F)

## Setup BP for VRM
Create a new BP.
>![image](https://user-images.githubusercontent.com/89242761/130311285-191b9423-9f07-4a1d-9c43-3645bbfe9d94.png)

Select BP_TrackerToControlRig_VRM as parent class.
>![image](https://user-images.githubusercontent.com/89242761/130312651-59c667d8-3ece-478b-bc45-eb81fdcf7d59.png)

Open the new BP, click "Class default", then select your VRM's asset list in "Details > VRM > VRM Asset List".
>![image](https://user-images.githubusercontent.com/89242761/130312929-47eb6954-b59e-4ccb-b1fc-b7acd0e94328.png)

Select "Components > VmtReceiverComponent (Inherited)", then set values of "OSC Server IP Address" and "OSC Server Port" in "Details > Mocap for all" as in the same manner as [Example1](#Settings).
>![image](https://user-images.githubusercontent.com/89242761/130406761-afdaf056-443e-46ea-ab01-8be7d5c0cf36.png)

Then, compile and save the BP.

## Record animation of VRM by Take Recorder
Same as [Example2](#record-animation-by-take-recorder)

## Replay animation of VRM by Sequencer
Place your VRM's skeletal mesh in the level.
>![image](https://user-images.githubusercontent.com/89242761/130313167-f415ed60-4499-47c4-aedb-3252b0454a18.png)

Add Level Sequence.
>![image](https://user-images.githubusercontent.com/89242761/130312183-4e78d19e-7e55-4406-aa6c-a46ed771331c.png)

Add track for the SK_YourVrmModel.
>![image](https://user-images.githubusercontent.com/89242761/130313228-b7b8f93f-3a03-4331-9fec-31069fb38520.png)

Add the animation.
>![image](https://user-images.githubusercontent.com/89242761/130313250-cbbc59c0-0126-40d7-9577-75c032c84c5d.png)

Press space to replay the animation.