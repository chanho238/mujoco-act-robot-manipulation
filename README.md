![MuJoCo에 구성한 OMY 로봇팔과 작업대, 초록색 공, 파란색 목표 트레이](04_act_eval_pick_and_place/records/figures/pick_place_environment.png)

# OMY 로봇팔의 ACT 모방학습과 자율 조작 평가

**사람의 동작을 가장 가깝게 예측한 모델이 공도 가장 잘 옮길까?**

MuJoCo에서 ROBOTIS OMY 로봇팔을 키보드로 조작해 시범을 수집하고, LeRobot의 ACT(Action Chunking Transformer)로 서랍 열기와 공 옮기기를 학습했습니다. 공 옮기기에서는 검증 오차가 가장 작은 모델이 개발 평가 3회 중 1회만 성공했습니다. 시뮬레이터에서 작업을 끝까지 수행하는지도 확인해 모델을 선택했습니다.

| MuJoCo 자율 실행 | 성공 조건 | 결과 |
| --- | --- | ---: |
| [공 옮기기](04_act_eval_pick_and_place/results/pick_place_epoch_10_1793354296962094825.csv) | 공을 들어 트레이에 놓고 로봇팔이 물러난 뒤에도 공이 안정적으로 유지됨 | **26/30회** |
| [서랍 열기](04_act_eval_pick_and_place/results/cabinet_epoch_20_1793117981905376268.csv) | 서랍을 10.5cm 이상 열고 그리퍼를 편 채 손잡이에서 10cm 이상 떨어진 상태를 0.3초 유지 | **21/30회** |

[환경 구성](04_act_eval_pick_and_place/asset/scene_pick_place.xml) · [시범 수집](04_act_eval_pick_and_place/src/collect_data.py) · [ACT 학습](04_act_eval_pick_and_place/src/train.py) · [자율 실행](04_act_eval_pick_and_place/src/test.py) · [평가 기록](04_act_eval_pick_and_place/records/analysis/results_summary.json)

## 공 옮기기에서 가장 어려웠던 단계

공을 옮길 작업대와 트레이를 MJCF로 구성하고, 공이 자유롭게 움직이도록 설정했습니다. 키보드로 수집한 **학습 시범 30개와 검증 시범 5개**를 분리했습니다. 정책은 손목 카메라 영상, 관절각 6개와 그리퍼 상태를 입력받아 앞으로 수행할 여러 동작을 한 번에 예측합니다. 공의 실제 좌표는 성공 판정에 사용하며 정책 입력에서는 제외했습니다.

[성공 판정 코드](04_act_eval_pick_and_place/src/pick_place.py)는 양쪽 손가락의 접촉과 들어 올리기를 먼저 기록합니다. 이후 공이 트레이 안에 있고, 그리퍼를 열어 공에서 8cm 이상 물러났으며, 공의 속도가 초당 5cm 미만인 상태가 0.5초 동안 이어져야 성공입니다.

![공 옮기기 30회의 종료 시간과 양측 접촉, 들기, 트레이 배치, 작업 완료 단계별 횟수](04_act_eval_pick_and_place/records/figures/manual_formal_results.png)

**30회 모두 양쪽 손가락이 공에 닿았지만, 4회는 공을 충분히 들어 올리지 못했습니다.** 들기에 성공한 26회는 모두 배치와 후퇴까지 마쳤습니다.

### 검증 오차와 작업 성공률로 모델 고르기

시범에 기록된 행동을 얼마나 가깝게 예측했는지는 평균 절대 오차(MAE)로, 로봇팔이 스스로 작업을 끝냈는지는 성공 횟수로 측정했습니다.

| 학습 시점 | 검증 행동 MAE (rad) ↓ | 개발 평가 성공 |
| --- | ---: | ---: |
| 10 epoch · 최종 선택 | 0.02516 | **3/3** |
| 11 epoch | **0.02449** | 1/3 |
| 15 epoch | 0.02592 | **3/3** |
| 20 epoch | 0.16064 | 0/3 |

개발 평가에서 세 번 모두 성공한 두 후보 중 검증 오차가 더 작은 10 epoch 모델을 선택했습니다. 최종 평가에서는 초기 위치를 뽑는 시드를 2020에서 3020으로 바꾸고, 같은 범위 안에서 공 위치를 다시 정해 30회 실행했습니다. 결과는 이 시뮬레이션 조건에 한정되며 실물 로봇과 학습 범위 밖의 배치는 검증하지 않았습니다.

[학습 기록](04_act_eval_pick_and_place/records/training/pick_place_joint/training_metrics.csv) · [최종 평가 설정](04_act_eval_pick_and_place/results/pick_place_epoch_10_1793354296962094825.json) · [초기 위치별 성공과 실패](04_act_eval_pick_and_place/records/figures/manual_evaluation_positions.png)

## 서랍 열기 동작을 관절각과 손끝 좌표로 비교하기

<table>
  <tr>
    <td align="center"><img src="docs/drawer_wrist_ep14.gif" width="220" alt="손목 카메라 시범 (x_plus)"/><br/><sub>서랍 위치: x_plus</sub></td>
    <td align="center"><img src="docs/drawer_wrist_ep15.gif" width="220" alt="손목 카메라 시범 (y_minus)"/><br/><sub>서랍 위치: y_minus</sub></td>
    <td align="center"><img src="docs/drawer_wrist_ep16.gif" width="220" alt="손목 카메라 시범 (diagonal)"/><br/><sub>서랍 위치: diagonal</sub></td>
  </tr>
</table>

위 GIF는 다섯 가지 서랍 배치 중 세 곳에서 **사람이 키보드로 조작한 시범**을 손목 카메라로 본 장면입니다.

행동 표현을 비교하는 실험에서는 시범 3개를 두 방식으로 표현했습니다. 같은 프레임에서 순기구학으로 손끝 위치와 회전을 계산해, 영상과 동작 순서는 그대로 두고 좌표 표현만 바꿨습니다. 시범 2개로 학습하고 1개로 검증했습니다.

| 행동 표현 | 말단 위치 오차 ↓ | 회전 오차 ↓ | 그리퍼 명령 오차 ↓ |
| --- | ---: | ---: | ---: |
| 관절공간 · 관절각과 그리퍼 | 32.72 mm | 3.82° | **0.050** |
| 작업공간 · 말단 위치, 회전과 그리퍼 | **28.13 mm** | **0.059°** | 0.068 |

세 학습 시드의 평균입니다. 두 모델의 출력을 같은 말단 좌표계에서 비교하자 작업공간 모델은 위치와 회전에서, 관절공간 모델은 그리퍼 제어에서 오차가 더 작았습니다. 이 표는 기록된 시범에 대한 예측 오차입니다. 상단의 서랍 열기 21/30회는 관절공간 정책을 별도로 실행한 결과입니다.

[데이터 변환](03_act_joint_vs_workspace/src/make_paired.py) · [오차 계산](03_act_joint_vs_workspace/src/hw8_pose.py) · [시드별 결과](03_act_joint_vs_workspace/train/seed_repeat/20261022_160542_313720/seed_summary.json)

## 저장된 결과 확인하기

저장소 루트에서 Python 표준 라이브러리만으로 두 실험의 기록을 다시 집계할 수 있습니다.

```bash
python 04_act_eval_pick_and_place/src/summarize_results.py
python 03_act_joint_vs_workspace/src/repeat_seeds.py --collect-only
```

첫 명령은 시도별 성공 조건을 검사하고 평가 요약 JSON을 갱신합니다. 두 번째는 기존 학습 기록을 읽어 시드별 오차와 평균을 새 폴더에 저장합니다. 새로 학습하거나 정책을 실행하려면 해당 단계의 안내에 따라 시범 데이터와 가중치를 준비해야 합니다.

| 단계 | 구현 내용과 실행 안내 |
| --- | --- |
| [01 · 역기구학 제어](01_ik_vertical_motion/) | 손끝의 수평 위치를 유지하며 높이를 바꾸고 궤적 오차 확인 |
| [02 · 원격조작과 시범 수집](02_teleop_drawer_data_collection/) | 서랍 위치를 바꿔 가며 손목 영상과 상태·행동을 50 Hz로 기록 |
| [03 · 행동 표현 비교](03_act_joint_vs_workspace/) | 관절공간과 작업공간에서 학습률과 예측 동작 묶음 길이를 바꿔 검증 |
| [04 · 자율 실행과 실패 분석](04_act_eval_pick_and_place/) | 공 옮기기 환경 설계, 성공 조건 구현, 체크포인트 선정과 평가 |

Python 3.11 · MuJoCo · Pinocchio · LeRobot 0.3.3 · PyTorch 2.7.1 · OpenCV

수업에서 제공한 로봇 설정과 제어·학습 예제를 바탕으로 구현했습니다. 확장한 내용은 각 단계의 README에, ROBOTIS 모델과 참고 코드의 출처는 [NOTICE](NOTICE.md)에 정리했습니다.
