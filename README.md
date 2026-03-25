# 숙명여대 메카트로닉스입문 및 실습 2026년도

숙명여자대학교 **메카트로닉스입문 및 실습(2026)** 수업을 위한 Python 예제 코드 저장소입니다.
Python 기초부터 GUI 프로그래밍, Raspberry Pi 기반 하드웨어 제어까지 단계적으로 학습할 수 있도록 구성되어 있습니다.

---

## 📁 프로젝트 구성

### 1. `01_python_tutorial_code_tkinter`

Python의 `tkinter` 라이브러리를 이용한 GUI 기초 예제입니다.

#### 📌 포함 내용

* Hello World GUI
* 버튼 및 이벤트 처리
* 라벨 텍스트 변경
* 라디오 버튼
* 스케일(슬라이더)
* 엔트리(입력창)
* 캔버스(도형 그리기)
* PIL 이미지 출력
* 예외 처리
* 파일 입출력

#### 📄 주요 파일

* `01_tk_helloworld.py`
* `02_tk_button_01.py`
* `05_tk_Radio_01.py`
* `08_tk_Canvas_01.py`
* `09_tk_PIL_01.py`

---

### 2. `02_python_tutorial_code_raspberry_GPIO`

Raspberry Pi를 활용한 GPIO 및 하드웨어 제어 예제입니다.

#### 📌 포함 내용

* LED 제어
* 스위치 입력
* Tkinter와 GPIO 연동
* DC 모터 제어
* PWM 속도 제어
* PiCamera 사용
* SPI 통신
* I2C 통신
* gpiozero / wiringpi 테스트

#### 📄 주요 파일

* `01_LED_01.py`
* `02_tk_LED_01.py`
* `05_Switch_01.py`
* `07_Motor_01.py`
* `13_picamera_01.py`
* `17_SPI_01.py`
* `19_I2C_01.py`

---

## ⚙️ 실행 환경

### 공통

* Python 3.x

### Tkinter 예제

```bash
pip install pillow
```

### Raspberry Pi 예제 (권장)

```bash
sudo apt update
sudo apt install python3-gpiozero python3-spidev python3-smbus python3-picamera
```

추가적으로 필요할 수 있는 패키지:

```bash
pip install RPi.GPIO wiringpi
```

※ 일부 패키지는 Raspberry Pi OS에 기본 포함되어 있을 수 있습니다.

---

## ▶️ 실행 방법

각 파일은 개별적으로 실행합니다.

### Tkinter 실행 예시

```bash
python3 01_python_tutorial_code_tkinter/01_tk_helloworld.py
```

### Raspberry Pi 실행 예시

```bash
python3 02_python_tutorial_code_raspberry_GPIO/01_LED_01.py
```

---

## 📚 추천 학습 순서

### 🖥️ Tkinter (GUI 기초)

1. Hello World
2. Button / Label
3. Radio Button
4. Scale
5. Entry
6. Canvas
7. PIL 이미지 출력
8. 예외 처리
9. 파일 입출력

---

### 🤖 Raspberry Pi (하드웨어 제어)

1. LED 출력
2. 스위치 입력
3. Tkinter + GPIO 연동
4. 모터 제어 (PWM 포함)
5. 카메라 사용
6. SPI 통신
7. I2C 통신

---

## ⚠️ 주의사항

* GPIO 예제는 **Raspberry Pi에서만 정상 동작**합니다.
* GPIO 핀 번호 설정 방식 (`BOARD` / `BCM`)을 반드시 확인하세요.
* 모터, 센서, 카메라 등은 **회로 연결 상태에 따라 동작이 달라집니다.**
* 잘못된 배선은 Raspberry Pi 손상의 원인이 될 수 있습니다.
* 일부 코드는 교육용으로 단순화되어 있어, 실제 프로젝트에서는 추가적인 예외 처리 및 구조 개선이 필요합니다.

---

## 🎯 대상

* Python을 처음 배우는 학생
* GUI 프로그래밍 입문자
* Raspberry Pi 하드웨어 제어를 배우고 싶은 학습자
* 메카트로닉스 및 임베디드 실습 수강생

---

## 🎓 목적

* Python 기초 문법 학습
* GUI와 하드웨어 제어의 통합 이해
* 실습 중심의 메카트로닉스 교육

---

## 👨‍🏫 작성자

* 심주용

---

## 📌 라이선스

별도의 라이선스가 명시되지 않은 경우,
교육 및 학습 목적에 한해 활용하시고, 재배포 시 저장소 소유자의 정책을 확인하시기 바랍니다.
