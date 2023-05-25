Welcome to the Introduction-to-Internet-of-Things-team-5 wiki!

# Week 11 <05.11 - 05.17>
***
## Task
### 1. Admin App
    * Get a strength of APs in a current location
    * Set Database for inserting data including location, strength of AP
        * For a high quality of data, pre-processing is needed
        * Data Augmentation will be used for pre-processing

### 2. User App
    * Get a strength of APs in a current location
    * 현재 위치에서 받은 AP들의 세기와 db에 있는 값을 비교하여 현재 위치를 추정
        * 머신러닝중 한 기법인 랜덤 포레스트 사용예정
    * 네비게이션 기능을 위해 ai 공학관 실내 평면도를 픽셀좌표계료 변환 과정 수행
    * 픽셀좌표계 기반으로 출발지에서 목적지까지의 경로를 Dijkstra 알고리즘을 사용해서 생성
    * 경로를 추종하면서 imu 데이터를 이용해서 회전, 이동거리를 실시간으로 계산


# Member List
### 윤해민 (Team Leader)
### 김진표
### 이종서
### 서은수
### 변상연