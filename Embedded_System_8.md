# DHT11 - 라즈베리파이 4 + Node-RED + DB

## 1. 개요

DHT11 센서를 통해 온도와 습도 데이터를 수집하고, Node-RED를 사용하여 실시간으로 시각화하며 DB에 기록한다.

## 2. 필요 장비

- Raspberry Pi 4
- DHT11 센서
- 브레드보드 및 점퍼 와이어
- Node-RED 설치 (Raspberry Pi에 사전 설치되어 있어야 함)

## 3. Node-RED 실습
Node-RED 에는 아래 이미지처럼 생성해둔다.
![image](https://github.com/user-attachments/assets/d04831d5-7050-4d1f-89a5-8c3e7918a9ee)

이 역시 온습도센서의 인식오류로 인해 온도,습도가 뜨지는 않아 틀만 생성해두고 이어서 DB를 설정해보도록 한다.(센서 교체 후 문제해결되면 보고서 다시 올릴 예정)


## 4. DB 실습
1. mariadb-server를 설치한다.
![1](https://github.com/user-attachments/assets/4458c90e-ff5a-48f8-993f-a10723336dc4)

2. mysql 서비스를 시작한다.
![2](https://github.com/user-attachments/assets/022f6410-1ba5-468b-b41b-cd0fb4d80a67)

3. root로 로그인하고, 로그인유저를 생성하고 권한을 부여한다.
![3](https://github.com/user-attachments/assets/e936bdc8-766f-4102-8985-44a9f543d0c8)

4. 테이블을 생성하고 확인한다.
![5](https://github.com/user-attachments/assets/e60ef639-78bd-4816-b5b7-737776216533)

5. 생성한 유저에 DB의 모든 권한을 부여하고 flush privileges; 명령어를 사용하여 변경사항을 적용한다.
![6](https://github.com/user-attachments/assets/3428fa1e-51cf-4b14-8da5-f1d57df8c945)

6. 로그인한 후 DB접속까지 확인한다.
![7](https://github.com/user-attachments/assets/f1b60ba6-69b7-46ac-9dd4-a52c2c0f10b7)

7. 데이터베이스도 확인해준다.

![9](https://github.com/user-attachments/assets/c037884e-c756-44e5-8883-3dfc37f92483)

8. MariaDB(또는 MySQL) 데이터베이스에서 raspi_dht11 데이터베이스 안에 collect_data_red라는 테이블을 생성한다.
![10](https://github.com/user-attachments/assets/47ddd5b3-7c21-44a9-8c98-bff73f56a66c)

9. collect_data_red라는 테이블에 있는 데이터들을 모두 출력한다.(온습도센서 실습에 실패-> 성공하여 데이터셋 생성됨)
![스크린샷 2024-11-05 221502](https://github.com/user-attachments/assets/6b77e254-f1c4-4e12-a821-f3bc7ffbb9b0)
