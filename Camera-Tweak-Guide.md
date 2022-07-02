So in context, I have made a brand new tweak called **Camera Tweak**, available in the 2.9.2.0 version and fork! This tweak enables you to have a more freestyle-style camera! I made this guide for everyone to understand its contents and to know what to do. It was really challenging to code this function, but I did it. It was really fun in the process. 

# General settings
We will have three general settings to config: **Move velocity**, **Look at velocity** and **Replay FOV**. This setting is global and will affect all camera settings.

## 🐈‍⬛ Move velocity
Move velocity is camera moving speed from A to B. The lower the move velocity, the smoother the camera will move. Default value is `4`.

In the picture below, the value is `2`.

[[https://user-images.githubusercontent.com/63276803/175758317-c6719c48-5006-4822-962c-2eac7635b88a.gif|width=400px]]

## 🐈‍⬛ Look velocity
Look velocity is camera rotation speed. It functions like **Move velocity**. Default value is `4`.

In the picture below, the value is `2`

[[https://user-images.githubusercontent.com/63276803/175758750-8a79a0a2-0204-434d-8790-8f1d6ef5a4ef.gif|width=400px]]

## 🐈‍⬛ Replay FOV
Replay FOV is field of view of highlights made during game (not FOV in a replay file). Default value is `0.5`.

# Camera specific settings
In this field, we will work with the camera parameters designed for each camera.

## 🐈‍⬛ Camera override
This function will replace one camera with another. For example, if you want the **High angle view** to work the same as the **Basic camera view**, you select the `High angle view` and choose the `Basic camera view` in the **Override camera** field. Then it will ask you if you want to reset the settings. It is recommended to `Yes` as it will bring the default **Basic camera view** settings to **High angle view**. Not doing so will apply your current **High angle view** parameters and may result in a weird in-game camera.

It is useful when you want to have multiple same cameras but each of them has different parameters for different use cases.

## 🐈‍⬛ FOV
FOV is field of view. Basically, the bigger the field of view, the more space, superangular and distorted the image is. Default value is `0.5`.

In the pictures below, the value are `0.7` and `1.5`.

[[https://user-images.githubusercontent.com/63276803/175765560-7932eebd-4023-4c5a-b504-1b1215c0cbda.png|width=433px]] 
[[https://user-images.githubusercontent.com/63276803/175765583-0693c42a-476d-4515-91bf-e8b596d2e1b6.png|width=433px]]

## 🐈‍⬛ PosX, PosY, PosZ; LookX, LookY, LookZ
Want to do some math? Because this is where you're going to do some maths. If you have never heard of the XYZ coordinate system, then it's time to learn.

[[https://user-images.githubusercontent.com/63276803/175820281-e710c2d4-49ea-4311-a1db-a895b17bc1bf.png|width=800px]]


Pos is position. These parameters will decide the position of the camera.  

Look is "look at" position, this is where the camera will "look" at.

Keep in mind that there are some values that are marked as green. They are expressions and are not the actual values, for example:
`cameraPosX = PosX + 100`. If you put PosX as `500`, then it's value will be `500 + 100 = 600`.

### Example: PosY
In the pictures below, camera is `Basic camera view`, the value are `800` and `350`.

[[https://user-images.githubusercontent.com/63276803/175818893-ec2f3b56-5fee-4c71-bec3-e003c4609160.png|width=433px]] 
[[https://user-images.githubusercontent.com/63276803/175818916-1fe57d13-bda3-4561-adfe-2546603e658a.png|width=433px]] 


## 🐈‍⬛ Ignore ball tracking
By default, the camera will try to look at the ball when it is in the air and/or has reached the programmed height. Enabling this field will disable the said behavior.

In the picture below, the field is `Enabled`, you can see the camera no longer moving up.

[[https://user-images.githubusercontent.com/63276803/175765407-0e3b9ce9-22a5-42df-95d3-8afdc2d6afce.gif|width=400px]]

## 🐈‍⬛🚫 Absolute value (not recommended)
This field will make all parameters become constants. This means all the properties of the cameras will no longer change. It's like you watching something through a security camera that observes a road for example, it only points to that road forever.

Unless you know how to configure it properly, do not enable this field.

## 🐈‍⬛🚫 Advanced script (not recommended)
This field allows you to have a custom script for the camera. This is high-level programming stuff and I do not recommend you putting anything there. A single error could cause the game to be unable to load or make the game pitch black.

For the tutorial, please head to this page [Camera Scripting Guide](https://github.com/takattowo/takattoFS2/wiki/Camera-Scripting-Guide).

# Tips
## 🐈‍⬛ Zero point (0,0,0),(0,0,0) 
If you enable **Absolute value** and let everything except **FOV** be `0`, you will see the zero point of the camera is at the center of the court, looking at the basket.

[[https://user-images.githubusercontent.com/63276803/175895121-d1efc9a6-8f56-4bd2-bf31-883c18e8e8ac.png|width=700px]]

## 🐈‍⬛ Value testing
Not sure what values are correct or working best for you? Then test it out five at a time!

For example, you want to find out what is the best **FOV** for **Basic camera view** (for your taste), do the followings:

1. Basic camera view: set **FOV** to your `1st value` and save.

2. High camera: Set **Override camera** to `Basic camera view`, and then set **FOV** to your `2nd value` and save.

3. Follow camera: Set **Override camera** to `Basic camera view`, and then set **FOV** to your `3rd value` and save.

Repeat the same for the rest. Get in the game, press F12 to test out which is best for you.

## 🐈‍⬛ Import/Export setting
Want to share your camera settings with everyone? Just hit the "Export" button and now you can share it anywhere. To import, click on "Import" and enter the settings you copied.

## 🐈‍⬛ Smoother zoom in/zoom out
Unfortunately, I cannot alter the in-game zoom-in/zoom-out of the camera when you dunk for example. However, you can make it transit in a smooth way that won't hurt your eyes and allow you to see better. All you need to do is lowering the **Look velocity** and **Move velocity** value.


In the pictures below, **Look velocity** and **Move velocity** value are `6` and `2`.

[[https://user-images.githubusercontent.com/63276803/175947539-35dced48-2d94-439d-8774-bf71f68c7772.gif|width=800px]] 