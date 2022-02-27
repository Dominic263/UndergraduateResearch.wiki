
The application is made completely in Unity. The main features of the app are; an MQTT client which allows for bi-directional communication between the the app and the broker. The Unity client listens for changes on a Light Sensor Reading Topic and posts them so that the user of the app can see them. The client also publishes motor position readings to the broker so that they can be sent to the microcontroller which in turn causes the servo attached to it to move with the appropriate angle (for more, see the mqtt communication diagram). 


Accessibility: 

This app will be available on iOS once build s complete and then later on it will also be available on Android. Since more and more people are getting access to mobile phones, this make this smart motor project accessible to any learner with access to any computer with a camera. 

The code and assets for the unity side of the project can be found on the <> Code side of this repository