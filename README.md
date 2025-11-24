# 프로세스 관리 명령어 정리 (top / ps / jobs / kill)

## 개요
리눅스에서는 실행 중인 프로그램(프로세스)의 상태를 확인하고 제어하기 위해 여러 명령어를 사용합니다.  
그중에서도 `top`, `ps`, `jobs`, `kill`은 그 중 주로 사용되는 명령어이다.

---

# top

## top이란?
`top`은 CPU, 메모리 등 시스템 자원 사용률과 실행 중인 프로세스를 실시간으로 보여주는 모니터링 도구.

## 실행 화면 예시
![example](https://blog.kakaocdn.net/dna/l8vrb/btsmzIKWGWd/AAAAAAAAAAAAAAAAAAAAAGQz7OU80anuGu-vaBaBxAKRfR0KFnBaE94mwADLvuHH/img.png?credential=yqXZFxpELC7KVnFOS48ylbz2pIh7yKj8&expires=1764514799&allow_ip=&allow_referer=&signature=ntJbLTmr7GejJE6i6xPOPPE63pk%3D)

---

## 주요 옵션

| 옵션 | 설명 |
|------|------|
| `top -d <초>` | 화면 갱신 간격 설정 |
| `top -n <횟수>` | 지정 횟수 출력 후 종료 |
| `top -p <PID>` | 특정 프로세스만 표시 |

---

## 단축키

- `P` : CPU 사용률 정렬  
- `M` : 메모리 사용률 정렬  
- `k` : 프로세스 종료  
- `q` : top 종료  

---

# ps

## ps란?
`ps`(process status)는 현재 실행 중인 프로세스 목록을 **한 순간의 상태(Snapshot)** 기준으로 출력하는 명령어입니다.  
시스템 전체 프로세스, 특정 사용자 프로세스, 특정 PID, 원하는 필드만 선택하는 등 다양한 방식으로 조회할 수 있습니다.

## 출력 예시
(<img width="735" height="416" alt="image" src="https://github.com/user-attachments/assets/e277e1cd-db25-4f95-bd0e-f62787214887" />


---

## 주요 옵션

| 옵션 | 설명 |
|------|------|
| `ps aux` | 모든 프로세스를 상세하게 출력 (BSD 스타일) |
| `ps -ef` | 시스템 전체 프로세스를 풀 포맷으로 출력 (POSIX 스타일) |
| `ps -u <user>` | 특정 사용자의 프로세스만 보기 |
| `ps -p <PID>` | 해당 PID 프로세스 정보만 보기 |
| `ps -o <항목>` | 원하는 컬럼만 출력 |

---

# jobs

## jobs란?
`jobs`는 현재 쉘(Session)에서 백그라운드로 실행 중이거나 일시 중지된 작업 목록을 확인하는 명령어.

## 실행 화면 예시
(<img width="424" height="119" alt="image" src="https://github.com/user-attachments/assets/e381ad88-22bd-489d-8562-1ae1785b13c5" />

---

## 주요 옵션

| 옵션 | 설명 |
|------|------|
| `jobs` | 현재 세션의 모든 작업 목록 표시 |
| `jobs -l` | 작업 번호와 함께 PID 표시 |
| `jobs -p` | 작업의 PID만 출력 |
| `jobs -r` | 실행 중(Running) 상태의 작업만 표시 |
| `jobs -s` | 중지된(Stoppend) 작업만 표시 |

---

## 주요 제어 명령어

- `fg %번호` : 백그라운드 작업을 포그라운드로 가져오기  
- `bg %번호` : 멈춘 작업을 백그라운드로 재실행  
- `&` : 명령어를 백그라운드로 실행  

---

# kill

## kill이란?
`kill`은 특정 프로세스에 시그널을 보내 종료하거나 제어하는 명령어.  
정상종료(SIGTERM)부터 강제종료(SIGKILL)까지 다양한 시그널을 전달할 수 있음.

## 실행 화면 예시
(<img width="716" height="455" alt="image" src="https://github.com/user-attachments/assets/7108d81d-1a68-4f19-a7fe-0f4fb9a1000a" />
)

---

## 주요 시그널 옵션

| 옵션 | 설명 |
|------|------|
| `kill -15 <PID>` | SIGTERM(정상 종료) |
| `kill -9 <PID>` | SIGKILL(강제 종료) |
| `kill -1 <PID>` | SIGHUP(재시작/연결종료) |
| `kill -2 <PID>` | SIGINT(Ctrl + C) |
| `kill -l` | 사용 가능한 모든 시그널 목록 출력 |

---

## 사용 예시

- `kill 1234` : PID 1234 프로세스 정상 종료 요청  
- `kill -9 1234` : 종료되지 않을 때 강제 종료  
- `kill -TERM 1234` : 시그널 이름으로 종료 요청  
- `pkill <이름>` : 이름으로 프로세스 전체 종료  

---






