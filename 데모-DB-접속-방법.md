# 데모 DB 접속 방법

후반부 수동 테스트(#74~#82)에서는 배포된 데모 환경을 공통 테스트 환경으로 사용합니다. MySQL Workbench를 이용해 DB의 데이터를 조회하고, 테스트에 필요한 데이터를 직접 등록·수정·삭제할 수 있습니다. 접속 정책과 환경 검증 기준은 [이슈 #130](https://github.com/heebaek200/stockflow/issues/130)을 참고하세요.

[[Home]]

이 문서는 Windows 10/11 기준입니다. MySQL Workbench의 내장 SSH 터널링 기능을 사용하므로 별도의 SSH 접속 명령을 실행하거나 터미널을 계속 열어 둘 필요가 없습니다. AWS 계정이나 IAM 권한은 별도로 필요하지 않습니다. 화면 이미지는 설명용 재현 예시이며 실제 접속 정보와 키는 포함하지 않습니다.

## 1. 준비물

- MySQL Workbench ([다운로드](https://dev.mysql.com/downloads/workbench/))
- Windows OpenSSH Client
- 본인 PC에서 생성한 SSH 키 페어 (아래 절차 참고)

PowerShell을 실행하여 다음 명령으로 OpenSSH 설치 여부를 확인합니다.

```powershell
ssh -V
```

버전 정보가 출력되면 다음 단계로 진행합니다. 명령을 인식하지 못하면 Windows 설정에서 **선택적 기능(Optional features)**을 검색한 뒤 **OpenSSH 클라이언트**를 설치합니다. OpenSSH 서버는 설치할 필요가 없습니다.

## 2. SSH 키 생성 및 공개 키 전달

PowerShell에서 다음 명령을 실행합니다. 덮어쓰기 여부를 묻는 메시지가 나오면 `n`을 입력하고, 기존 키를 재사용할 수 있는지 인프라 담당자에게 확인합니다.

```powershell
New-Item -ItemType Directory -Force "$HOME\.ssh" | Out-Null

ssh-keygen -t rsa -b 3072 -m PEM `
    -f "$HOME\.ssh\stockflow_qa_rsa" `
    -C "stockflow-qa"
```

Workbench 버전별 SSH 키 호환성을 고려하여 RSA 3072비트 키를 PEM 형식으로 생성합니다.

MySQL Workbench의 SSH 개인 키 인증 호환성 문제로 인해 이번 프로젝트의 임시 테스트용 SSH 키에는 passphrase를 설정하지 않습니다.

다음 두 메시지가 표시되면 아무것도 입력하지 않고 Enter를 누릅니다.

```text
Enter passphrase (empty for no passphrase):
Enter same passphrase again:
```

다음 두 파일이 생성됩니다.

| 파일 | 용도 |
|---|---|
| `stockflow_qa_rsa` | 개인 키. 본인 PC에만 보관합니다. |
| `stockflow_qa_rsa.pub` | 공개 키. 인프라 담당자에게 전달합니다. |

공개 키 내용을 확인하고 클립보드에 복사합니다.

```powershell
Get-Content "$HOME\.ssh\stockflow_qa_rsa.pub"
Get-Content "$HOME\.ssh\stockflow_qa_rsa.pub" | Set-Clipboard
```

![SSH 키 생성 및 공개 키 확인 예시](images/stockflow-qa/01-ssh-key.png)

복사한 공개 키 전체( `ssh-rsa`로 시작하는 한 줄)와 접속할 장소의 공인 IP를 인프라 담당자에게 Discord 개인 DM으로 전달합니다. 공인 IP는 접속할 PC에서 확인하며, 학원 밖에서도 접속할 예정이라면 해당 장소의 IP도 알려 주세요.

**확장자가 `.pub`인 공개 키만 전달합니다. 개인 키와 키 보호용 암호는 누구에게도 공유하지 않습니다.**

## 3. MySQL Workbench 커넥션 설정

공개 키 전달 후 인프라 담당자가 안내한 EC2 주소, RDS 엔드포인트, 본인의 SSH 계정명 및 MySQL 계정명을 사용합니다. 비밀번호는 아직 입력하지 않아도 됩니다.

### 3.1. RDS CA 인증서 다운로드

[AWS RDS 시드니 리전 CA 인증서 다운로드](https://truststore.pki.rds.amazonaws.com/ap-southeast-2/ap-southeast-2-bundle.pem)

다운로드한 `ap-southeast-2-bundle.pem` 파일을 본인 PC에 보관합니다. 이는 공개 CA 인증서이며 SSH 개인 키와는 다른 파일입니다.

### 3.2. Parameters 탭 설정

MySQL Workbench를 실행하고 홈 화면의 **MySQL Connections** 옆 `+` 버튼을 눌러 새 커넥션을 생성합니다.

| 항목 | 입력값 |
|---|---|
| Connection Name | `Stockflow - Demo (QA)` |
| Connection Method | `Standard TCP/IP over SSH` |
| SSH Hostname | 안내받은 EC2 주소 뒤에 `:22` 추가 |
| SSH Username | 본인에게 안내된 SSH 계정명 |
| SSH Password | 비워 둡니다. |
| SSH Key File | 2단계에서 생성한 개인 키 `stockflow_qa_rsa`의 경로 |
| MySQL Hostname | 안내받은 RDS 엔드포인트 (포트 및 `https://` 제외) |
| MySQL Server Port | `3306` |
| Username | 본인에게 안내된 MySQL 계정명 |
| Password | 비워 둡니다. |
| Default Schema | `stockflow` |

![MySQL Workbench Parameters 설정 예시](images/stockflow-qa/02-workbench-parameters.png)

**SSH Key File**에는 확장자가 `.pub`인 공개 키가 아닌 개인 키를 지정합니다. 파일 선택 창에서 개인 키가 보이지 않으면 모든 파일 표시를 선택하거나 전체 경로를 입력합니다. SSH 계정과 MySQL 계정은 별도의 계정이므로 안내받은 값을 각각 입력합니다.

로컬 개발용 DB와 혼동하지 않도록 커넥션 이름에 Demo 또는 QA를 반드시 포함합니다. Workbench가 SSH 터널을 자동으로 생성하므로 MySQL Hostname에는 `localhost`가 아닌 실제 RDS 엔드포인트를 입력합니다.

### 3.3. SSL 탭 설정

| 항목 | 입력값 |
|---|---|
| Use SSL | `Require and Verify CA` |
| SSL CA File | 3.1에서 다운로드한 PEM 파일의 경로 |
| SSL Key File | 비워 둡니다. |
| SSL CERT File | 비워 둡니다. |
| SSL Cipher | 기본값(빈칸) 유지 |

![MySQL Workbench SSL 설정 예시](images/stockflow-qa/03-workbench-ssl.png)

`Require and Verify CA`는 MySQL TLS 연결을 강제하고 RDS CA로 서버 인증서를 검증합니다. RDS 호스트명은 이 옵션의 검증 범위에 포함되지 않습니다. 최초 연결 시 5.1절에 따라 EC2 SSH 호스트 키 지문을 확인하세요.

`OK` 버튼을 눌러 커넥션을 저장합니다. 아직 비밀번호를 발급받지 않았다면 `Test Connection`은 실행하지 않아도 됩니다.

## 4. 인프라 담당자에게 준비 완료 알리기

다음 준비가 완료되면 인프라 담당자에게 알려 주세요.

- [ ] SSH 공개 키 및 공인 IP 전달 완료
- [ ] EC2 주소, RDS 엔드포인트, SSH 및 MySQL 계정명 확인 완료
- [ ] RDS CA 인증서 다운로드 완료
- [ ] MySQL Workbench 커넥션 설정 완료

**준비가 끝나면 인프라 담당자에게 본인의 DB 비밀번호를 요청합니다.** 비밀번호는 현장에서 직접 받거나 Bitwarden Send 링크로 받습니다. 링크는 최대 접근 1회, 삭제 기한 1일로 설정합니다. GitHub 및 Discord 메시지에 비밀번호를 평문으로 게시하지 않습니다.

접속 전 SSH 공개 키 등록 완료 여부와 EC2 SSH 호스트 키 지문도 인프라 담당자에게 확인해 주세요.

## 5. 실제 DB 접속 방법

### 5.1. 접속 및 인증

1. 인프라 담당자로부터 SSH 공개 키 등록 완료 안내와 DB 비밀번호를 받습니다.
2. MySQL Workbench에서 저장한 `Stockflow - Demo (QA)` 커넥션을 엽니다. 또는 커넥션 편집 화면에서 **Test Connection**을 눌러 연결을 먼저 확인할 수 있습니다.
3. 최초 SSH 연결 시 서버 호스트 키 지문 확인 창이 표시되면 인프라 담당자가 알려 준 지문과 일치하는지 확인한 후에만 승인합니다.
4. MySQL 비밀번호를 요청하면 인프라 담당자에게 받은 DB 비밀번호를 입력합니다.

Workbench가 SSH 터널을 생성하고 DB에 접속합니다. 별도의 PowerShell 터널 실행은 필요하지 않습니다.

### 5.2. 접속 확인

SQL Editor에서 다음 SQL을 실행합니다.

```sql
SELECT DATABASE(), CURRENT_USER();
SHOW SESSION STATUS LIKE 'Ssl_cipher';
SHOW GRANTS FOR CURRENT_USER();
```

`DATABASE()`가 `stockflow`이고 `CURRENT_USER()`에 본인의 MySQL 계정이 표시되며, `Ssl_cipher` 값이 비어 있지 않으면 정상적으로 TLS 접속한 것입니다. Schemas 패널에서도 `stockflow`가 보이는지 확인합니다.

`SHOW GRANTS` 결과에서 `stockflow` 스키마에 `SELECT`, `INSERT`, `UPDATE`, `DELETE` 권한이 부여되어 있는지 확인합니다. 스키마 변경이나 권한 관리에 해당하는 권한이 보이면 SQL 작업을 중단하고 인프라 담당자에게 알립니다.

CRUD 동작 검증은 인프라 담당자가 지정한 테스트 데이터로 진행합니다. 본인이 추가한 행을 조회·수정·삭제한 뒤 삭제 여부를 확인합니다.

접속이 되지 않으면 EC2 주소와 SSH 계정명, 개인 키 경로, 공개 키 등록 여부, 접속 장소의 공인 IP, RDS 엔드포인트 및 MySQL 계정명, CA 파일 경로를 확인합니다. SSH 호스트 키 불일치 또는 인증서 오류가 발생하면 검증을 해제하지 말고 인프라 담당자에게 문의합니다. 오류 화면을 전달할 때 비밀번호, 개인 키, 실제 접속 주소 등 민감정보가 노출되지 않도록 합니다.

### 5.3. 접속 종료

Workbench에서 해당 DB 커넥션의 SQL Editor 탭을 닫아 접속을 종료합니다. 사용 중인 Workbench 내장 SSH 터널도 별도로 관리할 필요가 없습니다.

## 6. 이용 시 주의 사항

- 공통 테스트 DB에는 SELECT, INSERT, UPDATE, DELETE 권한이 부여됩니다. DDL 및 계정·권한 관리 작업은 허용되지 않습니다.
- 다른 조원의 테스트에 영향을 줄 수 있는 대량 변경 및 삭제는 사전에 협의합니다.
- 실제 개인정보나 운영용 비밀정보를 테스트 데이터에 저장하지 않습니다.
- DB 비밀번호, SSH 개인 키, 키 보호용 암호를 공유하지 않습니다.
- 최종 시연 준비 단계에서 테스트 데이터는 초기화되며 임시 접근 권한은 회수됩니다.

## 참고 자료

- [Microsoft Learn - Windows용 OpenSSH 키 기반 인증](https://learn.microsoft.com/ko-kr/windows-server/administration/openssh/openssh_keymanagement)
- [MySQL Workbench - Standard TCP/IP over SSH Connection Method](https://dev.mysql.com/doc/workbench/en/wb-mysql-connections-methods-ssh.html)
- [MySQL Workbench - SSL 설정](https://dev.mysql.com/doc/workbench/en/wb-mysql-connections-methods-standard.html)
- [MySQL Bugs #94620 - 암호로 보호된 Ed25519 키 호환성 보고](https://bugs.mysql.com/bug.php?id=94620)
- [AWS - RDS SSL/TLS 연결](https://docs.aws.amazon.com/ko_kr/AmazonRDS/latest/UserGuide/UsingWithRDS.SSL.html)
- [MySQL Bugs #97838 - Passphrase-encrypted private key authentication failure](https://bugs.mysql.com/bug.php?id=97838)
