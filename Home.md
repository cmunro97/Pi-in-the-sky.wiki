Welcome to the Pi-in-the-sky wiki! 

All of our documentation for our Pi in the Sky project can be found here. 

For our project, we will be launching a Raspberry Pi into the air. While it is in the air it will collect acceleration data. When it reaches the highest point of its arc an LED light will blink on.

# Planning
## Design
![](https://i.pinimg.com/originals/ef/21/97/ef21971b0db425f0712fb7a6f5e786b8.jpg)

Our basic design will be a potato gun launcher. The launcher will be made out of PVC piping. It will be ignited by hairspray and an MSR Piezo Ignitor. Our Pi will be attached to a capsule that will be put in the barrel of the gun. Our inspiration for the Pi capsule is the cylinders that move in tubes at drive-through banks. Because the impact of our capsule with the ground will likely be very strong we chose to make our capsule out of foam insulation. We thought that more brittle materials such and acrylic would likely break on impact. The foam insulation would both survive the fall and protect the Raspberry Pi.
## Materials
* Pi
* Accelerometer
* Power Hub
* Battery
* Igniter
* Nails
* 2 inch PVC pipe
* 4 to 2 PVC reducer
* 4 inch PVC pipe
* 4 inch plug
* Acrylic
* Screws and nuts
* Green insulation

## Schedule 
February 22 - Start planning and research

March 1 - Know how to make a potato gun, continue planning

March 8 - Make plan for capsule

March 15 - Create capsule parts in solid works

March 22 - Laser cut capsule and assemble

March 27 - Have capsule done

March 28 - April 7 SPRING BREAK

April 12 - Begin wiring

April 19 - Finish wiring   

April 26 - Start code

May 3 - Test code with wiring

May 10 - Finish code

May 17 - First test

May 24 - Work on documentation 

May 31 - Finish Documentation + Finish project


## Brainstorm ideas

![](http://wiki.chssigma.com/images/thumb/0/08/IMG_3470.jpg/450px-IMG_3470.jpg) 

![](http://wiki.chssigma.com/images/thumb/4/4c/IMG_3469.jpg/450px-IMG_3469.jpg)


# The Final Product 
## Design 
From start to finish, our design changed significantly. Our original design included a stand for our potato cannon. As we progressed in the project we realized that this wouldn't be practical, since it would make our potato cannon less mobile and it would be harder to load efficiently. In our final design, we hold and carry the cannon ourselves.

Initially, we were unsure about how much space our Pi and wiring would take up. We planned on making both our barrel and our chamber much larger than they ended up being. The first capsule we made had a three-inch diameter. When we purchased our cannon materials we quickly realized that Lowes doesn't sell PVC pipes that would work with that size. After realizing this we created a new capsule with a two-inch diameter. This meant that all of our wiring had to fit in an even tighter space. In past projects, we have always used a combination of soldered wires and breadboards. Since we wanted this wiring to be more compact as well as advanced, we created a PCB board that was the right size to fit snuggly into our capsule. The PCB board could easily be switched out for a breadboard, making it easy to upload new code to our pi. The PCB board turned out very well and gave a sleek look to our wiring. 

We had a second size related issue with our PVC pipes. Our plan was to use a combination of PVC pipes that we had at home and ones we would buy especially for this. The PVC pipe that came from home had a four-inch diameter and was for our chamber. When we went to assemble our project, however, we realized that the pipe had a four-inch _outer_ diameter, but the PVC pipe connectors we had bought were for pipes with a four-inch _inner_ diameter. We were able to solve this by simply purchasing a new pipe with the correct measurements, but it delayed the assembly of our cannon.

In the crafting of our capsule, our hope was to use a combination of foam board and acrylic to secure the pi. The acrylic would form the lid and there would also be acrylic inside the capsule which would hold the pi in place via screws. We ultimately abandoned this plan because we predicted that using acrylic for the capsule wouldn't provide enough cushion for the pi and might be brittle enough to break. Additionally, when we decreased the dimensions of the capsule, the amount of room left inside made using acrylic obsolete, as the space was the perfect size for the pi and there wasn't room for any extras. This would also be efficient in that it would serve to minimize the number of nuts and bolds we'd need. Our capsule ended up being made entirely out of rings of green insulation foam board. We connected the rings using hot glue. We had considered screws and tape but hot glue won out, as it didn't risk damaging the rings and it wouldn't compromise the outward appearance of the capsule. 

Our method of creating the capsule also shifted throughout the project. Our plan had been to cut out individual rings from the foam board using a laser cutter. We had never tried cutting insulation foam board with a laser cutter before, so this was uncharted territory. Before beginning, we did do some googling to ensure that cutting it wouldn't release any toxic fumes or cause any odd chemical reactions. The laser cutting method did not work as well as we hoped. We tried doing it on a variety of settings: the first one was too strong and imprecisely melted away much more foam board that was desired and the rest failed to cut more than halfway through the thick board. We decided that instead of cutting our rings with the laser cutter we would use the hot wire cutter that we had just seen for the first time in the lab. We used the shape of the partially cut rings from the laser cutter to know where to guide the wire. In all honesty, working with the hot wire cutter and perfecting our precision cutting skills with it was incredibly satisfying. After we cut our first ring we traced it with an Xacto knife so we could duplicate it. When we had to change the size of the cylinders we approached getting their shape slightly differently. We used a compass and cardstock to create the outline of the circle that we would follow. Though our first attempts at cutting circles were somewhat disastrous, the practice we gained in making them ensured that our final capsule was quite uniform. We did have to cut off and sand our capsule slightly so that it would fit into the barrel but that was expected. We attached the lid of the capsule using a singular nail so the pi could easily and quickly be added and removed from the capsule.

## Materials
Our original plan was to collect data using just the accelerometer. We ultimately decided to use both an accelerometer and a BMP 180 sensor which would tell us the pi's altitude. We added this because knowing the exact altitude would help us calculate the peak point of the pi's flight. We had also planned on using acrylic in our design as the lid to our capsule. We ended up using green insulation for the top and bottom of the capsule as well as the sides because it would be more cushioning.

These were our final materials:
* Pi
* Accelerometer
* Altimeter
* Power Hub
* Battery
* Igniter
* Purple Primer
* All Purpose Cement
* Nails
* Hair Spray (Tresemme brand)
* 2 inch PVC pipe
* 4 to 2 PVC reducer
* 4 inch PVC pipe
* 4 inch plug
* Screws
* Green insulation foam board

## Code
For this project, we took a step by step approach to writing our code which worked out quite well. The first part of the code we tackled was getting the BMP 180 sensor to work. This was fairly difficult because we had to download libraries on our pi in order to get it to be able to work. After some googling, we found [this website](https://thepihut.com/blogs/raspberry-pi-tutorials/18025084-sensors-pressure-temperature-and-altitude-with-the-bmp180) which had incredibly helpful instructions that walked us through the process. We used the simple test code for the sensor to check our wiring. When that worked, we added a while statement so that it would run repeatedly as we needed for our project.

The accelerometer code was much more straightforward because we had worked with it earlier in the year. We ran the simple test code for the accelerometer to determine whether or not our wiring was functional. We got an error the first time we did this and had a momentary panic until realizing that one of the wires had simply come unplugged from the breadboard. Once we had sorted that out, we added the necessary accelerometer code to our the code we had written for the BMP 180 sensor. We then ran that code and it successfully took both altitude and acceleration data.

In its earlier iterations, our code would run infinitely. We knew we wanted a loop, but we didn't want it to continue without ever stopping. To solve this, we added a counter so that every time the loop ran the counter would increase by 1. After the counter surpassed a certain value, the while loop would stop running. At this stage in the project, we wanted our tests to be quick and weren't concerned with gathering lots of data, as we just wanted to be certain everything was working. Because of this, we made it so the loop would stop after just 3 times. For our actual launch, we increased this value significantly.

Our next step was adding code for an LED light. Our LED light served two functions: it would alert us when our code had started to run and it would blink when our device reached its peak altitude. We wired our LED and wrote a short bit of code to make it blink. The LED did nothing at first, so we double checked our code. The code seemed to be perfectly fine so we looked at our wiring. Throughout our engineering careers, we have always had trouble remembering which leg of an LED goes to the resistor (its the long one). So when we switched the LED around we weren't very surprised that it immediately began to work. Though it's a silly mistake to make, we were happy that the issue wasn't a more serious one. Once the LED itself was working we added its code to our main code. We made it blink outside the while loop so we would know that everything is running before our pi was supposed to be collecting data. We put the code for determining the peak inside the while loop so it would happen during data collection. The pi calculates its peak by comparing its current altitude with its previous altitude. When the pi's current altitude is less than its previous, the pi knows its peak has occurred. When this happens the LED will swiftly blink on and off.

The next step in our code was to make the code run at startup so we could eventually use it outside with a battery pack. We first tried using crontab to make the code run at startup. When we did this, our code wouldn't run and it didn't give an error message so we were unsure of how to troubleshoot it. Our solution was to use a different method entirely. We used the command nano .bashrc in the terminal and then told it which file we wanted to run at boot. We rebooted our computer and this worked perfectly.

One of the last steps to our code was making it save the data it gathered into a file. With some quick googling and the help of [this website](https://www.guru99.com/reading-and-writing-files-in-python.html#2) we figured out how to make and edit files. We still weren't sure how to put our data into a file. Through trial and error, we learned that copying the print statements from our code and replacing "print" with "f.write" would work perfectly. We first tested this out regularly and then we tested it at startup. Our initial impression was that the pi didn't save the data when we ran it at startup. After testing this repeatedly and some serious hunting, we realized that our pi did save the data, it just didn't put it where we had expected. When we ran the programs regularly, the files would be saved in the same folder as the code; when we ran the programs at startup the files would be saved directly in home/pi/. However, once we figured this out, our code was good to go.

Throughout the course of this project (and the rest of the year as) we had certain difficulties with our Rasberry Pi. Since literally day one, our monitor had been blinking. It would usually do this when we were trying to do something big on our computer, but it would also blink for seemingly no reason at random times. We tried many fixes for this issue, including moving seats, switching out our HDMI cable, shifting various settings, and replacing our Raspberry Pi countless times. These measures sometimes slowed the blinking but they never actually stopped it. We had a similar issue near the end of the year where our monitor would take on an intense magenta tint. These issues never entirely stopped us from working but they were a significant nuisance which made it much more difficult to get work done. We spent a lot of time throughout the year trying to fix these issues before we decided just to work through them. Over the course of the year, we learned certain strategies for making the issues manageable. First, simply unplugging the pi all the way and then restarting it can do a lot to improve issues. Second, sitting a decent distance away from all the wires that connect to our pi can be very helpful. Otherwise, we are constantly bumping and jostling the wires which we found can exacerbate any issues we are having. 

 ![](http://wiki.chssigma.com/images/thumb/a/ac/IMG_3721.jpg/200px-IMG_3721.jpg)

    import Adafruit_BMP.BMP085 as BMP085 #this is necessary for using the BMP 180 sensor to find altitude
    import Adafruit_LSM303 #this is for the accelerometer
    import time
    import RPi.GPIO as GPIO #this is for the led

    from time import sleep

    sensor = BMP085.BMP085()
    lsm303 = Adafruit_LSM303.LSM303()

    GPIO.setwarnings(False)
    GPIO.setmode(GPIO.BCM)
    GPIO.setup(17, GPIO.OUT) 
    led = GPIO.input(17)

    GPIO.output(17, GPIO.HIGH)
    time.sleep(3)              #the led turns on for 3 seconds once the pi starts up and the code runs
    GPIO.output(17, GPIO.LOW)

    counter = 1  #this establishes a counter

    f = open("skydatafileboottest03.txt", "w+") #open a file to write our data into
    oldAlt = 0
    alt = 0
    time.sleep(60) #this delay gives us time to load the potato gun before the pi starts taking data


    while counter <= 60: #the sensors collect data when the counter is under 60, the counter increases every half second
    
        alt = sensor.read_altitude()
        if oldAlt > alt:  #when the pi has passed its peak (the old height is greater than the current height)
            GPIO.output(17, GPIO.HIGH) #blink on led light
            f.write(" Peak!") #write peak in the file
            time.sleep(.5)
            GPIO.output(17, GPIO.LOW)  
        oldAlt = alt
    
        accel, mag = lsm303.read()
        accel_x, accel_y, accel_z = accel
        mag_x, mag_y, mag_z = mag
    
        accel_x/= 100
        accel_y/= 100
        accel_z/= 100
    
        f.write(' Altitude = {0:0.2f} m, '.format(sensor.read_altitude())) #write the altitude data into a file
        f.write('Accel X={0}, Accel Y={1}, Accel Z={2}, Mag X={3}, Mag Y={4}, Mag Z={5}'.format(accel_x, accel_y, accel_z, mag_x, mag_y, mag_z)) #write the acceleration data into a file

        #print('Accel X={0}, Accel Y={1}, Accel Z={2}, Mag X={3}, Mag Y={4}, Mag Z={5}'.format(
         #accel_x, accel_y, accel_z, mag_x, mag_y, mag_z))    
        #print('Temp = {0:0.2f} *C'.format(sensor.read_temperature()))
        #print('Pressure = {0:0.2f} Pa'.format(sensor.read_pressure()))
        #print('Altitude = {0:0.2f} m'.format(sensor.read_altitude()))
        #print('Sealevel Pressure = {0:0.2f} Pa'.format(sensor.read_sealevel_pressure()))


        counter = counter + 1 # add one to the counter after the loop
        time.sleep(.5) #delay half a second

    f.close() #close the file
## Photos
Here are the photos of our project!

![](http://wiki.chssigma.com/images/thumb/d/d1/IMG_3718.jpg/200px-IMG_3718.jpg)
![](http://wiki.chssigma.com/images/thumb/1/19/IMG_3715.jpg/200px-IMG_3715.jpg)
![](http://wiki.chssigma.com/images/thumb/2/22/IMG_3708.jpg/200px-IMG_3708.jpg)
![](http://wiki.chssigma.com/images/thumb/6/69/IMG_3709.jpg/200px-IMG_3709.jpg)
![](http://wiki.chssigma.com/images/thumb/d/dc/IMG_3711.jpg/200px-IMG_3711.jpg)
![](http://wiki.chssigma.com/images/thumb/1/11/IMG_3710.jpg/200px-IMG_3710.jpg)
![](http://wiki.chssigma.com/images/thumb/a/aa/IMG_3689.jpg/200px-IMG_3689.jpg)
![](http://wiki.chssigma.com/images/thumb/4/4f/IMG_3688.jpg/200px-IMG_3688.jpg)
![](http://wiki.chssigma.com/images/thumb/2/20/IMG_3700.jpg/200px-IMG_3700.jpg)
![](http://wiki.chssigma.com/images/thumb/b/b7/IMG_3703.jpg/200px-IMG_3703.jpg)
![](http://wiki.chssigma.com/images/thumb/5/55/IMG_3686.jpg/200px-IMG_3686.jpg)
![](http://wiki.chssigma.com/images/thumb/1/1f/IMG_3704.jpg/200px-IMG_3704.jpg)
![](http://wiki.chssigma.com/images/thumb/3/30/IMG_3699.jpg/200px-IMG_3699.jpg)
![](http://wiki.chssigma.com/images/thumb/4/4e/IMG_3695.jpg/200px-IMG_3695.jpg)
![](http://wiki.chssigma.com/images/thumb/0/0b/IMG_3693.jpg/200px-IMG_3693.jpg)
![](http://wiki.chssigma.com/images/thumb/c/c4/IMG_3692.jpg/200px-IMG_3692.jpg)
![](http://wiki.chssigma.com/images/thumb/1/17/IMG_3691.jpg/200px-IMG_3691.jpg)
![](http://wiki.chssigma.com/images/thumb/0/0c/IMG_3706.jpg/200px-IMG_3706.jpg)

## Launching!

![](http://wiki.chssigma.com/images/thumb/d/d6/IMG_373447.jpg/350px-IMG_373447.jpg)

Launching our potato gun led to lots of lessons learned. We first tested out our potato gun with a solid cylinder made from the same green foam board as our actual capsule. Our first attempt at a launch failed, as did our second and third. After googling "potato gun troubleshooting" we found out that a lot goes into having a successful launch. There needs to be the right amount of oxygen in the chamber as well as the right amount of fuel and the ignitor needs to be working. We likely hadn't sprayed enough hairspray for our first test; before our second test, our ignitor had detached from its screws. We soldered the ignitor to the screws so it would stay put and added more hairspray for the next test. It still didn't work, so for our fourth try, at the suggestion of someone on an internet forum, we blew into the chamber right after spraying the fuel. This time our cannon successfully launched and we learned that potato cannons make a ridiculously loud noise upon firing. We tested the cannon roughly 10 more times before our final launch (though we now used ear protection). However, our cannon still wasn't firing with perfect consistency. We figured out exactly why as we attempted our final launch. For our previous tests, we had been only lightly shaking the hairspray before using it, and sometimes we didn't shake it at all. It turned out that the magic formula for a working potato cannon was an intense shake of the hairspray canister for at least 3 seconds and then immediately spraying it into the canister for 5 seconds.

[Data](https://github.com/cmunro97/Engineering_4_Notebook/blob/master/Python/skydatafileboottest03.txt)

Below is a link to the video of our final launch (thanks to Dr. Shields for filming) !!

[https://www.youtube.com/watch?v=NE0X5QpCsr8](https://www.youtube.com/watch?v=NE0X5QpCsr8)


