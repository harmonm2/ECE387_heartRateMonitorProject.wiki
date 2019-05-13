

Watch a demo of our project [![Watch the video](https://i.ytimg.com/vi/Z0X2FyRl-9s/maxresdefault.jpg)](https://www.youtube.com/watch?v=tTuk3QYEqwM).

# Pulse Sensor Application to Sense Heart Rate, Heart Attack, and Change Treadmill Pace to Meet a Selected Activity Mode
Morgan Harmon and Ruoyu Xu
<p>
2019
<\p>

###### Aims

Our aims for this project were to:
 - Create a wearable device that tracks heart rate.
 - Use an acquired heart rate to change the motor of a treadmill to stay in one of five defined fitness levels. 
 - Determine if a heart attack is occurring and contact authorities to help.

###### Abstract
<p>
Our project involves having a heart rate monitor controlled by a basic servo motor to determine a fitness activity mode. The basic servo motor is used to prototype the treadmill motor. The five defined activity modes are Moderate Activity, Weight Control, Aerobic, Anaerobic, and VO2 Max. Based on the user chosen activity mode, the motor will increase or decrease speed to stay within the desired fitness mode. Using Bluetooth to connect a mobile application our team designed with the Arduino module, a different activity mode can be set corresponding to a certain heart rate range.
<\p>

###### Main 
<p>
The current trends of wearable devices and connected devices lead our team to consider the possible interaction between a fitness tracking watch with a treadmill. As of 2019, there are no readily available commercial products that merge the functionality of smart wearable and a treadmill. Some wearable devices such as the Fitbit allow for body weight exercises without the use of any additional equipment. The ability to control a treadmill based on heart rate would allow a user to run without worrying about changing the speed of the treadmill to their personal fitness abilities. The uses of this project then could then help people in their fitness goals.
<\p>
<p>
    The origin of the idea for a wearable device that controls treadmill speed came through a personal desire for the device. When relating the problems in the gym space to a project of interest, one team member found problems she had noticed within the space that related. Thus, we began to develop our project. 
<\p>
<p>
There were several problems our team had to work through. The main challenges our team faced were interfacing an Android phone with the Arduino through the HC-05 Bluetooth module and acquiring an accurate heart rate reading. Since the Bluetooth module was unfamiliar to our team, we spent a few hours determine how to link the communication rates between the Bluetooth module and Arduino and determining the protocols for beginning a Bluetooth connection. Secondly, our team ordered parts in advance to cut the costs of the overall project. This meant acquiring parts from places such as Banggood and Alibaba. We had success using the acquired Bluetooth module. However, the output from the heart rate sensor would give sporadic results. Our team tried several troubleshooting techniques. We first read out the raw waveform data to the serial monitor. This showed viable results, but the conversion to beats per minute resulted in zero beats per minute. We then decided to look at open source code provided online. This still leads to sporadic heart rate results. Our team concluded a secondary heart rate monitor was needed. Once the new heart rate sensor was acquired, accurate readings were printed to the serial monitor.
</p>
<p>
To ensure the correctness of our model, our team created multiple miniature modules in Arduino to individually test the functionality of the Bluetooth module, heart rate sensor, and motor. The development of the application was tested by setting up a series of different colored LEDs on a breadboard.  The various LEDs were lit when a different activity mode was selected on the mobile application. This allowed our team to determine the transfer of data from the application. To test the Arduino data relay to the application the activity mode was displayed on the application.
<\p>
<p>
On the market today are a multitude of wearable devices with features such as heart rate detection. A large portion of these wearable devices are being marketed for fitness. These devices simply read and relay the heart rate reading, this provides only a single usage of the embedded heart rate sensor. Our team was interested in giving additional functionality to the heart rate sensor during the exercise. Our research correlates an individual’s heart rate to an activity level.
<\p>
<p>
    Our goal is to build a simple treadmill which can automatically change the speed depending on a user’s heart rate. A user can use a phone app to choose the desired exercise mode, each exercise mode relates to different heart rate. When the user’s heart rate is lower than the desired heart rate level, the treadmill will speed up. Else if the heart rate is higher than the level, the treadmill will slow down. To approach the purpose, we decided to build the device base on an Arduino module and mobile application. For the mobile app, our decision was to build our own application to on the mobile which can modify the desired heart rate level. For the Arduino, the pulse sensor and a motor should be controlled and do activities.
<\p>

The modules which are used show below:
Pulse sensor (SN-11574)
Servo motor
Arduino Uno
Bluetooth module (HC-05)
LEDs

<p>
A Bluetooth module is used to connect the Arduino module with the mobile app. When the Bluetooth connection to the mobile, five different exercise mode can be chosen, moderate activity, weight control, aerobic, anaerobic, and VO2 max. Each heart rate level has a range of 20 bpm from 100 to 200. Also, there are five different colors of LEDs as indicators to notify the user which mode is chosen. The pulse sensor is able to bound on the user’s finger and since the user’s current heart rate and the Arduino will modify the speed of the motor depends on the user’s current heart rate.
<\p>
<p>
During the project, there are some problems we solved. For instance, we have replaced a heart rate sensor. The initial one is cheap, which is around 2 dollars, and we noticed the heart rate can only we detected by tapping the sensor. This result could not make us satisfied cause it is impossible to get the correct heart rate with tapping. Thus we replaced the sensor to a better one which is around 25 dollars and it works very well that when a user’s finger touches the sensor, it will keep reading the pulse signal.
<\p>
<p>
By our test, the heart rate sensor can accurately display the user’s current heart rate and the motor is able to do reflection with different heart rate. Since the device we designed is assumed to be set on a treadmill and it only works when the user stands on it. The work distance of the Bluetooth module did not be tested but it performs well in a short distance.
<\p>

###### Conclusion
<p>
In conclusion, our team developed an adequate prototype to promote further exploration into this topic. The idea proved viable to create and could help people with ease of use of a treadmill during exercise. Although our team began development on sensing a heart attack, we could not finish and incorporate the feature into the project. In the future, our team hopes to use the heart rate data collected by the pulse sensor, to sense if a user is having a heart attack during exercise and call authorities. The mobile application can call 911 for help when a heart attack occurs.
<\p>