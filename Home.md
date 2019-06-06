Welcome to the Pi-in-the-sky wiki!

For our project, we will be launching a Raspberry Pi into the air. While it is in the air it will collect acceleration data. When it reaches the highest point of its arc an led light will blink on.

# Planning
## Design
![](https://i.pinimg.com/originals/ef/21/97/ef21971b0db425f0712fb7a6f5e786b8.jpg)

Our basic design will be a potato gun launcher. The launcher will be made out of PVC piping. It will be ignited by hairspray and an MSR Piezo Ignitor. Our Pi will be attached to a capsule that will be put in the barrel of the gun. Our inspiration for the Pi capsule is the cylinders that move in tubes at drive through banks. Because the impact of our capsule with the ground will likely be very strong we chose to make our capsule out of foam insulation. We thought that more brittle materials such and acrylic would likely break on impact. The foam insulation would both survive the fall and protect the Raspberry Pi.
## Materials
-Pi

-Accelerometer

-Power Hub

-Battery

-Igniter

-Nails

-2 inch PVC pipe

-4 to 2 PVC reducer

-4 inch PVC pipe

-4 inch plug

-Acrylic

-Screws and nuts

-Green insulation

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

May 24 - Start documentation 

May 31 - Finish Documentation Finish project


## Brainstorm ideas

![](http://wiki.chssigma.com/images/thumb/0/08/IMG_3470.jpg/450px-IMG_3470.jpg) 

![](http://wiki.chssigma.com/images/thumb/4/4c/IMG_3469.jpg/450px-IMG_3469.jpg)


# The Final Product 
## Design 

## Materials

## Code

    import Adafruit_BMP.BMP085 as BMP085
    import Adafruit_LSM303
    import time
    import RPi.GPIO as GPIO

    from time import sleep

    sensor = BMP085.BMP085()
    lsm303 = Adafruit_LSM303.LSM303()

    GPIO.setwarnings(False)
    GPIO.setmode(GPIO.BCM)
    GPIO.setup(17, GPIO.OUT)
    led = GPIO.input(17)

    GPIO.output(17, GPIO.HIGH)
    time.sleep(3)
    GPIO.output(17, GPIO.LOW)

    counter = 1

    f = open("skydatafilefinal.txt", "w+")
    oldAlt = 0
    alt = 0
    time.sleep(60) 


    while counter <= 60: #120
    
        alt = sensor.read_altitude()
        if oldAlt > alt:
            GPIO.output(17, GPIO.HIGH)
            f.write(" Peak!")
            time.sleep(.35)
            GPIO.output(17, GPIO.LOW)
        oldAlt = alt
    
        accel, mag = lsm303.read()
        accel_x, accel_y, accel_z = accel
        mag_x, mag_y, mag_z = mag
    
        accel_x/= 100
        accel_y/= 100
        accel_z/= 100
    
        f.write(' Altitude = {0:0.2f} m, '.format(sensor.read_altitude()))
        f.write('Accel X={0}, Accel Y={1}, Accel Z={2}, Mag X={3}, Mag Y={4}, Mag Z={5}'.format(accel_x, accel_y, accel_z, mag_x, mag_y, mag_z))

        #print('Accel X={0}, Accel Y={1}, Accel Z={2}, Mag X={3}, Mag Y={4}, Mag Z={5}'.format(
         #accel_x, accel_y, accel_z, mag_x, mag_y, mag_z))    
        #print('Temp = {0:0.2f} *C'.format(sensor.read_temperature()))
        #print('Pressure = {0:0.2f} Pa'.format(sensor.read_pressure()))
        #print('Altitude = {0:0.2f} m'.format(sensor.read_altitude()))
        #print('Sealevel Pressure = {0:0.2f} Pa'.format(sensor.read_sealevel_pressure()))


        counter = counter + 1
        time.sleep(.5) #

    f.close()
## Photos

## Data
