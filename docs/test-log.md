# 시험 기록

## 2026-12-27 현장 역사: 주소만 나누면 막을 수 있을까

도구: Cisco Packet Tracer

### 구성

스위치(2960) 1대에 PC 3대를 연결했습니다. PC가 CCTV와 열차 운행 설비 역할을 합니다.

| 이름 | 역할 | IP | 마스크 |
|---|---|---|---|
| CCTV1 | 카메라 | 10.30.60.11 | 255.255.255.128 |
| CCTV2 | 카메라 | 10.30.60.12 | 255.255.255.128 |
| TRAIN | 열차 운행 설비 | 10.30.40.11 | 255.255.255.192 |

### 결과

모두 CCTV1에서 ping을 4번씩 보냈습니다.

| 번호 | 조건 | 대상 | 결과 | 손실 |
|---|---|---|---|---|
| 1 | 원래 주소 | CCTV2 | 성공 | 0% |
| 2 | 원래 주소 | TRAIN | 실패 | 100% |
| 3 | CCTV1의 주소를 10.30.40.12로 변경 | TRAIN | 성공 | 0% |
| 4 | VLAN 분리 후 3번과 같은 조건 | TRAIN | 시험 예정 | - |

### 알게 된 것

2번이 실패한 이유는 TRAIN이 다른 망에 있고, 두 망을 이어줄 게이트웨이가 아직 없기 때문입니다.

3번에서는 CCTV1의 주소만 바꿨는데 TRAIN에 닿았습니다. 같은 스위치에 연결되어 있으면 주소를 나누는 것만으로는 접근을 막을 수 없습니다.

### 조치

스위치에서 VLAN을 나눴습니다.

| VLAN | 이름 | 포트 |
|---|---|---|
| 40 | TRAIN | Fa0/3 |
| 60 | CCTV | Fa0/1, Fa0/2 |

```
vlan 40
name TRAIN
vlan 60
name CCTV
interface range fa0/1-2
switchport mode access
switchport access vlan 60
interface fa0/3
switchport mode access
switchport access vlan 40
```
