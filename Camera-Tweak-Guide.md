So in context, I have made a brand new tweak called **Camera Tweak**, available in the 2.9.2.0 version and fork! This tweak enables you to have a more freestyle-style camera! I made this guide for everyone to understand its stuff and to know what to do. It was really challenging to code this function but I did it!

# General settings
We will have three general settings to config: **Speed velocity**, **Look at velocity** and **Replay FOV**. This setting is global and will affect all camera settings.

## 🐈‍⬛ Speed velocity
Speed velocity is camera moving speed from A to B. Default value is `4` 

In the picture below, the value is `2`

[[https://user-images.githubusercontent.com/63276803/175758317-c6719c48-5006-4822-962c-2eac7635b88a.gif|width=400px]]

## 🐈‍⬛ Look at velocity
Look at velocity is camera rotation speed. Default value is `4` 

In the picture below, the value is `2`

[[https://user-images.githubusercontent.com/63276803/175758750-8a79a0a2-0204-434d-8790-8f1d6ef5a4ef.gif|width=400px]]

## 🐈‍⬛ Replay FOV
Replay FOV is field of view of highlights made during game (not FOV in a replay file). Default value is `0.5` 

# Camera specific settings
In this field, we will work with the camera parameters designed for each camera.

## 🐈‍⬛ Camera override
This function will replace one camera with another. For example, if you want the **High angle view** to work the same as the **Basic camera view**, you select the `High angle view` and choose the `Basic camera view` in the **Override camera** field. Then it will ask you if you want to reset the settings. It is recommended to `Yes` as it will bring the default **Basic camera view** settings to **High angle view**. Not doing so will apply your current **High angle view** parameters and may result in a weird in-game camera.

It is useful when you want to have multiple same cameras but each of them has different parameters for different use cases.

## 🐈‍⬛ FOV
FOV is field of view. Basically, the bigger the field of view, the more space, superangular and distorted the image is. Default value is `0.5` 

Lower FOV (Left) vs Higher FOV (Right)

[[https://media.discordapp.net/attachments/846028536912543776/990154437416869998/50fov.jpg|width=400px]] [[https://media.discordapp.net/attachments/846028536912543776/990154437664329768/90fov.jpg|width=400px]]

In the picture below, the value is `0.5` vs `0.7` vs `1.5`

[[https://user-images.githubusercontent.com/63276803/175765571-194fbba8-d822-4a44-8552-e160b107e03f.png|width=266px]] 
[[https://user-images.githubusercontent.com/63276803/175765560-7932eebd-4023-4c5a-b504-1b1215c0cbda.png|width=266px]] 
[[https://user-images.githubusercontent.com/63276803/175765583-0693c42a-476d-4515-91bf-e8b596d2e1b6.png|width=266px]]

## 🐈‍⬛ PosX, PosY, PosZ
Pos is position. These parameters will decide the position of the camera. Keep in mind they are not static values and may change based on the specific camera behaviors.

## 🐈‍⬛ Ignore ball tracking
By default, the camera will try to look at the ball when it is in the air and/or has reached the programmed height. Enabling this field will ignore the ball tracking.

In the picture below, the field is `Enabled`, you can see the camera no longer moving up.

[[https://user-images.githubusercontent.com/63276803/175765407-0e3b9ce9-22a5-42df-95d3-8afdc2d6afce.gif|width=400px]]

<hr>


# Bruh what are these symbols????? [[https://media.discordapp.net/attachments/846028536912543776/990161100291059792/unknown.png|width=200px]]
I made this in paint<br>
[[https://media.discordapp.net/attachments/846028536912543776/990163254783397938/what.png|width=400px]]