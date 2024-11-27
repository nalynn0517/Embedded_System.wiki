# Node-red, InfluxDB와 Grafana 설치

## Node-red 플로우 구성
![스크린샷 2024-11-25 225228](https://github.com/user-attachments/assets/999abb03-253c-46e3-bb29-fe9aa9d37580)
오류 확인을 쉽게 하기 위해 플로우 구성은 최대한 간단하게 해주며, 노드 서버는 각 프로그램에 맞게 라즈베리파이IP주소:1880 또는 3000으로 지정해준다.

## InfluxDB 설치
![image](https://github.com/user-attachments/assets/ffa36e53-c09e-47d1-a7ad-771718f8499f)

설치하고 

![image](https://github.com/user-attachments/assets/f88b4fe4-a18c-4908-a223-4526fd40e853)

실행되는지 확인 후 

![image](https://github.com/user-attachments/assets/6521e349-203f-4bf8-b4da-8174edbb41cc)

CPU를 실험차 확인해주고

![image](https://github.com/user-attachments/assets/f0d33bb9-9341-4601-b1dd-62f334eca257)

온습도 센서에서 값을 받아오는 지 확인해준다. 

## Grafana 설치
![image](https://github.com/user-attachments/assets/2bc54962-ce37-405f-b396-77ec6cd0a716)

위와 같은 명령어를 통해 그라파나도 똑같이 설치해준 후 포트로 접속하여 로그인한다.

![image](https://github.com/user-attachments/assets/2837f1cb-9ac1-4894-a529-55c16a936f2a)

잘 설치되었는지 리스트를 확인해준다.(잘 설치되었다.)


![image](https://github.com/user-attachments/assets/70af4d8d-fb66-4a4a-afc6-cfaa6884a5b1)

그러나 그라파나 대시보드에 데이터가 계속 없다고 뜨는 문제가 발생하였다.(온습도 센서값을 받아오지 못한다.)

계속 해결해보는 과정을 거쳐야할 듯 보인다.