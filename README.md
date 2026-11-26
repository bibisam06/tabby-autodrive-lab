# 🐾 Tabby - AutoDrive - Lab

> 이 레포는 팀 레포 [tabby-bibi/tabby-autodrive-lab](https://github.com/tabby-bibi/tabby-autodrive-lab)의 포크입니다. 포트폴리오용으로 README를 정리하고 일부 오류를 수정했습니다.

Raspberry Pi 4 기반 RC카에서 **카메라로 차선을 따라 달리고, 초음파 센서로 장애물을 피하는** 자율주행 실험 프로젝트입니다.

---

## 📅 진행 과정

| 기간 | 내용 |
|---|---|
| 2025.04 – 06 (임베디드시스템 과목) | Canny + Hough, HSV 흰/검 마스크로 차선 인식을 시도했으나 조명에 따라 불안정해, 마감에 맞춰 CNN 주행 모델로 과제 완성 |
| 2025.08 (방학) | 규칙 기반 차선 인식을 다시 구현(카메라 노출·화이트밸런스 고정 + 그레이스케일 히스토그램)해 실차 주행 테스트, 초음파 센서 기반 장애물 감지·회피 추가 |

---

## 👥 Team Tabby

| 이름 | 역할 | 담당 |
|---|---|---|
| 정한비 ([bibisam06](https://github.com/bibisam06)) | 🧠 Software | - Raspberry Pi 4 기반 Python 프로젝트 구조 설계<br>- PiCamera2 + OpenCV 차선 인식 (하단 ROI · 그레이스케일 열 히스토그램)<br>- 카메라 자동 노출·화이트밸런스 해제 및 노출·게인 고정<br>- HC-SR04P 초음파 센서 제어, 이상치 필터, 히스테리시스 기반 장애물 판단<br>- HSV 검은색 마스크 기반 장애물 회피 방향 결정<br>- camera · sensor · lane_detection 모듈 통합 |
| 곽태영 ([asdqwe9501](https://github.com/asdqwe9501)) | 🤖 딥러닝 & Hardware | - CNN 주행 모델 및 차량(모터) 제어 (`drive_model.py`)<br>- 실시간 이미지 데이터 저장, Google Colab 학습 파이프라인 구성<br>- 향후 MCU 기반 기기 확장 검토 |

---

## 🛠️ Tech Stack

- Raspberry Pi 4 (Linux), PiCamera2
- Python, OpenCV, RPi.GPIO
- 센서: **HC-SR04P 초음파 센서** (최종 사용)
  - VL53L0X(I2C 레이저 ToF)도 함께 시험했으나 초음파 센서 하나로 단순화 (2025.08.15)
  - EAI Radar 센서는 연동을 계획했으나 붙이지 못함
- Google Colab + TensorFlow/Keras (CNN 학습)

---

## 📁 구조

```
camera/          PiCamera2 초기화, AE·AWB 해제, 노출(10ms)·게인 고정
lane_detection/  하단 50% ROI, 열 방향 히스토그램
sensor/          HC-SR04P 거리 측정(40ms 타임아웃), 이상치 필터, 30/35cm 히스테리시스, 검은색 장애물 검출
main.py          차선 주행 + 장애물 회피 통합 메인 루프
drive_model.py   CNN 주행 모델 및 모터 제어 (팀원)
```

## ▶️ 실행

```bash
python main.py
```

> `main.py`의 모터 호출(`motor.turn_left()` 등)은 차선 인식·센서 판단 부분만 단독으로 테스트하기 위해 주석 처리해 둔 상태입니다. 실차 주행 시에는 주석을 해제해 모터 제어와 연결합니다.

---

## 🧩 문제 해결 기록

1. **차선 인식 방식**: Canny + Hough → HSV 흰/검 마스크 → 하단 ROI 그레이스케일 히스토그램으로 단순화
2. **조명에 따른 색 변화**: 자동 화이트밸런스·노출 때문에 같은 차선이 다르게 보임 → AE·AWB 해제, 노출·게인 고정
3. **에코 무응답 시 루프 정지**: 에코 대기에 40ms 타임아웃
4. **경계 거리에서 판단 깜빡임**: 범위·급변 값 제거 + 최근 5개 중앙값, 30cm 진입 / 35cm 해제 히스테리시스

## ⚠️ 한계

- 조향 모터 회전각이 제한적이라 곡선 구간에서 충분히 꺾지 못함
