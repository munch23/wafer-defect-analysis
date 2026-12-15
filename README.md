# Wafer Defect Analysis

WM-811K wafer bin map 데이터를 활용한 반도체 웨이퍼 불량 패턴 분류 및 신규 패턴 후보 탐지 프로젝트입니다.

## Project Overview

본 프로젝트는 웨이퍼 맵 이미지에서 알려진 불량 유형을 분류하고, 기존 분류 모델로 설명하기 어려운 패턴을 탐지·분석하는 것을 목표로 합니다.

전체 분석 흐름:

1. 데이터 탐색 및 전처리
2. ResNet18 기반 알려진 불량 유형 8종 분류
3. 특징 벡터 추출
4. One-Class SVM 기반 이상 패턴 탐지
5. DBSCAN 기반 탐지 데이터 군집화
6. 군집별 시각적 검토 및 신규 패턴 후보 분석

## Dataset

- Dataset: WM-811K
- Original file: `LSWMD.pkl`
- 원본 데이터는 용량 및 배포 조건을 고려해 이 저장소에 포함하지 않습니다.
- `Unknown` 라벨은 실제 신규 불량을 의미한다고 단정할 수 없습니다. 라벨 누락 또는 미분류 데이터일 가능성이 있으므로, 신규 패턴 후보는 별도의 분석과 검토를 통해 판단합니다.

## Known Defect Classes

모델의 분류 대상은 다음 8개 유형입니다.

- Center
- Donut
- Edge-Loc
- Edge-Ring
- Loc
- Near-full
- Random
- Scratch

## Current Model

- Architecture: ResNet18
- Input: 1-channel wafer map image
- Input size: 64 × 64
- Output classes: 8
- Best validation Macro F1: 0.8674
- Best epoch: 19

학습 데이터와 검증 데이터의 성능 차이가 관찰되어 과적합 가능성을 고려하고 있습니다. 최종 성능은 별도 Test set 평가 결과와 함께 보고할 예정입니다.

## Repository Structure

```text
wafer-defect-analysis/
├── README.md
├── requirements.txt
├── .gitignore
├── notebooks/
├── src/
├── models/
├── results/
└── data/
```

대용량 원본 데이터 및 로컬 환경에서 생성되는 모델 파일은 별도로 관리합니다.

## Environment

- Python 3.11
- PyTorch
- torchvision
- NumPy
- pandas
- scikit-learn
- Matplotlib
- Pillow
- Jupyter Notebook

## Research Note

본 프로젝트에서 이상 탐지 결과는 곧바로 새로운 공정 불량의 확정 증거가 아닙니다. 결과는 **신규 패턴 후보**로 표현하며, 기존 유형의 변형·복합 패턴·라벨 오류 가능성을 검토한 뒤 해석합니다.
