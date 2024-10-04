# 1. Raspberry Pi 통신 프로토콜, GPIO 및 PCIe 확장 기능 요약

## 1-1. I2C, SPI, UART 통신 프로토콜 

- **I2C (Inter-Integrated Circuit)**: 마스터-슬레이브 방식의 양방향 통신 방식으로, 온도 센서, RTC, LCD 디스플레이와 같은 장치들과 통신. 적은 수의 핀(SDA, SCL)으로 여러 장치 연결 가능. 속도는 100kHz에서 최대 3.4MHz.
![image](https://github.com/user-attachments/assets/d0b72419-c84d-4ea8-98a6-93587272bc6e)

- **SPI (Serial Peripheral Interface)**: 빠른 데이터 전송(최대 10MHz)과 다중 장치 연결을 지원하는 동기식 통신. 4개의 주요 핀(MOSI, MISO, SCK, CS)을 사용하여 장치 간 통신. 고해상도 디스플레이, SD 카드와 같은 장치에 사용.
![image](https://github.com/user-attachments/assets/9a30d858-aa8f-4e81-b3fb-fd9d11403b99)

- **UART (Universal Asynchronous Receiver-Transmitter)**: 1:1 비동기식 직렬 통신. TX, RX 두 개의 핀을 사용하며, 블루투스 모듈, GPS 모듈 같은 장치와 통신에 활용됨.
- **Raspberry Pi에서의 통신 활성화**: 라즈베리파이에서 `raspi-config`로 I2C, SPI, UART 프로토콜을 활성화 가능하며, Python 라이브러리(smbus, spidev, pySerial)를 통해 통신 구현 가능.

## 1-2. GPIO 

- **GPIO 개요**: GPIO는 General Purpose Input/Output의 약자로, 라즈베리파이 보드의 핀들을 통해 외부 전자 장치와 상호작용. 디지털 신호의 입력과 출력을 처리할 수 있음.
- **핀이 할 수 있는 주요 기능**: 스위치로부터 신호를 입력받거나, LED 제어와 같은 출력 기능. 서보 모터와 같은 장치의 속도 및 위치 제어를 위한 PWM 기능 제공. 또한 I2C, SPI, UART 통신도 지원.
- **제어 방식**: Python의 RPi.GPIO 라이브러리를 이용하여 간단하게 GPIO 핀을 제어할 수 있으며, C/C++, Scratch, Node.js 등 다른 언어도 사용 가능.
- **프로젝트 활용 예시**: LED 켜고 끄기와 같은 간단한 예제 코드와 회로 구성도 제공.

## 1-3. PCIe 확장 기능 

- **PCIe 개요**: PCIe(Peripheral Component Interconnect Express)는 고성능 장치와 컴퓨터 간의 고속 데이터 전송을 지원하는 인터페이스. 주로 그래픽 카드, NVMe SSD, 네트워크 카드와 같은 장치 연결에 사용됨.
- **Raspberry Pi에서의 활용**: Raspberry Pi 4 및 Compute Module 4(CM4)에서 PCIe 2.0 x1 레인을 제공하여, 최대 5Gbps의 속도로 데이터를 전송할 수 있음. 특히 CM4 모델은 PCIe 슬롯을 통해 다양한 고성능 장치를 연결할 수 있는 확장성을 제공.


# 2. LED스위치실습

### 라즈베리파이 GPIO 핀 맵
- GPIO(General Purpose Input/Output): 다양한 입출력 신호를 제어할 수 있는 핀.
- 라즈베리파이는 총 40개의 핀을 제공하며, GPIO를 통해 외부 장치 연결 및 제어 가능.
- 주요 기능: SPI, I2C, UART 통신 지원.

## LED 제어 예제 (파이썬 코드)
### 브레드보드 사용법
- 브레드보드는 전자 부품을 연결해 회로를 구성할 수 있는 도구로, 테스트 및 프로토타입 제작에 주로 사용됨.
- 가로줄은 전원(VCC)과 접지(GND)로 사용되며, 세로줄은 각 부품 간 연결을 위한 통로.

### GPIO 예제
- 0을 입력했을 때
![GPIO0](https://github.com/user-attachments/assets/cd92f2af-0a8b-4f21-9d8c-808367a39c9d)
- 1을 입력했을 때
![GPIO](https://github.com/user-attachments/assets/ac30035a-8d32-43d6-b453-b31b3f6384be)

### 풀업(Pull-Up) 및 풀다운(Pull-Down) 저항
- **풀업 저항**: 전원(VCC)에 연결하여 스위치가 열렸을 때 HIGH, 닫혔을 때 LOW 상태.
- **풀다운 저항**: GND에 연결하여 스위치가 열렸을 때 LOW, 닫혔을 때 HIGH 상태.
- 플로팅 방지용 저항으로 사용됨.
### 풀업 예제
![pullup](https://github.com/user-attachments/assets/efb9592a-f8c4-497c-a707-a2d8d44c60ad)
![스크린샷 2024-10-04 205758](https://github.com/user-attachments/assets/a00cea82-db85-4d61-8214-948f5c0cab10)

### 풀다운 예제
![pulldown](https://github.com/user-attachments/assets/f6da0e31-fa58-46e2-90fc-7c01081da72a)
![스크린샷 2024-10-04 210506](https://github.com/user-attachments/assets/3b3459fe-ffe0-4f6a-aa43-84e3cb6e0379)

---

# 3. 기초전기전자

### 전자회로 개념
- 전자회로는 신호를 제어하고 처리하는 시스템으로, 모든 전자기기에는 필수적인 요소.
- 전압과 전류의 개념은 전자기기 작동의 핵심 개념.

### 옴의 법칙 (Ohm's Law)
- 전압(V), 전류(I), 저항(R)의 관계: V = I × R

### PWM (펄스 폭 변조)
- PWM(Pulse Width Modulation)은 LED 밝기나 모터 속도 제어에 사용됨.
- 듀티 사이클을 조절하여 평균 전압을 변화시킴.

### 전자 부품
- **수동 소자**: 저항, 인덕터, 커패시터와 같은 에너지 저장 및 소모 소자.
- **능동 소자**: 트랜지스터, 다이오드와 같은 신호 증폭 및 변조 소자.

---

# 4. 파이썬연습

### 파이썬 개요
- 파이썬은 간단하고 직관적인 문법을 제공하는 프로그래밍 언어.
- 객체지향, 절차지향 프로그래밍 모두 가능.

### Thonny IDE
- 파이썬 초보자를 위한 간편한 통합개발환경(IDE)으로 라즈베리파이와 호환.

### 파이썬 변수와 데이터 타입
```python
A = 100
B = 300
C = 500
D = A + B + C
print("A =", A)  # A = 100 출력
print("B =", B)  # B = 300 출력
print("C =", C)  # C = 500 출력
print("D =", D)  # D = 900 출력
```

### 조건문 (if, elif, else)
```python
score = int(input("점수를 입력하세요: "))
if score >= 90:
    print("학점: A")
elif score >= 80:
    print("학점: B")
elif score >= 70:
    print("학점: C")
elif score >= 60:
    print("학점: D")
else:
    print("학점: F")
```

### 반복문 (while, for)
```python
i = 0
while i < 5:
    print(i)
    i += 1
```

```python
for i in range(1, 11):
    print(i)
```

### 리스트와 반복문 응용
```python
numbers = [1, 2, 3, 4, 5, 6]
for num in numbers:
    if num % 2 == 0:
        print(num)
```
# 5. 전자회로
![스크린샷 2024-09-30 201942](https://github.com/user-attachments/assets/ed50e277-1ef1-430d-b782-7114607f13d3)

전자 회로는 다양한 전기적 부품들로 구성되어 있으며, 서로 연결되어 특정한 기능을 수행한다. 이 회로는 외부 전원으로부터 에너지를 공급받아 작동하게 되며, 다양한 전기 부품으로 구성되어 있다. 이러한 부품들은 회로의 기능과 특성을 결정짓는 중요한 요소로 작용한다. 전자 장치는 외부 환경 변수를 감지하고 이를 전기 신호로 변환하는 중요한 역할을 한다. 예를 들어, 온도계와 습도계는 이러한 원리를 통해 환경 정보를 디지털로 표시하게 된다. 또한, 전자 장치는 외부 신호를 전기 신호로 변환하여 다양한 기능을 수행하는 복잡한 구조를 가지고 있다. 이 과정에서 신호의 잡음 제거와 증폭을 위해 여러 회로가 필요하며, 이는 전자 장치의 성능에 중요한 영향을 미친다. 비선형 소자와 신호 처리는 현대 전자 장치에 필수적이고, 이러한 소자는 외부 신호를 처리하고 변환하는 데 중요한 역할을 하며, 특히 통신 시스템에서 그 중요성이 강조된다. 통신 시스템에서는 음성을 전기 신호로 변환한 후, 안테나를 통해 전파로 전달하는 과정을 설명한다. 최종적으로, 다양한 전자 회로와 부품들이 복잡하게 작용하여 음성이 전달되는 시스템이 구현된다.

# 6. LED 회로 설계
LED는 전류를 통과시켜 빛을 생성하지만, 전압과 전류가 과도하게 흐르면 즉시 파괴된다. 따라서 LED를 안전하게 사용하기 위해서는 저항기를 통해 전류를 조절해야 한다. LED 회로에서 전압 강하와 저항 값은 항상 설계와 실제 측정 값 사이에 차이가 있고, 이 차이를 이해하는 것이 중요하며, LED의 전압 및 전류 요구 사항을 정확히 파악해야 한다. 저항 계산은 전자 회로에서 중요한 과정이고, 전압, 전류 및 저항의 관계를 이해하면 LED와 같은 구성 요소를 안전하게 작동할 수 있다. 또한, 반드시 동일한 색상 또는 동일한 등급의 LED만 사용해야 한다.

# 7. DC 직렬 회로
![image](https://github.com/user-attachments/assets/b0945078-386f-4dc1-ae59-54d334565696)

전류는 회로 내에서 전자의 흐름을 나타내며, 전류의 크기는 저항에 따라 달라진다. 저항이 많아질수록 전류는 감소하여 전자가 흐르는 양이 줄어드는 것을 알 수 있다. 전류는 회로의 모든 지점에서 동일하지만 전압은 저항에 따라 나뉜다. 측정 시 두 지점 간의 전위차만을 확인할 수 있으며, 이는 회로의 전압 분배 원리를 이해하는 데 중요하다. 직렬 회로에서는 저항이 전압을 감소시키는 중요한 역할을 하고, 전류는 회로의 어느 곳에서나 동일하지만 각 저항기에 의해 전압이 다르게 분배된다. 또한, 전기가 전압 강하를 일으킬 때 전자는 열로 전환되는 에너지를 생성하는데 이 에너지는 회로에서 방출되는 열량으로, 전력 소비량을 이해하는 데 중요한 역할을 한다.

