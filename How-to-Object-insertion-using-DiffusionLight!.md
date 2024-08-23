Here, we explain how to do Object insertion with DiffusionLight. 

Note that, I'm basically follow the tutorial from https://www.youtube.com/watch?v=Cf8Ma5hy9hU&loop=0

## Prerequired Software
This example is going to useBlender. Please install the following required software before continuing.
- [Blender](https://www.blender.org/)
- [Fspy](https://fspy.io/)

## Image Preparation

Assume you already run DiffusionLight. Here we will have 2 images, which are the image that we want to inserted object `kitchen.png` and the environment map from DiffusionLight `kitchen.exr`

![image](https://github.com/user-attachments/assets/d4fbdf05-a2bd-41e3-85e6-1448d3f4c699)

if you are struggle to get the exr file. please see a tutorial on How to run DiffusionLight from https://www.youtube.com/watch?v=gHej6E02wwo

## Create the ground plane with Fspy
We are going to need a "ground plane" to cast shadows. Here, we use Fspy to find where to put the ground plane. Here, we will use the countertop as a ground plane. So, we drag the red line to match the perspective of the countertop and the blue line to match the bottle

![image](https://github.com/user-attachments/assets/cc2caeb1-6d1c-49b7-80bd-a4d7738675de)

Please make sure that the axis matches the blender, which is Z-up. However, DiffusionLight is looking from X- in the blender format. So the X axis should be point away from the screen as shown in the image below

![image](https://github.com/user-attachments/assets/4bd89ab9-48f6-486c-ad0d-17ed356a5b21)

Please make sure that the axis is corrected by using vanishing point -Z and X 

![image](https://github.com/user-attachments/assets/e232d716-59b2-4129-873e-3ef2bc62a4cb)

and using xy grid floor 

![image](https://github.com/user-attachments/assets/b3c86c34-34db-400d-be45-ee46a5b68eb1)

Then saved it to be the `.fspy` file.

## Render with Blender

We are going to use Blende to insert 3D object to an image.

First, please make sure that you remove the existing light and camera from the scene

![image](https://github.com/user-attachments/assets/d9b79d94-4124-4abc-9eb7-675cc441612b)

Then, we import the fspy file

![image](https://github.com/user-attachments/assets/11b1a6fc-ed9e-423f-b910-7a1907a848e4)


You will get the cameras with the image in the middle 

![image](https://github.com/user-attachments/assets/0e5bd126-0eae-4ab5-b739-16dddfa79372)

Then, we create a plane to be a background that the shadow will cast on.

![image](https://github.com/user-attachments/assets/a6e4f349-4a70-4e04-b087-d1cecb7379b9)

Then at the right of the screen, click on the plane and go to the object tab > Visibility, and tick *Shadow Catcher*

![image](https://github.com/user-attachments/assets/c1b01416-c734-42d8-8986-0331572a912b)

Please make sure that you have already enabled transparency in the Render tab on the right of the screen.

![image](https://github.com/user-attachments/assets/8afb764d-bc54-464d-a573-8204fd03e67a)

Then, We add the object that we want to insert into the scene.

![image](https://github.com/user-attachments/assets/5dc2a178-ef9c-4a5b-a754-6c602177b0f9)

Then we will add the environment map \to the scene by going to the right side of the screen go to the world tab > Surface. set the surface to the background and color to `kitchen.exr`

![image](https://github.com/user-attachments/assets/16741c98-6654-4954-a6e5-ad67cee87bd7)

The shading node of world should look like this 

![image](https://github.com/user-attachments/assets/72496d34-42f9-48f3-9b38-5bfab22bff36)

The rendered image should have a shadow like this.

![image](https://github.com/user-attachments/assets/e1b7cd2d-f477-4350-a841-c9a759fbad9b)

Then, we going to add the background to the render image, by going to the composite tab on the top and add the composite node like this

![image](https://github.com/user-attachments/assets/9df71e83-09f0-4a27-8f5f-e610a8739796)

Well done! After you click the render one last time, You are now getting an image with the new 3D object insert into it!

![image](https://github.com/user-attachments/assets/7e8ea4be-2241-45a2-8e36-fd74291601fe)

