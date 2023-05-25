Welcome to the Introduction-to-Internet-of-Things-team-5 wiki!

# Week 11 <05.11 - 05.17>
***
## Main Topic
    * Indoor Localization using WiFi fingerprinting and random forest algorithm
    * Navigation using Imu sensor and dijkstra algorithm
## Task
### 1. Admin App: 윤해민, 김진표
    * Get a strength of APs in a current location
    * Set Database for inserting data including location, strength of AP
        * For a high quality of data, pre-processing is needed
        * Data Augmentation will be used for pre-processing

### 2. User App: 이종서, 서은수, 변상연
    * Get a strength of APs in a current location
    * The strength of Ap received from the current position is passed to the DB using API. 
    * The server calculates the position by comparing the received value with the value in the DB.
        * The method of calculating the current position will use random forest, one of machine learning.
    * Converting the indoor map of the Ai building to the pixel coordinate system for the navigation
    * Based on the pixel coordinate system, the route from the starting point to the destination is created using the Dijkstra algorithm.
    * Calculate rotation and movement distance in real time using imu data while following the path

## Schedule
### Week 11
    Search references 
    Scheduling
    Divide tasks and assign to team members

### Week 12
    Admin: Set database, accumulate the data obtained by walking around the building in DB.
    User: Make a navigation
### Week 13
    User: Random forest algorithm, data preprocessing
### Week 14 ~
    Prepare for final presentation

# Member List
### 윤해민 (Team Leader)
### 김진표
### 이종서
### 서은수
### 변상연