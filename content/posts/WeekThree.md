+++
date = '2026-12-16T14:16:28-05:00'
draft = false
title = 'Sophomore Week 12/14/26 to 12/18/26'
featuredImage = "/img/Week-Three/UpdatedBreadBoard.png"
featuredImagePreview = "/img/Week-Three/UpdatedBreadBoard.png"
+++


## Overview


During this week, I was able to do quite a lot to my lightbox project. There were many ups and downs during this process that made me question how to fix my board and learning moments. Overall I was able to make quick progress to finishing my breadboard version of my lightbox. This blog post has been split into four parts for easy reading. Down below you will learn about the process of my PCB Design, Colors and lights, Minor Updates to the Hugo Guide, and my sidequest.


## PCB Process


In Fusion, I was able to get my library setup with most of the parts I need for my LightBox. I had some issues with this part as some components were not easy to find. This caused me to turn on many other libraries in order to find the right components. The PCB has most of the components inside but overall it's not ready to mill and still needs some organization to the parts. I also started the wiring to start adding to the PCB. I had some issues with getting the right footprint to show up but overall I was able to fix that quickly by deleting the other footprints.


<img src="/img/Week-Three/Library.png" alt="Library" width="250" height="250">
<img src="/img/Week-Three/Wiring.png" alt="Wiring" width="500" height="500">


## Coding Colors


Coding progress this week was very interesting. When I was coding the Daisy Bell music to also light colors I encountered a problem. I was wondering why my digital pin was mapping out to pin 15 but playing on pin 24. I figured out that not all pins on the ATMega328p are digital pins. Instead, my music was playing out of analog pin one. This is not supposed to happen as analog and digital are two different things. An image is located down below.


<img src="/img/Week-Three/ProjectBreadBoardErrors.png" alt="Error" width="800" height="600">


So some updates had to be added to my code in order to have it play on a reasonable digital pin. In my updated code I ended up using pin 9. Next, I added the NeoPixel light bar in order to simulate the actual lightstrip that I will use in my actual light box project. I wanted each LED to show a different color, and as my logo resembles a lotus, I ended up using the colors pink, green, and yellow. Down below is my updated breadboard and updated code. As you can tell, I have moved the short wire to a new part of my breadboard as it's an actual digital pin.
<img src="/img/Week-Three/UpdatedBreadBoard.png" alt="Library" width="800" height="600">
<img src="/img/Week-Three/CodeUpdate.png" alt="Library" width="500" height="500">


## Updates to Hugo Guide


In my Hugo guide, I noticed I left out some key information such as how to add images into the site and HTML code. I started writing more steps for the Hugo guide and added some ASCII code to help visualize the filetree system. I plan on adding a Linux/Mac version of the guide for people who bring in their own laptops into the shop or use Linux as their operating system. Overall, Hugo is very good for people who like to own their files and want more customization.


![BetaModel](/img/Week-Three/UpdatedHugo.png)


## Sidequest: Fixing the Starters Prototype PCB


A starter prototype PCB is a PCB you make before being allowed to make your lightbox PCB or other PCB's. When I made mine, none of the components worked. The button would not turn on the LED but power was going into the circuit. I then decided to replace every single part of the PCB in order to hopefully fix the broken circuit. Safe to say, that was not the issue and instead it's most likely the PCB itself, Will be checking in later weeks for why the PCB isn't working. Here is a photo of the Prototype PCB.


![ProtoPCB](/img/Week-Three/ProtoPCB.png)



