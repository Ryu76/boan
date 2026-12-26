# boan — 웹 보안 학습 및 실습 기록 저장소

OWASP Juice Shop 로컬 실습 환경 설정과 날짜별 문제 해설·사고회로 문서를 관리하는 저장소입니다.

## 폴더 구조
```text
boan/
├── GEMINI.md       # Antigravity 자동 인식 프로젝트 규칙
├── DEVLOG.md       # 시간순 작업·변경·검증 기록
├── README.md       # 저장소 및 다중 PC 동기화 안내
├── .gitignore      # Git 제외 목록
├── juice-shop/     # OWASP Juice Shop Docker Compose 설정 및 안내
└── yyyy-mm-dd/     # 작성 날짜별 문제 해설 문서 (일련번호 순차 증가)
    └── 1. score-board 찾기.md
```

## GitHub 원격 저장소 최초 연결
1. GitHub에서 새 저장소를 생성합니다. (개인 학습용이라면 **Private** 권장)
2. 프로젝트 루트에서 아래 명령어를 실행합니다.
   ```powershell
   git remote add origin <GitHub 저장소 URL>
   git push -u origin main
   ```

## 다른 PC에서 이어서 사용하는 방법
1. 저장소를 내려받습니다. (이후에는 `git pull`)
   ```powershell
   git clone <GitHub 저장소 URL>
   ```
2. **Antigravity**에서 클론한 `boan` 폴더를 **프로젝트(워크스페이스)**로 엽니다.
   - 루트의 `GEMINI.md`가 자동으로 로드되어 문서 경로·일련번호·작성 형식 규칙이 그대로 유지됩니다.
3. 실습 환경이 필요하면 `juice-shop` 폴더에서 컨테이너를 실행합니다.
   ```powershell
   cd juice-shop
   docker compose up -d
   ```
4. 작업이 끝나면 변경 사항을 저장하고 올립니다.
   ```powershell
   git add .
   git commit -m "docs: add write-up #N"
   git push
   ```
