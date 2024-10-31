# DHT11 - 라즈베리파이 4 + Node-RED 

## 1. 개요

DHT11은 온도와 습도를 측정할 수 있는 센서로, 라즈베리 파이와 함께 사용하여 환경 모니터링을 수행할 수 있다. 이 실습에서는 Python을 사용하여 DHT11 센서로부터 온도와 습도 데이터를 읽어오는 방법을 학습하고 이를 Node-RED와 연동한다.

## 2. 필요 장비

- 라즈베리 파이
- DHT11 온습도 센서
- 점퍼 와이어
- Python 라이브러리: `adafruit_dht`, `board`

## 3. 회로 연결

1. DHT11 센서를 브레드보드에 연결합니다.
2. DHT11의 VCC 핀을 라즈베리 파이의 3.3V 핀에 연결합니다.
3. DHT11의 GND 핀을 라즈베리 파이의 GND 핀에 연결합니다.
4. DHT11의 DATA 핀을 라즈베리 파이의 GPIO 4번 핀(D4)에 연결합니다.

## 코드는 아래와 같다.

```python
import time
import board
import adafruit_dht

dhtDevice = adafruit_dht.DHT11(board.D4)

try:
    while True:
        # 온도 및 습도 값 읽기
        temperature_c = dhtDevice.temperature        
        temperature_f = temperature_c * (9 / 5) + 32    
        humidity = dhtDevice.humidity
        
        # 값 출력
        print(f"Temp: {temperature_f:.1f}°F / {temperature_c:.1f}°C    Humidity: {humidity}%")
        
        # 2초 대기
        time.sleep(2.0)
```
## 4. 결과화면
![12](https://github.com/user-attachments/assets/03f996f4-06db-411d-ad46-c964efb2e48a)
![image](https://github.com/user-attachments/assets/ff61eb49-4c9d-4c66-b179-a4d83fb29e8a)

오류를 제대로 알아보려고 코드를 최대한으로 간소화시켜 GPIO핀 위치도 바꿔가며 실행해보았으나 계속 온습도 센서를 인식하지 못하는 문제가 발생하였다.

센서 교체 후 결과화면이 제대로 뜬다. 손가락으로 감싸니 온도가 조금 올라갔다.(제대로 작동하는 듯하다.)
![image](https://github.com/user-attachments/assets/d1d2369b-03ed-4c08-9578-eb1ea093247f)

# Node-RED

## 1. 개요

DHT11 센서를 통해 온도와 습도 데이터를 수집하고, Node-RED를 사용하여 실시간으로 시각화한다.

## 2. 필요 장비

- Raspberry Pi (모델 상관 없음)
- DHT11 센서
- 브레드보드 및 점퍼 와이어
- Node-RED 설치 (Raspberry Pi에 사전 설치되어 있어야 함)

## 3. 실습 진행 
1. dht sensor 노드를 설치해준다.
![스크린샷 2024-10-31 133726](https://github.com/user-attachments/assets/b5147933-5a68-4a48-82c4-999575c8d63c)
2. rpi-dht22 노드와 타임스탬프를 상세설정해준다.
![스크린샷 2024-10-31 134320](https://github.com/user-attachments/assets/0fd9331c-73e0-4ffd-ab53-75fd3913cc16)
![스크린샷 2024-10-31 134348](https://github.com/user-attachments/assets/4c41a9da-66a1-43f9-9a50-69d5c2685457)
3. 연결과정을 구성하고 배포시켜준다.
![스크린샷 2024-10-31 135838](https://github.com/user-attachments/assets/9ee8c6e2-eb32-4ec9-a4d3-f02489c2e601)
4. 대시보드에 접속하고 결과화면을 확인해준다.
![스크린샷 2024-10-31 135614](https://github.com/user-attachments/assets/ecafbe3e-1022-4794-8ac9-c1b55248515b)
-손으로 감쌌을 때 변화가 일어나는지도 확인해준다.(손으로 감싸니 온도와 습도 모두 증가하였다.)
![스크린샷 2024-10-31 140302](https://github.com/user-attachments/assets/fac9a332-2891-41d0-bfbe-01f4e5f61b4d)
