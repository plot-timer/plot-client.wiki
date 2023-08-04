# 클라이언트 실행 가이드
### 1. 초기 설정
#### - 환경변수 설정
`.env.example`이 있는 위치, 즉 프로젝트 최상위에 다음과 같이 `.env.development` 파일 생성
```
PLOT_SENTRY="https://bfd59b7ffa854dd0904698b9f10edd7c@o4505136726605824.ingest.sentry.io/4505509149736960"
PLOT_SERVER="http://ec2-3-35-44-220.ap-northeast-2.compute.amazonaws.com:8080" #배포서버
# PLOT_SERVER="http://localhost:8080" # 로컬서버
```
#### - 패키지 다운로드
```
npm install
```
또는
```
yarn install
```
### 2. 실행
```
npm run dev
```
또는
```
yarn dev
```
