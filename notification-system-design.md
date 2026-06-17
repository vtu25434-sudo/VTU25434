# Notification System Design

## Stage 1:

## As per the question have been asked for display notifications what we have been using as endpoints such as get, send, delete etc..

## Get:
Endpoint: GET /notifications
For retrive all notifications for the users.


Request:
{
    "userID" : "123"
}

Response:
{
    "notificationID": [
      {
        "notificationId": "1,
        "category": "Event",
        "text": "Exam on Friday",
        "time": "2026-06-19",
        "isRead": false
      }
    ]
}

## Send
Endpoint: POST /notifications
Used for Sending notifications for the users.

Request:
{
    "userID": "123",
    "category": "Placement",
    "text": "You are selected for these opportunity."
}

## Delete
Endpoint: DELETE /notifications/{id}
Used for removing the notification for the users.

Response:
{
    "message": "Notification deleted successfully."
}

## Real-time:
For real-time mechanism we use websockets where we can't refresh page and automatically we can send notifications.


## Stage 2:

I will choose MySQL database because i have experience on using it . so, practiced one is best.

Fields:
notificationID
userID
category
text
time
isRead

when the data increased then the process and performance is slow

By using pagination we can limit the record for the page and by removing the duplicate records from the table.

