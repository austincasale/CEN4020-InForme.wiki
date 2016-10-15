# **Background**

## **How It Works**

The android app will provide a GUI for the user to browse summarized articles or to request a summary of an article via URL. This URL request will be sent to the backend. The server will reply with the article summary, which the app will then display. To display the articles it will pull from the previously summarized articles on Firebase.

## **Connecting App to Servers**

The android app has to be able to send requests to the back end server or pull from Firebase. This means the app needs to connect with both.

# **GUI**

## **Layout**

[This is the current layout we have decided on.](http://i.imgur.com/aIuHqAF.png) We will be working towards this layout but first will start with a more basic screen where the user will enter a URL and the app will request that URL from the server.

