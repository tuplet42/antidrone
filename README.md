# On-Device Drone Detection

Raspberry Pi 4와 Coral Edge TPU를 활용한 온디바이스 드론 객체 탐지 프로토타입

## 1. Project Overview

제한된 연산 자원을 가진 임베디드 환경에서 딥러닝 기반 객체 탐지 모델의 학습, 경량화 및 하드웨어 가속기 배포를 경험하기 위해 진행한 개인 프로젝트입니다.

YOLOv8을 기반으로 드론 객체 탐지 모델을 학습하고, TensorFlow Lite 및 INT8 양자화를 통해 Edge TPU 환경에서의 모델 배포를 실험했습니다.

## 2. Hardware Prototype

![Hardware Prototype](docs/images/hardware_prototype.png)

- Raspberry Pi 4
- Raspberry Pi Camera
- Google Coral USB Accelerator

## 3. Tech Stack

| Category | Technology |
|---|---|
| Language | Python |
| Deep Learning | PyTorch, Ultralytics YOLOv8 |
| Computer Vision | OpenCV, Picamera2 |
| Model Optimization | INT8 Quantization |
| Inference Runtime | TensorFlow Lite |
| Hardware Accelerator | Coral Edge TPU |
| Edge Device | Raspberry Pi 4 |

## 4. Implementation

- YOLOv8 기반 커스텀 객체 탐지 모델 학습
- TensorFlow Lite 모델 변환
- INT8 양자화 및 Edge TPU 모델 컴파일 실험
- Raspberry Pi 카메라 영상 기반 객체 탐지
- 탐지 결과 시각화

## 5. Detection Result

![Detection Result](docs/images/detection_result.png)

카메라 영상 기반 드론 객체 탐지 및 Bounding Box 시각화 결과입니다.

## 6. Repository Structure

```text
antidrone/
├── docs/
│   └── images/
├── experiments/
├── notebooks/
│   ├── drone_train.ipynb
│   └── convert_pt_edgetputflite.ipynb
├── .gitignore
└── README.md
```

- `docs/`: 프로젝트 관련 이미지 및 자료
- `experiments/`: 기존 개발 과정에서 작성한 실험 코드
- `notebooks/`: 모델 학습 및 변환 과정

## 7. Project Status

본 저장소는 초기 프로토타입의 개발 및 실험 기록을 보존하고 있습니다.

기존 실험 코드는 작성 당시의 상태로 유지하고 있으며, 현재 실행 환경에서의 재현성은 추가 검증이 필요합니다.

모델 가중치 및 변환된 모델 파일은 저장소에 포함하지 않습니다.

## 8. Future Work

- 드론 객체 탐지 모델 재학습
- 모델별 정확도 및 추론 성능 비교
- 양자화에 따른 성능 변화 분석
- 임베디드 추론 환경 재검증
- 실험 코드 모듈화 및 재현성 개선
