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

## 2026-12-30 현장 역사: 망을 하나 추가할 때 무엇을 확인해야 할까

도구: Cisco Packet Tracer

### 구성

스위치와 라우터 사이를 Fa0/24(100 Mbps)에서 Gi0/1(1 Gbps)로 옮기고, 전광판망과 관리망을 추가했습니다. 설계서의 CCTV 필요 대역폭 180 Mbps가 100 Mbps를 넘기 때문입니다.

| 이름 | 역할 | VLAN | 스위치 포트 | IP |
|---|---|---|---|---|
| DISPLAY | 안내 전광판 | 50 | Fa0/4 | 10.30.50.11/26 |
| ADMIN | 관리자 PC | 99 | Fa0/5 | 10.30.99.11/26 |
| Switch0 | 스위치 관리 주소 | 99 | - | 10.30.99.2/26 |

라우터에는 G0/0.50(10.30.50.1)과 G0/0.99(10.30.99.1)를 추가했습니다.

### 결과

| 번호 | 조건 | 출발 → 도착 | 예상 | 결과 |
|---|---|---|---|---|
| 1 | 선만 Gi0/1로 옮김 | TRAIN → 라우터 | 실패 | 응답 없음, 트렁크 목록 비어 있음 |
| 2 | Gi0/1을 트렁크로 설정한 직후 | TRAIN → 라우터 | - | 실패 (Request timed out) |
| 3 | 2번에서 기다린 뒤 | TRAIN → 라우터 | - | 성공 |
| 4 | 트렁크에 VLAN 50을 허용하지 않음 | DISPLAY → 라우터 | 실패 | 실패 (Request timed out) |
| 5 | 트렁크에 VLAN 50 허용, 전광판 ACL 없음 | DISPLAY → TRAIN | - | 성공 |
| 6 | 5번과 같은 조건 | DISPLAY → CCTV1 | - | 실패 |
| 7 | G0/0.50 in에 ACL 적용 | DISPLAY → TRAIN | 실패 | 실패 (Destination host unreachable) |
| 8 | 관리망 추가 | ADMIN → 라우터, 스위치 | 성공 | 성공 |
| 9 | 운행 설비 ACL 없음 | TRAIN → 스위치 관리 주소 | 실패 | 성공 |
| 10 | G0/0.40 in에 ACL 적용 | TRAIN → 스위치 관리 주소 | 실패 | 실패 (Destination host unreachable) |
| 11 | 10번과 같은 조건 | ADMIN → 스위치 관리 주소 | 성공 | 성공 |

### 알게 된 것

1번은 새 포트에 트렁크 설정이 없었습니다. 다만 이때 Simulation 모드였을 수 있어, ping 결과보다 비어 있는 트렁크 목록을 근거로 삼았습니다. 설정은 선이 아니라 포트에 붙어 있습니다.

2번은 `show interfaces trunk`에서 VLAN 40, 60이 허용되어 있었지만, STP 전달 상태인 VLAN은 none이었습니다. 포트가 열리기 전이었던 것으로 보이며, 기다린 뒤 성공했습니다.

4번은 트렁크 허용 목록에 VLAN 50이 없어서 실패했습니다.

5번과 9번은 출발하는 쪽 문에 ACL이 없어서 성공했습니다. 막는 규칙이 없으면 라우터는 모두 통과시킵니다.

그래서 망을 하나 추가할 때는 네 가지를 함께 확인해야 합니다: 스위치 포트의 VLAN, 트렁크 허용 목록, 라우터 서브인터페이스, ACL.

### 조치

스위치

```
interface GigabitEthernet0/1
 switchport mode trunk
 switchport trunk allowed vlan 40,50,60,99
interface FastEthernet0/24
 shutdown
interface Vlan99
 ip address 10.30.99.2 255.255.255.192
 no shutdown
ip default-gateway 10.30.99.1
```

라우터

```
ip access-list extended DISPLAY-IN
 deny ip any any
ip access-list extended TRAIN-IN
 deny ip any any
interface GigabitEthernet0/0.50
 ip access-group DISPLAY-IN in
interface GigabitEthernet0/0.40
 ip access-group TRAIN-IN in
```

### 남은 문제

현장 역사의 CCTV, 전광판, 운행 설비는 지금 라우터를 넘어 어디로도 통신할 수 없습니다. 본사 서버를 만든 뒤 통신 허용표에 있는 통신만 열어야 합니다.
