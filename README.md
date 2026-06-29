# RnD_AirSen-mist-diffuser(2024.07.08~08.02)
# AirSen
**PIR 모션 감지 자동 분무 장치**

> PIR 센서로 사람을 감지하면 가습기 모듈이 자동으로 분무하는 충전식 장치.
> Arduino Nano 기반으로 센서·릴레이 구동·충전 전원부를 한 보드에 통합 설계했습니다.

<img src="https://github.com/user-attachments/assets/8e9be0fd-151d-4025-951a-4a34b5284713" alt="3D 뒷면" width="20%">

## 개요
PIR 센서가 사람의 움직임을 감지하면 릴레이가 가습기 모듈을 작동시켜
미스트를 분무하는 자동 장치입니다. 충전 모듈과 배터리를 내장해
유선 연결 없이 동작하는 무선 장치로 설계했습니다.

## 구성
- **메인 컨트롤러**: Arduino Nano
- **센서**: PIR 모션 센서 (SR602)
- **구동부**: 릴레이(K1) + 트랜지스터(2N2222)로 가습기 모듈 제어
- **신호 절연**: PC817 옵토커플러
- **전원**: 충전 모듈(USB-C) + 배터리, 충전식 무선 구성
- **표시**: 동작 LED
- **설계 툴**: Altium Designer

## 동작 흐름
PIR 센서 사람 감지 → Arduino Nano 신호 처리 →
옵토커플러·트랜지스터 → 릴레이 ON → 가습기 모듈 분무

## 완성된 보드

| 앞면 (3D) | 뒷면 (3D) |
|:---:|:---:|
|<img src="https://github.com/user-attachments/assets/8e9be0fd-151d-4025-951a-4a34b5284713" alt="3D 뒷면" width="100%">  | <img src="https://github.com/user-attachments/assets/99260edb-0532-4885-8eb2-c5a99553ade2" alt="PCB 레이아웃" width="100%"> | |

## 설계 과정

1. 회로 설계 (스키매틱) — Nano, PIR, 릴레이 구동부, 충전 전원부
2. PCB 레이아웃 — 반원형 외형, 양면 라우팅
3. 3D 뷰로 부품 배치·풋프린트 검증

| 회로 설계 (Schematic) | PCB 레이아웃 |
|:---:|:---:|
| <img src="https://github.com/user-attachments/assets/6a020475-9110-4d93-9f4d-337df9fb611b" alt="스키매틱" width="100%"> | <img src="https://github.com/user-attachments/assets/2b686f7c-4229-411c-aaba-acb05f96a7a8" alt="3D 앞면" width="100%">

## 회고
- 센서 입력 → 릴레이 부하 제어까지 신호/전원 분리 설계 (옵토커플러 적용)
- 충전 모듈·배터리 내장으로 무선 동작 구현
- 반원형 커스텀 외형으로 케이스 일체 설계 고려
