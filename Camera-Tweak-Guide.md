So in context, I have made a brand new tweak called **Camera Tweak**, available in the 2.9.2.0 version and fork! This tweak enables you to have a more freestyle-style camera! I made this guide for everyone to understand its stuff and to know what to do. It was really challenging to code this function but I did it!

# General settings
We will have three general settings to config: **Speed velocity**, **Look at velocity** and **Replay FOV**. This setting is global and will affect all camera settings.

## 🐈‍⬛ Speed velocity
Speed velocity is camera moving speed from A to B. Default value is `4` 

In the picture bellow, the value is `2`

[[https://user-images.githubusercontent.com/63276803/175758317-c6719c48-5006-4822-962c-2eac7635b88a.gif|width=400px]]

## 🐈‍⬛ Look at velocity
Look at velocity is camera rotation speed. Default value is `4` 

In the picture bellow, the value is `2`

[[https://user-images.githubusercontent.com/63276803/175758750-8a79a0a2-0204-434d-8790-8f1d6ef5a4ef.gif|width=400px]]

## 🐈‍⬛ Replay FOV
Replay FOV is field of view of highlights made during game (not FOV in a replay file). Default value is `0.5` 

# Camera specific settings
In this field, we will work with the camera parameters designed for each camera.

## 🐈‍⬛ Camera override
This function will replace one camera with another. For example, if you want the **High angle view** to work the same as the **Basic camera view**, you select the `High angle view` and choose the `Basic camera view` in the **Override camera** field. Then it will ask you if you want to keep the settings. It is recommended to `no` as it will bring the **Basic camera view** settings to **High angle view**. Not doing so will apply your current **High angle view** parameters and may result in a weird in-game camera.

## 🐈‍⬛ FOV
FOV is field of view. Basically, the bigger the field of view, the more space, superangular and distorted the image is. Default value is `0.5` 

In the picture bellow, left has the value `0.1` and right has the value `1.5`


## 🐈‍⬛ PosX, PosY, PosZ
Pos is position. These parameters will decide the position of the camera. Keep in mind these are base parameters for camera to function. It is not static and will change 