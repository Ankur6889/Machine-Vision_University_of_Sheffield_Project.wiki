Welcome to the Machine-Vision_University_of_Sheffield_Project wiki!
Part 1: Results Obtained
The results obtained for 3 different tasks with varying difficulty level are shown below. All the tasks were successfully completed. 

Easy:
 
![image](https://user-images.githubusercontent.com/84991555/174306400-c0bd5cc5-a577-4122-b3a0-7b789edb73d4.png)

Medium:

![image](https://user-images.githubusercontent.com/84991555/174306878-d7cd3941-1bc2-4a39-a6f5-d86fd9998b43.png)

Difficult: 

![image](https://user-images.githubusercontent.com/84991555/174306965-9f18a15f-7ec4-42b7-9226-b256a50b884c.png)

Part 2: Results of binarization of the images and the value of threshold found. 
To make the image analysis easier Binarization is carried out on RGB images to obtain black and white image for further processing. The threshold value used for binarization of all the three images is 0.05

![image](https://user-images.githubusercontent.com/84991555/174307047-4b9fd45a-ee07-477a-aadb-ca1963ed82e8.png)
![image](https://user-images.githubusercontent.com/84991555/174307086-e26ec180-648b-4086-9420-8fabbfa886c7.png)
![image](https://user-images.githubusercontent.com/84991555/174307124-08518d85-1f6f-471c-8de6-74ef0aeeb239.png)

Part 3: Explanation of Solution
The steps involved in solution are discussed below: The code is similar for all the three tasks with minute changes made as per the problem statement. 

![image](https://user-images.githubusercontent.com/84991555/174310274-6d4a1140-9477-4b10-b152-713939384503.png)

2. Binarization of Image

![image](https://user-images.githubusercontent.com/84991555/174310428-5744ad94-f5a5-48f6-9c5c-08af33657d35.png)

3. Extracting the connected Components

![image](https://user-images.githubusercontent.com/84991555/174310666-90906d76-f89f-484d-be60-85fad51600eb.png)


In this block a function bwlabel is used this function labels the connected objects in the image. These components are then connected to RGB image using label2rgb function. 

![image](https://user-images.githubusercontent.com/84991555/174310766-e7dba283-c69d-4e70-b449-8529276154da.png)

The properties of labelled components are obtained in an object called props. 

![image](https://user-images.githubusercontent.com/84991555/174308202-45e4fa4b-3e89-4aa3-8c3c-09ffa592bd9f.png)

These properties are then passed to a function called arrow finder which finds arrows and adds their properties to props object. 

![image](https://user-images.githubusercontent.com/84991555/174308556-b3f90ab6-17d6-4a13-ab01-060644fa9a10.png)

This function takes properties of connected objects along with original image as input parameters and classify the arrows as separate object from treasure by identifying presence of yellow dots between arrows. And provides Id to arrow on basis of presence of yellow dots and labels the objects without yellow dots as “Not Arrow”.  

![image](https://user-images.githubusercontent.com/84991555/174308652-ea02cde3-533e-4576-8f29-911c8a6cbe90.png)

![image](https://user-images.githubusercontent.com/84991555/174308690-13ec56c7-ae90-4a79-a347-7ccee367657c.png)

![image](https://user-images.githubusercontent.com/84991555/174308724-0ab292f2-2593-43c5-9966-ba6e1f0d64f2.png)

arrows are labelled as "Not_arrow" as highlighted by red box

![image](https://user-images.githubusercontent.com/84991555/174309055-07ef7ae4-1735-4ab3-b3a9-4aaca0dc1ed3.png)

In this section of code properties of yellow dots are computed. 

![image](https://user-images.githubusercontent.com/84991555/174309774-242ceab4-9f5d-440f-a95b-70bf0a56e94d.png)

This block of code helps in getting all the properties of arrows and corresponding yellow dots in a single object called props. 

![image](https://user-images.githubusercontent.com/84991555/174311576-6292e3f9-3938-498c-a7f7-61aec446b68e.png)

![image](https://user-images.githubusercontent.com/84991555/174311736-83195a86-0b13-41e3-887e-99bb2c0802e2.png)

The image depicted in Figure 36 is obtained after this step: 

![image](https://user-images.githubusercontent.com/84991555/174311843-2d35ede1-0616-41c1-9e81-5621cf15f0a2.png)

8.Findig Arrow:

![image](https://user-images.githubusercontent.com/84991555/174311988-9aa4da19-a58f-48b9-a7b1-6a947530c7ec.png)

The approaching vector the directional directive obtained by subtracting the co-ordinates of centroid of yellow dot by centroid of arrow. We increment this directional directive with the distance between centroid of yellow dot and centroid of arrow when the acquired coordinates enter the boundary of a bounding box the control transfers to that arrow and the same procedure is repeated till the treasure is reached. 

![image](https://user-images.githubusercontent.com/84991555/174312161-8f6e82b7-efef-4e55-bc6d-0d8728798189.png)

The mechanism for detecting the co-ordinates reaching inside the bounding box is given by the following line of code. 

![image](https://user-images.githubusercontent.com/84991555/174312366-cb2aa32e-cb9d-4f20-80a3-1c268e2ab3a3.png)

The complete code has been attached and can be seen 

