Welcome to the AndBot-Product-Requirements-and-Draft-Design wiki!
# Introduction
Based on PM's defined feature list and user scenarios, this document will try to come up a rough system design to answer "What it takes" in high-level.  
Any alternative solutions will be welcome and appreciated.
 
# User Scenarios
Those user scenarios are provided by PM. 
Be aware that those scenarios are not die hard. They are just give us some hints so that we can think more about what the robot can do for us. They are separated into three categories: Home Care, Home Education & Entertainment and Home Surveillance.

## Home Care
### Clock Alarm for morning call or take medicine
* Preset scheduled alarm via tablet
* When alarmed as scheduled, the robot must move to close to the user and begin to render the notification.
* The notification can be in speech or in video on tablet. 

### Baby monitor or Babysitter
* Preset by user
* When baby cries detected, the robot must move to close to the baby and play baby sounds or stories

### In-Door exercise
* User initiate the program
* The robot begins to bring everybody together to singing and dancing
* With arms movement, head and wheels rotation. 

### Pet feeding
* Preset the location of dog food
* Based on schedule, the robot must move to take the dog food onto the bow.

## Home Education & Entertainment
### Learning
* Based on schedule or real-time trigger, the robot closes to the specified user to launch specified app.
* Those apps can be math teaching, spelling teaching, language teaching ...etc

### Play Game (Statues, also called "Red light, green light") with kids
* Players are put together and trigger the robot to play the game
* The robot as the "Curator" and stands at the end of a field. Other players stand at another end of the field.
* The Curator turns back to the field, and other players tried to race to across and tag the Curator.
* Whenever the Curator turn around, the players must freeze in position and hold.
* The robot begins to detect the player movement
* If a player is caught moving, the player got lose.

### Karaoke Party
* Players are put together.
* With speech, players can request (based on keyword) the robot to play music video.
* Players sing together.

## Home Surveillance
### Remote Video Surveillance
* User can remotely access the robot to watch the video of the camera of the robot.
* Remote control (Forward/Backward/Left/Right/HeadTurnLeft/HeadTurnRight...etc) the movement of the robot

### Temperature Alarm
* User preset alarm threshold
* When the robot detected the temperature greater than the threshold, it must trigger loud alarm speaker.

### Gas Alarm
* Based on preset threshold, including the nature gas and carbon monoxide
* When the robot detected the gas concentration greater than the threshold, it must trigger loud alarm speaker.

### Flame Alarm
* Based on preset threshold
* When the robot detected flame, it must trigger loud alarm speaker. 

# System Architecture
Here is the proposed system architecture: 
All the intelligent modules will be on tablet or on ROS board.

![](https://docs.google.com/drawings/d/1OLJy2XtJEqDVM9ngFmSA43X3o70QNqNm0j4HAXmmKoQ/pub?w=1514&h=1336)

[Proposed Architecture](https://docs.google.com/drawings/d/1OLJy2XtJEqDVM9ngFmSA43X3o70QNqNm0j4HAXmmKoQ/edit?usp=sharing)

# Technical Solutions in Modules
To achieve above user scenarios, the following modules needs to be implemented.  
All the modules MAY be executed on tablet or on another microprocessor board.  
We MAY also find some 3rd-party implementations in ROS world.  

## Remotely Auto-Upgrade 
* Remotely auto-upgrade software on Tablet
* Remotely auto-upgrade software on ROS board
* Remotely auto-upgrade firmware on Arduino boards
* Each robot will be assigned an unique "robotId"
* Upgrade by specified "robotId"

## Control by Mobile App
* Android mobile app
* iOS mobile app
* Control base movement
* Control arms movement
* We need provide ROS API and Denis's team will develop apps
 
## Telepresence and Teleop
* This is for remote participation scenario. 
* We can leverage "webrtc" technology to establish P2P video calls, which can penetrate most NATs/Firewalls.
 * Refer to: http://www.webrtc.org/native-code/android
* We can leverage some open public ICE servers so that there will be only limited server cost
* Need come up our signaling server, which can use websocket + NodeJS server
 * (KKuei: I've done all of these before, plz check https://www.youtube.com/watch?v=oUA1jU1VvC0) 


## Navigation & Obstacle Avoidance
* The robot will be requested by any reason (scheduled notifications, real-time called by beacon ...etc) to move to specified goal and heading.
* The robot should be able to plan a path (based on scanned map) to move.
* While it encountered any unexpected obstacle, it should be able to generate new route and keeping move.
 * so-called "Obstacles-Avoidance"
* Known algorithms: Dijkstra, A*, D*, RRT ...etc
* We will leverage ROS navigation stack,
 * Refer to: http://wiki.ros.org/navigation


## SLAM Module
* SLAM stands for "Simultaneous Localization and Mapping"
* The robot must be able to construct and update a map on an unknown environment while simultaneously keeping track its location.
* Must integrate with some sensors including:
 * LiDAR (the most important one)
 * Electronic compass
 * RGB-D sensors (ex. Kinect or XtionPro Live ...etc)
* We will leverage ROS gmapping module
 * http://wiki.ros.org/gmapping?distro=indigo

## Speech Interactions Module
* This is something like "Siri" or "Okay, Google". We should make a "Okay, Andbot".
* We can leverage several Android's services
 * https://developer.android.com/reference/android/service/voice/VoiceInteractionService.html
 * http://developer.android.com/reference/android/speech/SpeechRecognizer.html
* Full speech conversation is too difficult. Instead, we can do only retrieve commands by keywords 
* If necessary, the robot should respond with speech, e.g., "Yes, master".
 * We can leverage Android's TextToSpeech service 
 * Refer to: http://developer.android.com/reference/android/speech/tts/TextToSpeech.html


## Computer Vision and Object Recognition
* The robot should be able to recognized "who" so that it can try to close to the "right" person.
* We can leverage OpenCV template matching by preset face images
 * Refer to: http://docs.opencv.org/doc/tutorials/imgproc/histograms/template_matching/template_matching.html
* The robot also must be able to recognize several specific objects, e.g., cups, bowls, door knob ...etc
* Must be able to measure relative positions between the object and the robot.

## Arms Manipulation
* As above, once we know the relative positions, we can have wheels to move to close to the object or person.
* Then we can leverage the inverse kinematics technology to have the robot arms and grasp to rotated to desired angles to get the object.
* Even more, the robot can carry the object and put it to somewhere destinated. 
* We will leverage ROS MoveIt,  http://moveit.ros.org/





# Implementation Priorities (draft)
* Remotely Auto Upgrade
* Control by Mobile App
* Telepresence & Teleop
* Navigation & Obstacles Avoidance  
* SLAM 
* Computer Vision & Object Recognition
* Speech Interaction
* Arms Manipulation


# References
* SLAM
 * http://en.wikipedia.org/wiki/Simultaneous_localization_and_mapping
 * http://wiki.ros.org/robotino_navigation/Tutorials/Mapping%20with%20Robotino
* Path Planning 
 * http://en.wikipedia.org/wiki/Mobile_robot_navigation
 * http://wiki.ros.org/navigation
* LiDAR
 * https://www.sparkfun.com/products/13167
* Object Recognition
 * http://docs.opencv.org/doc/tutorials/imgproc/histograms/template_matching/template_matching.html
 * http://docs.opencv.org/doc/tutorials/objdetect/table_of_content_objdetect/table_of_content_objdetect.html
* Inverse Kinematics
 * http://en.wikipedia.org/wiki/Inverse_kinematics
* Speech Interactions 
 * https://developer.android.com/reference/android/service/voice/VoiceInteractionService.html
 * http://developer.android.com/reference/android/speech/SpeechRecognizer.html
* Webrtc
 * http://www.webrtc.org/native-code/android
