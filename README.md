# MobleKurly

MFC 기반 온라인 주문 재고 관리 시스템입니다. 6명이 함께 만든 팀 프로젝트이고, 이 저장소에는 제가 맡은 컨베이어 구동, 비상정지, CCTV 연동 코드만 올렸습니다.

![Arduino](https://img.shields.io/badge/Arduino-00878F?style=flat-square&logo=arduino&logoColor=white)
![C++](https://img.shields.io/badge/C++-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![MFC](https://img.shields.io/badge/MFC-68217A?style=flat-square)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white)
![Raspberry Pi](https://img.shields.io/badge/Raspberry%20Pi-A22846?style=flat-square&logo=raspberrypi&logoColor=white)

<p align="center">
  <img src="docs/images/hardware.png" width="560" alt="컨베이어와 분류부 하드웨어">
</p>

## 프로젝트 소개

- 기간: 2026.10.16 ~ 2026.10.27
- 인원: 6명 (팀장 1, 웹·DB 2, 하드웨어 3)
- 역할: 부팀장, 하드웨어 담당

웹에서 주문을 받으면 MFC 관리자 프로그램에서 출고를 승인하고, 라즈베리파이와 아두이노가 컨베이어와 서보를 움직여 상품을 옮깁니다.
OpenCV로 상품의 색상 스티커가 주문과 맞는지 검사한 뒤 배송 지역별로 분류하고, 결과와 재고를 MySQL에 반영합니다.

## 시스템 구조

중앙 서버와 CCTV 서버는 **같은 라즈베리파이 한 대**에서 동작합니다. USB 카메라도 이 보드에 직접 연결됩니다.

![MFC가 라즈베리파이로 제어 명령을 보내면 Arduino로 전달됩니다. USB 카메라의 CCTV 영상은 같은 라즈베리파이에서 MFC로 돌아옵니다.](docs/images/system-flow-single-pi.svg)

| 구간 | 방식 | 용도 |
|---|---|---|
| MFC → Raspberry Pi | TCP (5055) | 출고, 정지, 실행 명령 |
| Raspberry Pi → Arduino | USB 시리얼 (115200) | 컨베이어·서보 명령, 상태 응답 |
| Raspberry Pi → MFC | HTTP MJPEG | CCTV 8081, 색 검사 영상 8080 |

## 맡은 부분

### 컨베이어 구동

하드웨어 담당 3명이 같이 상품 투입부를 만들었고, 모터 드라이버, RGB LED, 비상정지 버튼은 제가 아두이노에 직접 연결했습니다.
DIR 핀으로 방향을 정하고, `micros()`로 직전 전환 이후 140μs 이상 지났는지 확인해 PUL 출력을 바꿉니다. HIGH와 LOW를 한 번씩 거치는 한 주기는 최소 280μs입니다.
가동 중에는 LED가 초록, 멈추면 빨강으로 바뀌고, 상태는 시리얼로 라즈베리파이에 보냅니다.

<p align="center">
  <img src="docs/images/circuit.png" width="560" alt="컨베이어 구동과 비상정지 회로">
</p>

### 비상정지와 재가동

제어 경로(MFC → TCP → 라즈베리파이 → 시리얼 → 아두이노)를 연결하고, 아두이노 쪽 명령 처리와 비상정지를 구현했습니다.

| 명령 | 동작 |
|---|---|
| `!` | 정지 |
| `?` | 상태 조회 |
| `R,<정지번호>` | 버튼 해제가 확인되고 현재 정지번호와 일치할 때 실행 |

비상정지 버튼은 NC(평상시 닫힘)로 연결해, 버튼을 누르거나 선이 빠지면 입력이 HIGH가 되어 멈춥니다.
버튼을 뗀 상태가 30ms 이어지면 해제로 처리합니다. 정지 상태는 유지되고 MFC에서 새 실행 명령을 받아야 다시 움직입니다.
정지할 때마다 번호를 올려 이전 실행 요청이 늦게 도착해도 거절합니다. 실제 버튼으로는 해제 후에도 정지가 유지되고 새 실행 명령을 받으면 다시 움직이는 것을 확인했습니다.

**전원 투입 시 동작**　초기화할 때 정지 입력이 없으면 자동으로 가동합니다. 아래 흐름은 운전 중 정지한 뒤의 재가동 조건입니다.

```
버튼 누름        → 정지, 정지번호 +1
버튼 뗌          → 계속 정지
예전 번호로 실행  → 거부 (ERR,STALE_START)
현재 번호로 실행  → 재가동
```

<p align="center">
  <img src="docs/images/estop-button.png" width="336" alt="비상정지 버튼">
</p>

### CCTV 연동

라즈베리파이에서 OpenCV로 USB 카메라 영상을 받아 MJPEG 스트림으로 내보냅니다.
MFC에서는 별도 스레드가 WinHTTP로 스트림을 받아 JPEG 프레임을 잘라 내고, 화면에는 가장 최근 프레임만 GDI+로 그립니다.
CCTV 탭에 들어가면 받기 시작하고, 나가면 멈춥니다. 연결이 끊기면 1.2초 뒤 다시 연결을 시도합니다.

<p align="center">
  <img src="docs/images/cctv-tab.png" width="361" alt="MFC CCTV 탭">
</p>

## 문제 해결

### 비상정지 해제 후 재가동 조건
- **문제**: 처음에는 비상정지 버튼을 누르면 멈추고 풀면 바로 다시 돌도록 만들었는데, 버튼을 풀자마자 컨베이어가 움직이면 위험할 수 있고, 정지 전에 보낸 실행 명령이 늦게 도착하면 원하지 않아도 다시 돌 수 있음
- **해결**: 버튼을 풀어도 정지 상태를 유지하고, MFC에서 새 실행 명령을 보내야 재가동하도록 변경. 정지할 때마다 정지번호를 갱신해 정지 전에 보낸 실행 명령을 차단하고, 버튼이 눌려 있는 동안에는 실행 명령을 거부

### CCTV 영상 수신 중 MFC 화면 응답 지연
- **문제**: 영상 수신을 UI 스레드에서 하면 데이터를 기다리는 동안 화면 갱신과 버튼·탭 조작이 늦어짐
- **해결**: 작업 스레드에서 MJPEG를 받아 JPEG 프레임을 잘라 내고 `PostMessage()`로 화면 갱신만 요청. UI는 최신 프레임만 그리고, 이미 갱신 알림이 대기 중이면 추가 알림은 보내지 않음

## 파일 구성

```
src/
├── mfc/
│   ├── CctvReceiver.cpp / .h   # MJPEG 수신, 프레임 추출, 재연결
│   └── MjpegBuffer.h           # JPEG 프레임 경계 찾기
└── raspberry_pi/
    └── cctv_server.py          # 카메라 영상을 MJPEG로 송출
excerpt/
└── conveyor_estop.ino          # 컨베이어 구동, 비상정지, 상태 LED
```

`excerpt/conveyor_estop.ino`는 팀원들과 같이 쓰던 아두이노 파일에서 제가 짠 부분만 옮겨 온 것이라 이것만으로는 빌드되지 않습니다.

사용 기술: C++, MFC, WinHTTP, GDI+, Python, OpenCV, Raspberry Pi, Arduino Mega

<!-- 시연 영상 링크 넣을 곳 -->
