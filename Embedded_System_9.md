# DHT11 - 라즈베리파이 4 + Node-RED + DB + USB 카메라 실습

## 1. 프로젝트의 주요 구성 요소

- 라즈베리파이 4: 시스템의 중앙 제어 장치.
- DHT11 센서: 온도 및 습도 데이터를 수집.
- Node-RED: 흐름 기반 프로그래밍 도구로, 센서 데이터의 수집 및 전송을 담당.
- 데이터베이스: 환경 데이터의 저장 및 관리.
- USB 카메라: 주기적으로 또는 특정 조건에 따라 이미지 캡처.

![image](https://github.com/user-attachments/assets/43e759b9-160b-4a61-975e-29319ddb8bf6)

## 2. 패키지 설치 
![스크린샷 2024-11-05 214121](https://github.com/user-attachments/assets/2df50270-677d-41f2-8586-0e7e92b1c6e4)

## 3. 카메라 테스트이미지
![스크린샷 2024-11-05 214817](https://github.com/user-attachments/assets/9ccda216-be3b-4a28-a138-dedb34dd41d9)

- 이미지 파일이 잘 저장되었는지 확인해본다.
![스크린샷 2024-11-05 214744](https://github.com/user-attachments/assets/16979064-5127-42eb-83c7-a7fe197126f0)

## 4. Node-RED 구성하기
### 1. 필요한 노드를 아래와 같이 설치해준다.
![스크린샷 2024-11-05 215130](https://github.com/user-attachments/assets/18a946f3-2b5b-47ca-a109-05b3c762a6fc)
![스크린샷 2024-11-05 215140](https://github.com/user-attachments/assets/f7ca5603-a2d7-46cc-aea8-57413f549072)
![스크린샷 2024-11-05 215512](https://github.com/user-attachments/assets/84060aaf-d496-4ee3-8450-1b0359dd2be6)

### 2. 노드 구성도 그리기
![스크린샷 2024-11-05 220320](https://github.com/user-attachments/assets/eb081b6f-dcf2-4f91-b742-02957cb04663)

### 3. 대시보드 설정하기

#### USB 카메라
![스크린샷 2024-11-05 215906](https://github.com/user-attachments/assets/ad45a766-64da-48bc-97d4-a532eccf1824)


#### 차트 
![스크린샷 2024-11-05 215916](https://github.com/user-attachments/assets/ad072d1d-1dc8-4b81-8c06-d8a9a0526f23)


#### 이미지 뷰
![스크린샷 2024-11-05 215939](https://github.com/user-attachments/assets/5fcd1275-771b-4685-8f21-fdb6b79cde20)


#### base64
![스크린샷 2024-11-05 220004](https://github.com/user-attachments/assets/7ff5d6c0-2c57-455b-8d20-0f5f261df9a9)

#### 템플릿(주황색)
![스크린샷 2024-11-05 220046](https://github.com/user-attachments/assets/b31454df-5aa7-4ae1-8c33-c4f87c81fe03)

## 5. 결과화면 
### PC 화면
![스크린샷 2024-11-05 220300](https://github.com/user-attachments/assets/e4f5eff5-4f92-46ec-abef-c1c0912981b2)

### 모바일 화면 

- 방화벽을 아래의 명령어들로 설정해준다.
![스크린샷 2024-11-05 225459](https://github.com/user-attachments/assets/5eca16a8-3f71-471d-a5d2-49415bea3c83)

- 1880 포트가 열려있어야 모바일 화면에서 접속이 가능하다.
![스크린샷 2024-11-05 230157](https://github.com/user-attachments/assets/d0c26969-ef8e-493b-9e6b-898805eec4e9)

