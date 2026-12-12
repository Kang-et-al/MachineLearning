# 반도체 공정 센서 데이터를 활용한 품질검사 불합격 예측

SECOM 데이터에서 불합격 위험 점수를 산출하고, 한정된 재검사 용량에서 실제 불합격 포착 건수를 비교한다.

## 저장소 구성

```text
README.md
secom_submission_commented.ipynb
data/
├── secom.data
├── secom_labels.data
└── secom.names
```

## Google Colab에서 실행

1. [Google Colab](https://colab.research.google.com/)에서 **파일 → 노트 열기 → GitHub**를 선택한다. 이 저장소의 URL을 입력하고 `secom_submission_commented.ipynb`를 연다. 내려받은 노트북 파일은 **업로드** 탭으로도 열 수 있다.
2. **런타임 → 런타임 유형 변경**에서 하드웨어 가속기를 **없음(CPU)**으로 선택하고, **런타임 → 모두 실행**을 누른다.
3. 첫 셀이 필요한 모델 라이브러리 버전을 준비한다. 현재 실행 폴더에 `data/`의 원본 두 파일이 있으면 사용한다. GitHub에서 노트북만 열어 해당 파일이 없다면 UCI에서 동일한 원본을 자동으로 내려받는다.
4. 모두 실행(Run All)을 눌러 전체 코드를 실행한다.

## 주요 결과 확인

- 5회 확장창 검증의 평가 표본은 1,109건이며 불합격은 46건이다.
- 재검사 비율 30%에서 두 주기 모두 330건을 재검사할 때, 로지스틱 회귀는 불합격 22건을 포착하고 24건을 미포착했다.
- 재검사 비율 10~60%와 두 재검사 주기를 조합한 12개 조건에서, 무작위 선정 기대값 대비 로지스틱 회귀의 불합격 포착 건수는 평균 39.3% 증가하고 미포착 건수는 평균 20.0% 감소했다.

## 실행 결과의 재현 범위

Colab 기본 CPU 런타임(Linux, Python 3.13.18)에서 전체 실행을 확인했다. UCI에서 자동으로 내려받은 두 원본 파일은 제출 데이터와 SHA-256이 일치했다. 고정 기준의 정확도 표, 로지스틱 회귀의 불합격 포착 결과와 결론 수치는 발표 결과와 일치했다.

XGBoost 두 설정은 같은 모델 라이브러리 버전에서도 차이가 있었다. Colab Linux에서 Python 3.12.3, NumPy 1.26.4, pandas 2.2.2, SciPy 1.13.1, scikit-learn 1.7.2, XGBoost 3.0.5로 맞춰 XGBoost의 5회 확장창 검증을 다시 실행했을 때도 아래 Colab 값이 나왔다.

| 모델 | Windows AP | Colab AP | Windows ROC AUC | Colab ROC AUC |
|---|---:|---:|---:|---:|
| XGBoost | 0.1451 | 0.1384 | 0.5894 | 0.5852 |
| 가중 XGBoost | 0.1680 | 0.1346 | 0.5935 | 0.5765 |

재검사 비율 40%의 매일 재검사에서는 Windows의 XGBoost 25건과 Colab의 가중 XGBoost 24건이 각각 가장 높았다. 노트북에 저장된 출력은 발표에 사용한 Windows CPU 결과이며, 셀을 실행하면 현재 런타임에서 재학습한 결과가 표시된다.

발표 수치를 다시 만들 때 사용한 환경은 Windows CPU, Python 3.12.3, NumPy 1.26.4, pandas 2.2.2, SciPy 1.13.1, scikit-learn 1.7.2, XGBoost 3.0.5, CatBoost 1.2.10이다.

## 데이터 출처

McCann, M. & Johnston, A. (2008). [SECOM](https://archive.ics.uci.edu/dataset/179/secom). UCI Machine Learning Repository. [DOI 10.24432/C54305](https://doi.org/10.24432/C54305) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

`secom.data`는 공정 측정값, `secom_labels.data`는 같은 행 순서의 검사 결과와 검사 시각, `secom.names`는 원본 설명이다.
