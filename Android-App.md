# **How It Works**

The android app will provide a GUI for the user to browse summarized articles or to request a summary of an article via URL. This URL request will be sent to the backend. The server will reply with the article summary, which the app will then display. To display the articles it will pull from the previously summarized articles on Firebase.

# **Background**

## **Connecting App to Servers**

The android app has to be able to send requests to the back end server or pull from Firebase. This means the app needs to connect with Firebase and has to be able to make requests to the back end server.

# **GUI**

## **Layout**

[This is the current layout we have decided on.](http://i.imgur.com/aIuHqAF.png)

### Final (?) Layout

![](http://puu.sh/syBhe/927f86eba5.png)


#CHANGES: 11/20 - 9 days left until project due.

Requests will be sent via HTTP POST request to informe.fyi:5000 (?).There are possibly two types of POST requests that will make use of the backend's functionality. The first kind of POST request will send a URL of an article to be summarized and will receive a summary. The second type of POST request would activate the function on the backend that queries the firebase. The retrieved data will be the information about previous articles the user has requested a summary for.

Users will be able to login by using their phone number or e-mail. This will be done with Facebook's Account Kit. This is being chosen because it seems like the simplest type of login to implement. It is password-less and the sdk does most of the work.

