# 임베디드 시스템 프로젝트 최종 보고서

# 프로젝트 개요
본 프로젝트는 라즈베리 파이(Raspberry Pi)를 활용하여 온습도 센서(DHT11)로부터 데이터를 수집하고, 이를 InfluxDB에 저장한 후, Grafana를 통해 시각화하는 것을 목표로 합니다. 또한, Node-RED를 이용하여 데이터 흐름을 관리하고, 특정 조건에 따라 경고 알림을 구현하였습니다.

![image](https://github.com/user-attachments/assets/ed83dd9e-65f2-4228-a8e9-ab5e2fb1856a)

# 시스템 구성 요소

## 하드웨어 구성
- **라즈베리 파이 (Raspberry Pi):** IoT 프로젝트의 중심적인 컴퓨팅 장치로, 다양한 센서와의 통신 및 데이터 처리를 담당합니다.
- **DHT11 온습도 센서:** 온도와 습도를 측정할 수 있는 센서로, GPIO 핀을 통해 라즈베리 파이와 연결됩니다.
- **배선 및 저항** 

## 소프트웨어 구성
- **Raspberry Pi OS:** 라즈베리 파이에서 실행되는 리눅스 기반 운영체제.
- **Python:** 센서 데이터를 수집하고 처리하며, InfluxDB와의 통신을 위한 스크립트를 작성하는 데 사용.
- **InfluxDB:** 시계열 데이터베이스로, 센서 데이터를 저장하고 관리하는 데 사용.
- **Grafana:** 저장된 데이터를 시각화하고 대시보드를 구성하는 데 사용.
- **Node-RED:** 데이터 흐름을 관리하고 알림 기능을 구현하는 데 사용.

# 설치 및 설정 과정

## 1. Node-RED 설치 및 플로우 구성
1. **Node-RED 설치:**
   ```bash
   sudo apt update
   sudo apt install -y nodejs npm
   sudo npm install -g --unsafe-perm node-red
   ```
2. **플로우 구성:** Node-RED 대시보드에서 HTTP 입력, 출력, 데이터베이스 저장 노드 등을 연결하여 데이터 흐름을 정의.
![3](https://github.com/user-attachments/assets/0dd40fe0-4cf3-4f5c-933b-9954f7b1d5d8)

## 2. InfluxDB 설치 및 데이터베이스 생성
1. **InfluxDB 설치:**
   ```bash
   sudo apt update
   sudo apt install -y influxdb
   sudo systemctl start influxdb
   sudo systemctl enable influxdb
   ```
![influxdb](https://github.com/user-attachments/assets/0057277d-ceaa-4db5-9a3e-3f255833683a)

2. **데이터베이스 생성:**
   ```bash
   influx
   CREATE DATABASE THDB1;
   exit
   ```
3. **InfluxDB와 Python 통합:** `influxdb` Python 라이브러리를 통해 데이터 전송.
![influxdb2](https://github.com/user-attachments/assets/2048e3e9-901d-4f7d-9e72-39577bfda0d4)

## 3. Grafana 설치 및 데이터 시각화
1. **Grafana 설치:**
   ```bash
   sudo apt install -y grafana
   sudo systemctl start grafana-server
   sudo systemctl enable grafana-server
   ```
![influxgraplist](https://github.com/user-attachments/assets/69621a45-984d-46ca-ae8d-f0ff4bc81faf)
![grafana](https://github.com/user-attachments/assets/abcb8e8d-0199-4c3b-af86-bf770b04cc19)

2. **데이터 소스 추가:** InfluxDB를 데이터 소스로 설정.
3. **대시보드 생성:** 실시간 온도 및 습도 변화를 시각화하기 위한 그래프 및 경고 설정.

# 데이터 수집 및 전송

## 1. DHT11 센서 연결
- **핀 구성:**
  - VCC 핀 → 3.3V (라즈베리 파이 핀 1)
  - GND 핀 → GND (라즈베리 파이 핀 6)
  - DATA 핀 → GPIO 핀 (예: GPIO4, 핀 7)
- **저항 연결**
![image](https://github.com/user-attachments/assets/b14f304e-3db8-4b18-a48f-7d8850efcf6d)

## 2. Python 스크립트를 통한 데이터 수집 및 전송
- **Adafruit_DHT 설치:**
  ```bash
  pip install Adafruit_DHT
  pip install influxdb
  ```
- **스크립트 예제:**
  ```python
  import Adafruit_DHT
  from influxdb import InfluxDBClient

  SENSOR = Adafruit_DHT.DHT11
  PIN = 4

  client = InfluxDBClient('localhost', 8086, 'root', 'root', 'sensor_data')

  while True:
      humidity, temperature = Adafruit_DHT.read_retry(SENSOR, PIN)
      if humidity is not None and temperature is not None:
          json_body = [
              {
                  "measurement": "environment",
                  "fields": {
                      "temperature": temperature,
                      "humidity": humidity
                  }
              }
          ]
          client.write_points(json_body)
  ```
## 3. InfluxDB 서버 확인 
![influxdb3](https://github.com/user-attachments/assets/ce700491-f89b-42ef-b828-c4ed948a5d4c)
![influxdb4](https://github.com/user-attachments/assets/11d720ae-a606-47b4-b47d-9862aadd2ada)

# 데이터 시각화 및 알림

## 1. Grafana를 통한 시각화
- **대시보드 구성:**
  - InfluxDB에서 "temp", "hum" 데이터를 가져와 온도와 습도를 각각 표시.
  - 시간 범위를 설정하여 실시간 데이터와 과거 데이터를 비교 가능하게 구성.
- **경고 알림:**
  - 온도가 30°C 이상, 15°C 이하 일 때
  - 습도가 60% 이상, 30% 이하일 때 알림 설정.

## 2. Node-RED를 통한 경고 알림
- **플로우 예제:**
  - HTTP 입력 → 데이터 처리 → 알림 노드 연결.
  - 특정 임계값 초과 시 이메일 알림 또는 팝업 창 표시.

# 문제 해결 및 결과
![result](https://github.com/user-attachments/assets/d0590b1a-23fd-4fde-929f-ae4740381352)
![KakaoTalk_20241211_212936191](https://github.com/user-attachments/assets/39315b66-7e3c-4772-8dd4-c1e07e4b8c28)
![KakaoTalk_20241211_212936278](https://github.com/user-attachments/assets/53b8df84-990b-44a6-8a23-6ccc4cef077c)
![KakaoTalk_20241211_212936379](https://github.com/user-attachments/assets/8d806072-5365-430d-a0e6-05498edcc45e)
![KakaoTalk_20241211_212936447](https://github.com/user-attachments/assets/abc08edb-fc87-4e84-a90c-fe077fa98d1b)

## 주요 문제

1. **라즈베리파이 SD 카드 인식 오류** 

![1](https://github.com/user-attachments/assets/3e1ec8bd-57a7-4cc2-9a2b-657ae0ca780e)
![image](https://github.com/user-attachments/assets/cb09c2ae-404d-4dc1-929f-a305f1a39e9a)

2. **노드레드에서의 변수 타입 차이**
3. **데이터 Timestamp 문제**

## 해결 방법
- 데이터베이스 설정 파일 검토 및 sd카드 교환.
- 디버그 노드를 사용하여 조건 흐름 테스트.
- 데이터베이스의 시간대 설정(timezone)과 Grafana의 시간대 설정 일치시키기.

## 최종 결과
- 실시간 온습도 모니터링 시스템 구현 성공.
- 임계값 초과 시 정확한 경고 알림 제공.

# 결론
본 프로젝트는 IoT 시스템의 설계, 구현 및 디버깅 과정을 다루며, 센서 데이터의 수집, 저장, 시각화를 효과적으로 구현했습니다. 구현하는 과정에서 네트워크와 sd카드의 오류, 서버 충돌, 데이터베이스 시간대 오류 등으로 생각보다 사소한 많은 요인들이 프로젝트 구현에 영향을 미친다는 것을 다시 한 번 느끼게 되었고, 해결하는 과정에서 네트워크와 서버 구현에 대해 더 잘 알게 되는 시간이었던 것 같습니다.
