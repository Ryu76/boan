# OWASP Juice Shop 로컬 실습 환경 (Docker)

로컬 학습 전용 웹 애플리케이션 **OWASP Juice Shop**을 안전하게 실행하기 위한 Docker Compose 설정입니다.

> **주의사항**
> 반드시 본인 로컬(`127.0.0.1`)에 띄운 컨테이너 대상으로만 학습하세요. 외부 네트워크 노출을 막기 위해 포트는 `127.0.0.1`에만 바인딩되어 있으며, 재부팅 시 자동 기동되지 않도록 `restart: "no"`로 설정되어 있습니다.

## 사용 방법

이 폴더(`juice-shop`)에서 아래 명령어를 실행하세요.

### 실행
```powershell
docker compose up -d
```
실행 후 브라우저에서 `http://127.0.0.1:3000`으로 접속합니다.

### 로그 확인
```powershell
docker compose logs -f
```

### 중지 및 재개 (진행 상태 유지)
```powershell
docker compose stop
docker compose start
```

### 종료 및 초기화 (진행 상태 리셋)
```powershell
docker compose down
```
컨테이너가 제거되면 내장 SQLite DB가 초기화되므로, 진행 상태가 처음부터 다시 시작됩니다.

### 포트 변경
기본 포트(`3000`) 대신 다른 포트를 사용하려면 환경 변수를 지정해 실행합니다.

- **PowerShell:**
  ```powershell
  $env:JUICE_SHOP_PORT=3001; docker compose up -d
  ```
- **Bash / zsh:**
  ```bash
  JUICE_SHOP_PORT=3001 docker compose up -d
  ```

## 참고 링크
- [Pwning OWASP Juice Shop (무료 공식 가이드북)](https://pwning.owasp-juice.shop)
- [Burp Suite Community Edition 다운로드](https://portswigger.net/burp/communitydownload)
