# WVU-P Social
#### Social Media concept
##### Design Document


**Jeremi Swann**

CS 320 - Object-oriented Design

West Virginia University at Parkersburg

***

# TABLE OF CONTENTS
## 1.   GENERAL INFORMATION
#### 1.1   Purpose
#### 1.2   Scope

## 2.    FUNCTIONAL REQUIREMENTS
#### 2.1   Summary of Functions
#### 2.2   Functional Requirements 	
#### 2.3   Diagrams

***

# GENERAL INFORMATION
## 1.1. Purpose
This is a social media concept app for WVU-P to promote better grades.

***

# FUNCTIONAL REQUIREMENTS
#### 2.1 Summary of Functions
The social media platforms primary function is to:
* Register / Log In
* Profiles
    * Photo
    * Bio
    * Education
    * Job History
    * Post: Share Information
* Follow/Unfollow Users
* News Feed
* Messaging
* Search Users

***

## 2.2	Functional Requirements 
To accomplish the above functions, the social media platform will need to have the following functionality:

### 1. **Registration / Login**
    1.1 Registration 
        1.1.1 The user is required to have an email and password
            1.1.1.1 The users email will be their wvup.edu email issued by the school   
            1.1.1.2 The user will supply a password upon registering 
    1.2 Login
        1.2.1 Users will need a secure way to log in and out.  
            1.2.1.1 The user will enter their email followed by their password to log in
            1.2.1.2 The user’s password must be hashed when stored
            1.2.1.3 The user needs the ability to log out of the site once logging in. 
        1.2.2 Change Password
            1.2.2.1 The new password can’t be one of the last three used
            1.2.2.2 The user will need to enter their old password, then the new one twice to confirm changing it
### 2. **User Profiles**
    2.1 Name
        2.1.1 Show Name
        2.1.2 Edit Name
    2.2 Photo
        2.2.1 Upload photo
        2.2.2 Display photo
    2.2 Following Count
    2.3 Followers Count
    2.4 Bio
        2.4.1 Show Bio
        2.4.2 Edit Bio with HTML using ckEditor
    2.5 Education
        2.5.1 Show Education
        2.5.2 Edit Education with HTML using ckEditor
    2.6 Job Experience
        2.6.1 Show Experience
        2.6.2 Edit Experience with HTML using ckEditor    
    2.7 Post: Share information
        2.7.1 The user needs the ability to create a post 
            2.7.1.1 Post require at least one character
            2.7.1.2 Post can’t be above 5120 characters
        2.7.2 Post needs to be viewable by friends
### 3. **Follow / Unfollow Users**
    3.1 Follow / Unfollow mechanism
        3.1.1 If User A is not following User B, User A may follow User B.
        3.1.2  If User A is following User B, User A may unfollow User B
    3.2 Follower/Following List
        3.2.1 List of Users who User A is following.
        3.2.2 List of Users who follow User A (followers).
        3.2.3 If User A looks at User B’s follower/following list (Which is a list of User C), and User A is not following User C, then User A will be presented with the option to follow User C.
            3.2.3.1 If User A is following User C, User A may unfollow User C through User B’s follower/following list.
### 4. **News Feed**
    4.1 Show posts from users the user is following
### 5. **Messaging**
    5.1 Compose message to send to another user
    5.2 Receive message from sender
    5.3 Reply to message
### 6. **Search users**
    6.1 Search box must be in a convenient location on the page.
    6.2 Search for names and similar names.
    6.3 Results List
        6.3.1 Names must link to user’s profile.
        6.3.2 Follow or unfollow button for each name.

***

## 2.3	Diagrams

### UML Diagram
![UML Design](https://raw.githubusercontent.com/jeremii/CS320/f11160643ede694732d3f0e2d6e5906082e947d9/Design/UML%20diagram.png)
