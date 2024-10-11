## The Idea
For this project, I wanted to make a clock that displayed time using colored arcs that moved clockwise from 12 AM to 12 PM and counterclockwise from 12 PM to 12 AM. Initially, this plan was to have the outline/stroke of each ellipse move per second and the rings themselves move per minute consecutively to mark how many hours had passed. I started by using my sketch from the previous assignment as my reference to translate it into P5js. 
I began by choosing my arc colors and laying them out. I had used arrays and Lerp functions before, but I opted for a more familiar method: copying/pasting the same code and altering its color and size. I had experimented with this idea by using functions to have the color change over time and to add tick marks to the circumference of the arcs, indicating minutes passed, but I often encountered errors. Instead, I decided to make a grayscale version of my clock that would serve as a background for the clock and a guide for how the arc's degrees corresponded with the time.
<img width="1402" alt="Screenshot 2024-10-11 at 1 34 06 AM" src="https://github.com/user-attachments/assets/61ed69d2-11c7-4d7d-a225-4faf361888df">


<img width="1401" alt="Screenshot 2024-10-11 at 1 40 45 AM" src="https://github.com/user-attachments/assets/61232a0b-4d6b-4ede-b9b7-3f10fad65827">

## The Trouble-Shooting
I managed to have my arcs move with the number of seconds and minutes passed, but mapping 24 hours on a 12-hour clock was challenging. I couldn't get the conditional statements for my arc animations to function. While some aspects of my clock worked, it still wasn't giving me the desired result.

<img width="1406" alt="Screenshot 2024-10-11 at 1 48 07 AM" src="https://github.com/user-attachments/assets/75cf9d72-7f67-45b6-975a-32b4d4a87796">

<img width="1408" alt="Screenshot 2024-10-11 at 1 57 27 AM" src="https://github.com/user-attachments/assets/02491a0b-b537-4633-a802-c1176dd06c14">

I further left my comfort zone and attempted to use 'for loops' and arrays to simplify my code, but I got more lost. So, I started a new draft altogether. Instead of having my rings change color completely per hour, I thought it would be more visually appealing to have them fill as the minutes passed and stay filled until the 12 PM mark, at which point each arc would then perform an inverted version of the function. This reminded me of the waxing and waning of the moon.

<img width="1410" alt="Screenshot 2024-10-10 at 6 50 01 PM" src="https://github.com/user-attachments/assets/10e38cc1-7813-44a5-bdd0-504efac22511">

<img width="1414" alt="Screenshot 2024-10-11 at 1 49 21 AM" src="https://github.com/user-attachments/assets/c8403193-a345-455e-b760-8223352a4f87">

<img width="1351" alt="Screenshot 2024-10-10 at 6 35 12 PM" src="https://github.com/user-attachments/assets/007e9e0d-690e-412f-8e8f-5c82f9130734">

While they looked much nicer, I still needed to work on making my conditional statements give me my desired results so I decided to do something simpler. Instead of having the seconds marked by the outline/stroke of my arc, I would only display minutes and still wanted to display hours. I also added a background that would change color depending on the time of day: light blue for 12am-12pm, orange for 12pm-5pm, and dark blue for 5pm-12am. My background does work and this small success kept me motivated to keep on trying.

<img width="1412" alt="Screenshot 2024-10-10 at 8 36 02 PM" src="https://github.com/user-attachments/assets/2289d4ff-c79a-4f1c-bb1f-fc9fa50d87c0">

<img width="1410" alt="Screenshot 2024-10-11 at 12 59 48 AM" src="https://github.com/user-attachments/assets/dc33a04e-bb72-45e8-adb7-05c6f9d13729">

I had created a conditional statement that only worked for the two inner arcs, but when applied to the rest of my code, this conditional still didn't apply to my other arcs. After several attempts, drafts, advice from friends, and troubleshooting, I still couldn't figure out why my conditional statements wouldn't work when I wanted the arcs to move counterclockwise. While frustrated at my results, I still learned a lot about animating in P5js and ways to make my code less lengthy. This clock project also allowed me to challenge myself and think of other ways I could apply my clock's design into future coding projects because I really did enjoy designing it.

<img width="1404" alt="Screenshot 2024-10-11 at 1 00 10 AM" src="https://github.com/user-attachments/assets/5c8db1c8-39a3-4433-be3f-6aaf22ec83a8">

<img width="1403" alt="Screenshot 2024-10-11 at 1 01 53 AM" src="https://github.com/user-attachments/assets/8c2a74a3-2417-4887-a399-efe3f7994114">

<img width="1406" alt="Screenshot 2024-10-11 at 1 05 16 AM" src="https://github.com/user-attachments/assets/cbf516fb-a3c1-4419-b383-b53817e950c2">

<img width="1400" alt="Screenshot 2024-10-11 at 1 18 51 AM" src="https://github.com/user-attachments/assets/8707e6ab-522a-45e3-9deb-7e6c7eddc52e">
<img width="1415" alt="Screenshot 2024-10-11 at 12 23 31 AM" src="https://github.com/user-attachments/assets/12f2befa-d939-48fa-9f51-1b215b5a6d76">
<img width="1410" alt="Screenshot 2024-10-11 at 12 59 48 AM" src="https://github.com/user-attachments/assets/55f1927e-c389-413c-b4b6-f4b6b13ce860">

<img width="1225" alt="Screenshot 2024-10-11 at 3 17 34 AM" src="https://github.com/user-attachments/assets/904bf3ad-1f3f-4778-95c3-6b3ec81f1acd">

[Link to draft collection](https://editor.p5js.org/allxxv/collections/aLdaj70nW)
