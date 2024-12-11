# 지난 번에 이어서 다시 프로젝트 진행시도를 해본다.

## 우선 InfluxDB가 실행되는지를 확인해준다.
![image](https://github.com/user-attachments/assets/3a983140-78a4-492a-a01b-3fc94f36944e)

잘되고 있음을 알 수 있다.

## 이제 센서를 연결하여 그라파나 서버를 켜주고 데이터 값을 받아오는지 확인해준다.

![image](https://github.com/user-attachments/assets/d2a794e9-8822-49ad-8cbf-94f67b15c125)

드디어 그라파나 서버에서 온도와 습도를 불러오는 것에 성공하였다.

## 노드레드 플로우 구성
![image](https://github.com/user-attachments/assets/e862af49-de2f-4566-83f6-afd7703876d6)

## 오류가 발생했던 원인
1. 노드레드에서의 변수 타입 차이
2. 데이터 Timestamp 문제