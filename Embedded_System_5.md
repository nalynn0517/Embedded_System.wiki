### 1.1 기본 전자 회로 구성 요소

- **저항 (Resistor)**:
  - 전류의 흐름을 제한하는 소자.
  - **옴의 법칙 (Ohm's Law)**: 전압(V)은 전류(I)와 저항(R)의 곱으로 정의된다.
    \[
    V = I \cdot R
    \]
  - 예를 들어, 10Ω의 저항에 2A의 전류가 흐르면 전압은 20V가 된다.

- **커패시터 (Capacitor)**:
  - 전기를 저장하는 장치로, AC 신호의 필터링에 주로 사용된다.
  - **전하 저장의 원리**: 커패시터는 전압이 가해지면 전하를 저장하고, 전압이 제거되면 전하를 방출한다.
  - 커패시터의 용량은 패럿(Farad)으로 측정되며, 1F는 1V에서 1C의 전하를 저장할 수 있는 용량이다.

- **트랜지스터 (Transistor)**:
  - 전류를 증폭하거나 스위칭하는 데 사용되는 반도체 소자.
  - **NPN 및 PNP 타입**: NPN 트랜지스터는 전류가 흐를 때 스위치를 켜고, PNP는 반대로 동작한다.
  - **전류 증폭 공식**:
    \[
    I_C = \beta \cdot I_B
    \]
    여기서 \(I_C\)는 컬렉터 전류, \(I_B\)는 베이스 전류, \(\beta\)는 전류 이득이다.

- **다이오드 (Diode)**:
  - 전류가 한 방향으로만 흐르도록 하는 소자.
  - **정류 작용**: AC 신호를 DC로 변환하는 데 사용된다.
  - **다이오드의 전압-전류 특성**: 일정한 전압이 가해지면 다이오드는 순방향으로만 전류를 흐르게 한다.

### 파이썬 LED 실습(업데이트)

![image](https://github.com/user-attachments/assets/2519e2b0-1a7b-4814-9cc6-1cead96e590b)

-0을 입력했을 때
![스크린샷 2024-10-16 214537](https://github.com/user-attachments/assets/490e5c14-64f6-4915-9bdb-370305b1bf01)

-1을 입력했을 때 
![image](https://github.com/user-attachments/assets/1d90e7b5-f78a-4a47-b444-b2e1d61ce51d)

# DHT11 온습도 센서 제어 실습

## 1. 개요

DHT11은 온도와 습도를 측정할 수 있는 센서로, 라즈베리 파이와 함께 사용하여 환경 모니터링을 수행할 수 있다. 이 실습에서는 Python을 사용하여 DHT11 센서로부터 온도와 습도 데이터를 읽어오는 방법을 학습한다.

## 2. 필요 장비

- 라즈베리 파이
- DHT11 온습도 센서
- 브레드보드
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

## 전선 연결 오류라고 자꾸 떠서 실패하였습니다. 되는대로 수정하여 올리겠습니다.

```

# 2. Node-RED 연동 

## 2.1. Node-RED 설치

### 설치 방법

최신 버전의 Node.js와 Node-RED를 설치

```bash
bash <(curl -sL https://raw.githubusercontent.com/node-red/linux-installers/master/deb/update-nodejs-and-nodered)
```

### 설치 완료 후 실행

Node-RED 설치가 완료되면, 다음 명령어로 Node-RED를 실행

```bash
node-red
```
![node-red](https://github.com/user-attachments/assets/47b22e56-2b50-42a4-8308-3be2a8418cf8)

## 2.2. LED 실습

### Node-RED 플로우 페이지 열기

1. 웹 브라우저에서 [http://127.0.0.1:1880/](http://127.0.0.1:1880/)에 접속하여 Node-RED 플로우 페이지를 엽니다.
2. Node-RED 팔레트에서 `iiot2k/node-red-gpiox`를 설치합니다.
![node-red install](https://github.com/user-attachments/assets/f4ec11ab-040a-4405-a609-a852e2a62376)

### 설정 방법

1. **Inject 노드 설정**:
   - `payload`를 boolean 타입으로 설정합니다.
   - `0`은 LED 꺼짐, `1`은 LED 켜짐을 의미합니다.
![image](https://github.com/user-attachments/assets/ec2fb12a-1549-4f95-a0a0-083e23c01f99)
2. **GPIO LED 설정**:
   - 연결된 GPIO 핀 번호에 따라 LED의 상태를 제어합니다.

### 결과
![image](https://github.com/user-attachments/assets/98c0f5c2-89cc-48da-8466-867329eb0eb1)

