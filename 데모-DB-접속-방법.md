# 데모 DB 접속 방법

후반부 수동 테스트(#74~#82, #197)에서는 배포된 데모 환경을 공통 테스트 환경으로 사용합니다.

MySQL Workbench를 이용하여 DB 데이터를 조회하고, 테스트에 필요한 데이터를 직접 등록·수정·삭제할 수 있습니다.

관련 이슈: [#130](https://github.com/heebaek200/stockflow/issues/130)

[[Home]]

이 문서는 Windows 10/11 기준입니다. MySQL Workbench의 내장 SSH 터널링 기능을 사용하므로 별도의 SSH 접속 명령을 실행하거나 터미널을 계속 열어 둘 필요가 없습니다. AWS 계정이나 IAM 권한도 필요하지 않습니다.

## 1. 준비물

- [MySQL Workbench](https://dev.mysql.com/downloads/workbench/)
- Windows OpenSSH Client

PowerShell에서 OpenSSH 설치 여부를 확인합니다.

```powershell
ssh -V
```

명령을 인식하지 못하면 Windows 설정에서 **선택적 기능**(Optional features)을 검색한 뒤 **OpenSSH 클라이언트**를 설치합니다.

## 2. SSH 키 생성 및 공개 키 전달

PowerShell에서 다음 명령을 실행합니다.

```powershell
New-Item -ItemType Directory -Force "$HOME\.ssh" | Out-Null

ssh-keygen -t rsa -b 3072 -m PEM `
    -f "$HOME\.ssh\stockflow_qa_rsa" `
    -C "stockflow-qa"
```

덮어쓰기 여부를 묻는 메시지가 나오면 `n`을 입력하고 인프라 담당자에게 문의합니다.

MySQL Workbench의 SSH 개인 키 인증 호환성을 고려하여 이번 프로젝트의 임시 테스트용 SSH 키에는 passphrase를 설정하지 않습니다.

다음 메시지가 표시되면 아무것도 입력하지 않고 Enter를 누릅니다.

```text
Enter passphrase (empty for no passphrase):
Enter same passphrase again:
```

다음 두 파일이 생성됩니다.

| 파일 | 용도 |
|---|---|
| `stockflow_qa_rsa` | 개인 키. 본인 PC에만 보관합니다. |
| `stockflow_qa_rsa.pub` | 공개 키. 인프라 담당자에게 전달합니다. |

다음 명령으로 공개 키를 클립보드에 복사합니다.

```powershell
Get-Content "$HOME\.ssh\stockflow_qa_rsa.pub" | Set-Clipboard
```

![SSH 키 생성 및 공개 키 확인 예시](images/stockflow-qa/01-ssh-key.png)

인프라 담당자에게 Discord 개인 DM으로 다음 정보를 전달합니다.

- 복사한 SSH 공개 키
- 접속 장소의 공인 IPv4 주소

학원 밖에서도 접속할 예정이라면 해당 장소의 공인 IP도 전달합니다.

**확장자가 `.pub`인 공개 키만 전달하며, 개인 키는 누구에게도 공유하지 않습니다.**

## 3. 접속 정보 수신

공개 키 등록과 공인 IP 허용이 끝나면 인프라 담당자가 Bitwarden Send 링크를 개인 메시지로 보냅니다. 링크에서 EC2 주소, RDS 엔드포인트, SSH·MySQL 계정명, MySQL 비밀번호를 한 번에 확인합니다. 링크는 한 번만 열람할 수 있으며 생성 후 24시간이 지나면 삭제됩니다.

열람 횟수를 초과했거나 링크가 만료된 경우, 인프라 담당자에게 새 Bitwarden Send 링크를 요청해 주세요.

## 4. MySQL Workbench 커넥션 설정

### 4.1. RDS CA 인증서 다운로드

[AWS RDS 시드니 리전 CA 인증서 다운로드](https://truststore.pki.rds.amazonaws.com/ap-southeast-2/ap-southeast-2-bundle.pem)

다운로드한 `ap-southeast-2-bundle.pem` 파일을 본인 PC에 보관합니다.

### 4.2. Parameters 탭 설정

MySQL Workbench를 실행하고 홈 화면의 **MySQL Connections** 옆 `+` 버튼을 눌러 새 커넥션을 생성합니다.

| 항목 | 입력값 |
|---|---|
| Connection Name | `Stockflow - Demo (QA)` |
| Connection Method | `Standard TCP/IP over SSH` |
| SSH Hostname | 전달받은 EC2_IP 뒤에 `:22` 추가 |
| SSH Username | 전달받은 SSH_USER |
| SSH Password | 비워 둡니다. |
| SSH Key File | `stockflow_qa_rsa` 개인 키 경로 |
| MySQL Hostname | 전달받은 RDS_ENDPOINT |
| MySQL Server Port | `3306` |
| Username | 전달받은 DB_USER |
| Password | 비워 둡니다. |
| Default Schema | `stockflow` |

![MySQL Workbench Parameters 설정 예시](images/stockflow-qa/02-workbench-parameters.png)

SSH Key File에는 확장자가 `.pub`인 공개 키가 아닌 개인 키를 지정합니다.

로컬 개발용 DB와 혼동하지 않도록 커넥션 이름에 Demo 또는 QA를 포함합니다.

### 4.3. SSL 탭 설정

| 항목 | 입력값 |
|---|---|
| Use SSL | Require and Verify CA |
| SSL CA File | 다운로드한 CA 인증서 경로 |
| SSL Key File | 비워 둡니다. |
| SSL CERT File | 비워 둡니다. |
| SSL Cipher | 기본값 유지 |

![MySQL Workbench SSL 설정 예시](images/stockflow-qa/03-workbench-ssl.png)

설정을 완료하고 `OK` 버튼을 눌러 커넥션을 저장합니다.

## 5. DB 접속

1. `Stockflow - Demo (QA)` 커넥션을 엽니다.
2. MySQL 비밀번호 입력 창에 Bitwarden Send에서 받은 비밀번호를 입력합니다.
3. **Schemas** 패널에서 `stockflow` 스키마의 **Tables**를 펼칩니다. 테이블 목록이 표시되면 접속 준비 완료입니다.

접속에 실패하면 오류 내용을 인프라 담당자에게 전달합니다.

사용이 끝나면 해당 커넥션의 SQL Editor 탭을 닫습니다.

## 6. 이용 시 주의 사항

- 공통 테스트 DB에는 SELECT, INSERT, UPDATE, DELETE 권한이 부여됩니다.
- DDL 및 계정·권한 관리 작업은 허용되지 않습니다.
- 다른 조원의 테스트에 영향을 줄 수 있는 대량 변경 및 삭제는 사전에 협의합니다.
- 실제 개인정보나 운영용 비밀정보를 테스트 데이터에 저장하지 않습니다.
- DB 비밀번호 및 SSH 개인 키를 공유하지 않습니다.
- 최종 시연 준비 단계에서 테스트 데이터는 초기화되며 임시 접근 권한은 회수됩니다.

## 참고 자료

- [Microsoft Learn - Windows용 OpenSSH 키 기반 인증](https://learn.microsoft.com/ko-kr/windows-server/administration/openssh/openssh_keymanagement)
- [MySQL Workbench - Standard TCP/IP over SSH](https://dev.mysql.com/doc/workbench/en/wb-mysql-connections-methods-ssh.html)
- [MySQL Workbench - SSL 설정](https://dev.mysql.com/doc/workbench/en/wb-mysql-connections-methods-standard.html)
- [MySQL Bug #97838](https://bugs.mysql.com/bug.php?id=97838)
- [AWS - RDS SSL/TLS 연결](https://docs.aws.amazon.com/ko_kr/AmazonRDS/latest/UserGuide/UsingWithRDS.SSL.html)
