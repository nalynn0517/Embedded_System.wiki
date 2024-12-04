# 온습도 센서 데이터 Grafana 연동 가이드

## 저번 오류를 고치려 했으나 해결되지 않아
## 온습도 센서(DHT11)를 Raspberry Pi에서 수집하고, InfluxDB에 저장한 데이터를 Grafana를 통해 시각화하는 과정(다른 방법)
---

## 1. 준비물
- Raspberry Pi (운영체제: Raspberry Pi OS)
- DHT11 온습도 센서
- Python (데이터 수집용)
- InfluxDB (데이터 저장용)
- Grafana (데이터 시각화용)
- 배선 및 저항

---

## 2. 과정

### 2.1. Raspberry Pi에 DHT11 센서 연결
- **핀 배치**:
  - DHT11의 VCC → Raspberry Pi 5V 핀
  - DHT11의 GND → Raspberry Pi GND 핀
  - DHT11의 데이터 핀 → Raspberry Pi GPIO 핀 (예: GPIO 4)

- **주의**: 데이터 핀과 VCC 사이에 10kΩ 저항을 연결하여 안정성을 높이세요.

### 2.2. Python으로 센서 데이터 수집
1. **라이브러리 설치**:
    ```bash
    pip install Adafruit_DHT
    ```

2. **Python 스크립트 작성**:
    ```python
    import Adafruit_DHT

    # DHT 센서 유형 및 GPIO 핀 설정
    sensor = Adafruit_DHT.DHT11
    pin = 4

    # 데이터 읽기
    humidity, temperature = Adafruit_DHT.read_retry(sensor, pin)

    if humidity is not None and temperature is not None:
        print(f"Temp: {temperature:.1f}°C, Humidity: {humidity:.1f}%")
    else:
        print("센서를 읽을 수 없습니다. 연결을 확인하세요.")
    ```

3. 스크립트를 실행하여 데이터가 정상적으로 출력되는지 확인:
    ```bash
    python3 test_sensor.py
    ```

---

### 2.3. InfluxDB 설치 및 설정
1. **InfluxDB 설치**(저번 보고서와 동일):
    ```bash
    sudo apt update
    sudo apt install influxdb
    ```

2. **InfluxDB 서비스 시작**:
    ```bash
    sudo systemctl start influxdb
    sudo systemctl enable influxdb
    ```

3. **데이터베이스 생성**:
    ```bash
    influx
    CREATE DATABASE dht11_data;
    exit
    ```

4. **Python에서 InfluxDB에 데이터 전송**:
    ```bash
    pip install influxdb
    ```
    ```python
    from influxdb import InfluxDBClient
    import Adafruit_DHT

    # DHT 센서 설정
    sensor = Adafruit_DHT.DHT11
    pin = 4

    # InfluxDB 설정
    client = InfluxDBClient(host="localhost", port=8086, database="dht11_data")

    # 데이터 읽기 및 저장
    humidity, temperature = Adafruit_DHT.read_retry(sensor, pin)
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
        print("데이터가 InfluxDB에 저장되었습니다.")
    else:
        print("센서를 읽을 수 없습니다.")
    ```

---

### 2.4. Grafana 설치 및 설정
1. **Grafana 설치**:
    ```bash
    sudo apt update
    sudo apt install -y grafana
    sudo systemctl start grafana-server
    sudo systemctl enable grafana-server
    ```

2. **Grafana 웹 대시보드 접속**:
    - 브라우저에서 `http://<Raspberry_Pi_IP>:3000`으로 접속.
    - 기본 로그인 정보:
      - 아이디: `admin`
      - 비밀번호: `admin` (최초 로그인 시 비밀번호 변경).

3. **데이터 소스 추가**:
    - Grafana 대시보드 → 설정(⚙️) → 데이터 소스 → `Add data source` 클릭.
    - `InfluxDB` 선택 후 다음 정보 입력:
      - URL: `http://localhost:8086`
      - Database: `dht11_data`

4. **대시보드 생성 및 쿼리 설정**:
    - 대시보드 → 새 패널 추가 → 쿼리 입력:
      ```
      FROM environment
      SELECT field(temperature) WHERE time > now() - 1h
      ```

---

## 3. 문제 해결

### 센서 데이터가 표시되지 않을 때
1. Python 스크립트를 실행하여 데이터 수집이 정상적인지 확인.
2. InfluxDB에서 데이터가 기록되고 있는지 확인:
    ```bash
    influx
    USE dht11_data;
    SELECT * FROM environment;
    ```

### Grafana에 데이터가 표시되지 않을 때
1. 데이터 소스 설정 확인 (URL, 데이터베이스 이름, 인증 정보).
2. 쿼리에서 측정값(measurement) 이름이 정확한지 확인.

---

## 4. 로그 확인 명령어
- **InfluxDB 로그**:
    ```bash
    sudo journalctl -u influxdb
    ```
- **Grafana 로그**:
    ```bash
    sudo journalctl -u grafana-server
    ```
아무것도 뜨지 않음.
---

파이썬 코드를 이용해도 해결되지 않았다. 계속 다시 시도 해볼 예정이다.