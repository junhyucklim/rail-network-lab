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


## 2026-12-29 현장 역사: 라우터를 넣으면 VLAN 분리만으로 충분할까

도구: Cisco Packet Tracer

### 구성

12월 27일 구성에 라우터(2911, ST-R1)를 추가하고, 스위치와 트렁크 한 줄로 연결했습니다.

| 라우터 인터페이스 | VLAN | 주소 |
|---|---|---|
| G0/0.40 | 40 (운행 설비) | 10.30.40.1/26 |
| G0/0.60 | 60 (CCTV) | 10.30.60.1/25 |

### 결과

| 번호 | 조건 | 출발 → 도착 | 예상 | 결과 |
|---|---|---|---|---|
| 1 | ACL 없음 | CCTV1 → TRAIN | 실패 | 성공 |
| 2 | G0/0.60 in에 ACL 적용 | CCTV1 → TRAIN | 성공 | 실패 (Destination host unreachable) |
| 3 | G0/0.60 in에 ACL 적용 | TRAIN → CCTV1 | 실패 | 실패 (Request timed out) |

시험 후 `show access-lists`의 deny 누적 수는 16이었습니다.

### 알게 된 것

1번에서 패킷은 CCTV1 → 스위치 → 라우터 → 스위치 → TRAIN 순서로 지나갔습니다. 라우터가 VLAN 60과 40 사이를 이어 주므로, VLAN을 나누는 것만으로는 접근을 막을 수 없습니다.

2번은 CCTV1의 요청이 라우터에 들어오면서 버려졌습니다.

3번은 요청이 CCTV1까지 갔지만, CCTV1의 응답이 G0/0.60으로 들어오다가 버려졌습니다. 이 ACL은 먼저 보낸 요청과 그에 대한 응답을 구분하지 않습니다.

### 조치

```
ip access-list extended CCTV-IN
 deny ip any any
interface GigabitEthernet0/0.60
 ip access-group CCTV-IN in
```

### 남은 문제

지금 규칙은 CCTV의 응답까지 모두 막습니다. 본사 서버가 영상을 가져오려면 그 응답만 허용하는 줄이 필요합니다. 본사망을 만들 때 추가하고 다시 시험합니다.
