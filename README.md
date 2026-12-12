# 화장품 제품 정보를 활용한 고평점 여부 예측

## 1. 프로젝트 개요

이 프로젝트는 화장품 제품의 기본 정보를 바탕으로 해당 제품이 **고평점 제품인지 일반 평점 제품인지 분류**하는 머신러닝 프로젝트이다.

Ecommerce Cosmetic Products 데이터셋을 사용하여 여러 분류 모델의 성능을 비교하고, 가격의 제곱 특성을 추가하는 특성공학을 적용해 성능 변화를 확인하였다.

- **분석 문제:** 화장품 제품 정보 기반 고평점 여부 이진 분류
- **목표 변수:** `high_rating`
- **고평점 기준:** 평점 4.0 이상
- **일반 평점 기준:** 평점 4.0 미만

## 2. 데이터셋

- **데이터셋:** Ecommerce Cosmetic Products Dataset
- **출처:** [GitHub - Ecommerce Cosmetic Products Dataset](https://github.com/Adieltheanalyst/Ecommerce-cosmetic-dataset)
- **원본 데이터 크기:** 12,615행 × 15열
- **전처리 후 데이터 크기:** 10,422행
- **입력 특성:** 10개
- **목표 변수:** `high_rating`

### 원본 데이터 파일 변환

- **최초 제공 파일:** `ecommerce_cosmetic_dataset.xlsx`
- **변환 파일:** `ecommerce_cosmetic_dataset.csv`
- **변환 목적:** Google Colab에서 Pandas의 `read_csv()` 함수를 이용해 데이터를 불러오기 위해 CSV 형식으로 변환
- **변환 방법:** Excel 파일을 열어 CSV UTF-8 형식으로 다른 이름으로 저장

변환한 CSV 파일을 이후 데이터 분석 및 머신러닝 모델 학습에 사용하였다.

### 입력 특성

| 구분 | 변수 |
|---|---|
| 수치형 | `price` |
| 범주형 | `website`, `country`, `category`, `subcategory`, `brand`, `form`, `type`, `color`, `size` |

`rating`은 목표 변수 `high_rating`을 생성하는 데 사용했으며 입력 특성에서는 제외했다. `product_name`, `noofratings`, `title_href` 등도 입력 특성에 포함하지 않았다.

## 3. 데이터 전처리

1. `rating`을 숫자형으로 변환
2. 평점이 1~5 범위인 데이터만 사용
3. 중복 데이터 제거
4. 평점 4.0 이상이면 1, 4.0 미만이면 0으로 `high_rating` 생성
5. 훈련 데이터의 중앙값을 이용해 가격 결측치 처리
6. 범주형 결측치 처리
7. Logistic Regression, Decision Tree, Random Forest에는 원핫 인코딩 적용
8. Logistic Regression에는 StandardScaler를 이용한 표준화 적용
9. CatBoost에는 범주형 변수를 범주형으로 지정하여 전달

### 목표 변수 분포

| 구분 | 데이터 수 | 비율 |
|---|---:|---:|
| 고평점 (1) | 8,042 | 77.16% |
| 일반 평점 (0) | 2,380 | 22.84% |
| 합계 | 10,422 | 100% |

### 학습 및 테스트 데이터 분리

- 훈련 데이터: 8,337개 (80%)
- 테스트 데이터: 2,085개 (20%)
- 분리 방식: `train_test_split`
- `random_state=42`
- `stratify=y`를 적용하여 클래스 비율 유지

## 4. 적용한 머신러닝 모델

동일한 훈련/테스트 분할을 바탕으로 네 가지 분류 모델을 비교하였다.

| 모델 | 주요 설정 |
|---|---|
| Logistic Regression | `max_iter=1000` |
| Decision Tree | `max_depth=10`, `random_state=42` |
| Random Forest | `n_estimators=100`, `random_state=42` |
| CatBoost | `iterations=300`, `depth=6`, `learning_rate=0.05`, `random_seed=42` |

CatBoost는 범주형 변수를 직접 지정하여 학습했고 나머지 세 모델에는 원핫 인코딩된 데이터를 사용했다.

## 5. 모델 성능 비교

테스트 데이터 2,085개를 대상으로 Accuracy와 Macro F1을 비교했다.

| 모델 | Accuracy | Macro F1 |
|---|---:|---:|
| Logistic Regression | 82.01% | 72.88% |
| Decision Tree | 85.76% | 77.88% |
| Random Forest | 87.15% | 79.95% |
| CatBoost | 87.72% | 80.88% |

네 모델 중 CatBoost가 가장 높은 Accuracy와 Macro F1을 기록했다.

## 6. 특성공학 및 최종 모델 선택

기존 Random Forest의 성능을 개선하기 위해 `price`를 이용한 2차 특성을 추가하였다.

- `PolynomialFeatures(degree=2, include_bias=False)`를 사용
- 가격의 제곱 특성인 `price_squared` 추가
- 기존 입력 특성 4,563개에서 4,564개로 증가
- 기존 Random Forest와 특성공학 적용 Random Forest의 Macro F1 비교

### 특성공학 적용 전후 비교

| 모델 | Accuracy | Macro F1 |
|---|---:|---:|
| 기존 Random Forest | 87.15% | 79.95% |
| 특성공학 적용 Random Forest | **88.25%** | **81.69%** |

Macro F1이 더 높게 나타난 **특성공학 적용 Random Forest를 최종 모델로 선택**했다.

## 7. 최종 모델 평가

최종 모델의 테스트 데이터 평가 결과이다.

| 평가 지표 | 일반 평점 (0) | 고평점 (1) |
|---|---:|---:|
| Precision | 0.82 | 0.90 |
| Recall | 0.62 | 0.96 |
| F1-score | 0.71 | 0.93 |
| Support | 476 | 1,609 |

- **Accuracy:** 88.25%
- **Macro F1:** 81.69%

최종 모델은 고평점 제품을 비교적 높은 재현율(0.96)로 분류했다. 반면 일반 평점 제품의 재현율은 0.62로, 두 클래스의 분류 성능에는 차이가 있었다.

## 8. 특성 중요도

최종 Random Forest 모델의 `feature_importances_`를 이용해 상위 10개 특성을 확인했다.

| 순위 | 특성 | 중요도 |
|---:|---|---:|
| 1 | `price_squared` | 0.076128 |
| 2 | `price` | 0.071915 |
| 3 | `category_face` | 0.060866 |
| 4 | `type_Combination, Dry, Normal, Oily` | 0.028606 |
| 5 | `subcategory_concealer` | 0.023627 |
| 6 | `subcategory_blush` | 0.022733 |
| 7 | `color_No color` | 0.018461 |
| 8 | `website_Amazon` | 0.015838 |
| 9 | `size_30` | 0.014425 |
| 10 | `type_all` | 0.012280 |

가격의 제곱 특성과 가격이 높은 중요도를 보였다. 다만 특성 중요도는 모델의 예측에 활용된 정도를 나타내며, 해당 특성이 평점에 직접적인 원인이라는 의미는 아니다.

## 9. 결론 및 한계

### 결론

- 네 가지 모델을 비교한 결과 CatBoost가 기본 모델 비교에서 가장 높은 성능을 보였다.
- 가격의 제곱 특성을 추가한 Random Forest는 Accuracy 88.25%, Macro F1 81.69%를 기록했다.
- 기존 Random Forest보다 특성공학 적용 모델의 Accuracy와 Macro F1이 모두 향상되어 최종 모델로 선택했다.

### 한계

- **데이터 불균형:** 고평점 데이터가 약 77.16%로 일반 평점 데이터보다 많다.
- **입력 정보의 한계:** 제품 기본 정보만 사용했으며 리뷰 내용이나 소비자의 실제 만족도는 분석하지 않았다.
- **이진 분류의 한계:** 평점을 4.0 기준으로 두 그룹으로 나누어 세부적인 평점 차이를 반영하지 못한다.
- **일반화의 한계:** 하나의 데이터셋과 하나의 훈련/테스트 분할을 사용했으므로 다른 쇼핑몰이나 데이터에서도 같은 성능이 나온다고 단정할 수 없다.

### 향후 개선 방향

- 클래스 불균형을 고려한 학습 방법 적용
- 리뷰 텍스트와 추가적인 제품 정보 활용
- 다양한 데이터셋과 분할 조건에서 성능 검증

## 10. 실행 환경 및 재현 방법

### 10-1. 실행 환경

- **언어:** Python
- **실행 환경:** Google Colab / Jupyter Notebook
- **주요 라이브러리:** `pandas`, `numpy`, `matplotlib`, `seaborn`, `scikit-learn`, `catboost`

본 프로젝트는 Google Colab 환경에서 실행하도록 작성하였다.

### 10-2. 실행 전 준비

1. GitHub 저장소에 접속한다.
2. `기계학습실습_25011405_이채은_기말과제.ipynb` 파일을 다운로드한다.
3. `data` 폴더에 있는 `ecommerce_cosmetic_dataset.csv` 파일을 다운로드한다.
4. [Google Colab](https://colab.research.google.com/)에 접속한다.
5. 다운로드한 `.ipynb` 파일을 Colab에 업로드하여 연다.

### 10-3. 데이터 업로드 및 불러오기

1. 노트북의 첫 번째 코드 셀을 실행한다.
2. 데이터 업로드 창이 나타나면 다운로드한 `ecommerce_cosmetic_dataset.csv` 파일을 선택한다.
3. 업로드가 완료되면 코드에서 CSV 파일을 자동으로 읽어온다.
4. 데이터의 크기와 상위 데이터를 출력하여 정상적으로 불러와졌는지 확인한다.

※ 노트북은 `google.colab.files.upload()`를 사용하므로 실행할 때마다 데이터 파일을 직접 선택해야 한다.

### 10-4. 라이브러리 설치

노트북의 CatBoost 설치 셀을 실행한다.

```python
!pip install catboost
```

설치가 완료되면 다음 셀부터 순서대로 실행한다.

### 10-5. 노트북 실행 순서

본 노트북은 총 19개의 단계로 구성되어 있으며, Google Colab에서 첫 번째 코드 셀부터 마지막 코드 셀까지 순서대로 실행한다.

1. **라이브러리 불러오기**
   - NumPy, Pandas, Matplotlib, Seaborn 및 Scikit-learn 라이브러리 불러오기
   - Google Colab 파일 업로드 기능을 이용하여 CSV 데이터 불러오기

2. **데이터 확인**
   - 데이터 크기 및 구조 확인
   - 데이터 타입, 결측치, 중복 데이터 확인
   - 기초 통계량 확인

3. **데이터 정리 및 정답 만들기**
   - 평점 데이터를 숫자형으로 변환
   - 평점 1~5 범위의 데이터만 사용
   - 중복 데이터 제거
   - 평점 4.0 이상은 1, 미만은 0으로 설정하여 `high_rating` 생성

4. **데이터 분포 확인**
   - 전체 평점 분포 시각화
   - 고평점 및 일반 평점 데이터 분포 시각화

5. **입력 데이터와 정답 데이터 나누기**
   - 10개의 제품 정보를 입력 특성(X)으로 지정
   - `high_rating`을 정답 데이터(y)로 지정

6. **훈련 데이터와 테스트 데이터 나누기**
   - 훈련 데이터 80%, 테스트 데이터 20% 분리
   - `random_state=42`, `stratify=y` 적용

7. **결측치 처리**
   - 가격 결측치는 훈련 데이터의 중앙값으로 처리
   - 범주형 변수 결측치는 훈련 데이터의 최빈값으로 처리
   - CatBoost용 원본 데이터 별도 복사

8. **범주형 데이터 숫자로 변환**
   - 범주형 변수에 원-핫 인코딩 적용
   - 훈련 데이터와 테스트 데이터의 열 구성을 동일하게 맞춤

9. **표준화**
   - `StandardScaler`를 이용하여 입력 데이터 표준화
   - 훈련 데이터로 학습하고 테스트 데이터에 동일한 변환 적용

10. **Logistic Regression**
    - 모델 학습 및 예측
    - Accuracy와 분류 결과 확인

11. **Decision Tree**
    - 모델 학습 및 예측
    - Accuracy와 분류 결과 확인

12. **Random Forest**
    - 모델 학습 및 예측
    - Accuracy와 분류 결과 확인

13. **CatBoost**
    - CatBoost 라이브러리 설치
    - 범주형 변수와 가격의 결측치 처리
    - 모델 학습 및 예측
    - Accuracy와 분류 결과 확인

14. **모델별 성능 비교**
    - 네 가지 모델의 Accuracy와 Macro F1 계산
    - 모델별 성능 비교표 출력

15. **모델 성능 그래프**
    - Accuracy 비교 그래프 생성
    - Macro F1 비교 그래프 생성

16. **특성공학: 가격의 제곱 특성 추가**
    - `PolynomialFeatures`를 이용하여 가격의 2차 특성 생성
    - `price_squared` 특성 추가
    - 특성공학 적용 Random Forest 학습 및 평가
    - 기존 Random Forest와 성능 비교

17. **최종 모델 선택 및 성능 비교**
    - 기존 Random Forest와 특성공학 적용 Random Forest 비교
    - Macro F1이 더 높은 모델을 최종 모델로 선택

18. **최종 모델의 혼동행렬 확인**
    - 최종 모델의 혼동행렬 시각화
    - 클래스별 Precision, Recall, F1-score 확인

19. **최종 모델 특성 중요도 확인**
    - 최종 Random Forest의 특성 중요도 계산
    - 중요도가 높은 상위 10개 특성 출력 및 시각화

### 10-6. 실행 결과 확인

모든 셀을 순서대로 실행하면 다음 결과를 확인할 수 있다.

- 데이터 전처리 및 클래스 분포
- 네 가지 모델의 Accuracy 및 Macro F1
- 모델별 성능 비교표와 그래프
- 특성공학 적용 전후 성능 비교
- 최종 모델 선택 결과
- 최종 모델의 혼동행렬 및 분류 성능
- 상위 10개 특성 중요도

실행 중 오류가 발생하면 CSV 파일이 정상적으로 업로드되었는지 확인하고, 런타임을 초기화한 후 첫 번째 셀부터 순서대로 다시 실행한다.

## 11. 파일 구성

프로젝트 저장소는 다음과 같은 구조로 구성되어 있다.

```text
cosmetic-rating-classification/
├── README.md
├── 기계학습실습_25011405_이채은_기말과제.ipynb
└── data/
    └── ecommerce_cosmetic_dataset.csv
```

- `README.md`: 프로젝트 소개, 데이터셋 설명 및 실행 방법
- `기계학습실습_25011405_이채은_기말과제.ipynb`: 데이터 전처리, 모델 학습 및 평가를 수행하는 Jupyter Notebook
- `data/ecommerce_cosmetic_dataset.csv`: 분석에 사용한 원본 데이터셋
```
