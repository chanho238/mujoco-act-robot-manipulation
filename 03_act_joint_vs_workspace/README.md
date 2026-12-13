# 03 · 서랍 열기 ACT 학습: 관절공간 vs 작업공간

원격조작으로 수집한 서랍 열기 시범으로 ACT를 학습하고, 하이퍼파라미터 후보를 비교했습니다.
같은 시범을 **관절공간**과 **작업공간** 두 가지 행동 표현으로 학습해 차이를 분석했습니다.

## 실험 설계

| 구분 | 관절공간 | 작업공간 |
|---|---|---|
| state / action | 관절각 6 + 그리퍼 1 (7차원) | 말단 위치 3 + 회전 6 + 그리퍼 1 (10차원) |
| 데이터 | 원격조작 시범 3개 | 같은 시범을 순기구학(FK)으로 변환 |

- 수집 궤적 차이가 비교에 섞이지 않도록, 관절공간 시범 3개를 그대로 사용해 [순기구학으로 작업공간 데이터를 생성](src/make_paired.py)했습니다. 두 데이터셋은 총 2,659프레임으로, [변환 전후의 이미지 해시와 에피소드 길이](evidence/paired_manifest.json)가 일치합니다.
- 시범 2개는 학습, 1개는 검증에 사용했습니다.
- 후보: 기준 설정 / 학습률 감소(lr_low) / chunk size 확대(chunk50)
- 정규화 L1은 공간마다 차원과 통계가 달라 **공간 안의 설정 선택**에만 쓰고, **공간 간 비교**는 같은 말단 기준점(TCP)의 위치·회전 오차와 그리퍼 명령 오차로 통일했습니다(`src/hw8_pose.py`).

## 결과

- 두 공간 모두 학습률을 낮춘 설정(lr_low)에서 검증 오차가 가장 낮았습니다.
- 선택한 설정을 seed 3개로 반복해 비교한 결과, **위치·회전 오차는 작업공간이, 그리퍼 명령 오차는 관절공간이 더 작았습니다.**
- 검증 오차의 최저점이 학습 중간에 나타나는 경우가 있어, 마지막 step과 별개로 최저 검증 체크포인트를 보관했습니다.

| 행동 표현 | 말단 위치 오차 (mm) | 회전 오차 (°) | 그리퍼 명령 MAE |
| --- | ---: | ---: | ---: |
| 관절공간 | 32.72 ± 6.65 | 3.82 ± 1.08 | **0.050 ± 0.009** |
| 작업공간 | **28.13 ± 2.64** | **0.059 ± 0.016** | 0.068 ± 0.010 |

[시드별 원본 기록](train/seed_repeat/20261022_160542_313720/seed_summary.json)에서 각 시드의 검증 L1이 가장 낮은 체크포인트를 골라 평균과 표본 표준편차를 구했습니다. 같은 시범을 고정하고 학습 시드만 바꾼 결과입니다.

![검증 곡선](evidence/figures/validation_curves.png)
![seed 반복](evidence/figures/seed_curves.png)

### 한계

데이터가 시범 3개로 적고, 비교는 기록된 시범에 대한 오프라인 예측 오차입니다. [04의 자율 실행 평가](../04_act_eval_pick_and_place/)에서는 관절공간 정책으로 작업 성공률을 측정했습니다. 두 표현의 자율 실행 성공률을 직접 비교한 실험은 없습니다.

## 코드

| 파일 | 역할 |
|---|---|
| `src/collect_data.py` | 원격조작 수집 (`is_joint_space`로 공간 선택) |
| `src/make_paired.py` | 같은 시범의 FK 변환과 일치 검증 |
| `src/hw8_pose.py` | FK와 공통 좌표계 오차 계산 |
| `src/train_extended.py` | ACT 학습, 주기적 검증, loss·오차 그래프, 최저 검증 모델 저장 |
| `src/repeat_seeds.py`, `src/hw8_eval_common.py` | seed 반복 실행과 평균·표준편차 집계 |

## 실행 방법

### 저장된 결과만 집계하기

저장소 루트에서 다음 명령을 실행하면 기존 6개 학습 기록으로 표의 값을 다시 계산합니다. Python 표준 라이브러리만 사용하며, 결과는 `train/seed_repeat/` 아래에 새 폴더로 저장됩니다.

```bash
python 03_act_joint_vs_workspace/src/repeat_seeds.py --collect-only
```

### 시범 수집부터 다시 학습하기

별도 환경에서 저장소 루트를 기준으로 시작합니다. 마지막 명령은 조건이 일치하는 기존 학습 기록을 재사용합니다.

```bash
cd 03_act_joint_vs_workspace
pip install torch==2.7.1 torchvision==0.22.1 --index-url https://download.pytorch.org/whl/cpu
pip install -r requirements_minimal.txt
cd src
python collect_data.py          # dataset/cabinet_opening_joint 수집
python make_paired.py           # 작업공간 데이터 생성
python train_extended.py --space both --paired --suite --steps 1000 --eval-every 100 --val-frames 0
python repeat_seeds.py
```

학습 기록(`train/extended/paired/*`의 settings·summary·loss_log·그래프)은 포함되어 있으며, 원본 데이터와 모델 가중치는 용량 문제로 제외했습니다.
