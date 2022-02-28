![Screen Shot 2022-02-28 at 6 26 53 AM](https://user-images.githubusercontent.com/59946287/155975799-f0dbab46-dab7-4c27-9ebe-1786d10557d4.png)
The application is made completely in Unity. The main feature of the app an MQTT client which allows for bi-directional communication between the the app and the broker. The Unity client listens for changes on a 'Light Sensor Reading' Topic and posts them so that the user of the app can see them. The client also publishes motor position readings to the broker so that they can be sent to the microcontroller which in turn causes the servo attached to it to move with the appropriate angle (for more, see the mqtt communication diagram). 

In addition to this Unity Client, there are various data analysis algorithms written in distict scripts to calculate the running mode data  from the training/experimental data collected during the app's life cycle. The default training forumula's used in the first version of the app is a Linear regression model which is calculated from the data gathered during training mode. The plots obtained from Light Readings and Motor positions are translated into coordinate on a graph which shows up in the augmented reality interface. Once the app is in run mode, the user can still check the current motor vs light readings using the AR interface but at this point since the utility of the application is to train the smart motor, what remains is just data visulization and storage of training data within the app. 


Accessibility: 

This app will be available on iOS once build s complete and then later on it will also be available on Android. Since more and more people are getting access to mobile phones, this make this smart motor project accessible to any learner with access to any computer with a camera. 

The code and assets for the unity side of the project can be found on the <> Code side of this repository
