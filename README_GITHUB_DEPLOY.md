# 주식 수익률 계산기 · 물타기 계산기 GitHub Pages 배포 방법

## 1. 준비 파일

이 폴더의 `index.html` 파일을 GitHub 저장소에 업로드하면 됩니다.

- `index.html` : 실제 계산기 웹페이지
- 별도 설치 파일 없음
- 서버, DB, API 필요 없음

## 2. GitHub 저장소 만들기

1. GitHub 접속
2. 우측 상단 `+` 클릭
3. `New repository` 클릭
4. Repository name 입력 예시: `stock-calculator`
5. Public 선택
   - GitHub Pages 무료 배포는 Public 저장소가 가장 간단합니다.
   - Private 저장소도 일부 플랜에서는 Pages 사용 가능하지만 설정이 다를 수 있습니다.
6. `Create repository` 클릭

## 3. 파일 업로드

1. 생성한 저장소 화면에서 `uploading an existing file` 클릭
2. `index.html` 파일을 드래그해서 업로드
3. Commit message 예시: `Add stock calculator`
4. `Commit changes` 클릭

## 4. GitHub Pages 켜기

1. 저장소 상단 `Settings` 클릭
2. 왼쪽 메뉴 `Pages` 클릭
3. `Build and deployment` 항목에서
   - Source: `Deploy from a branch`
   - Branch: `main`
   - Folder: `/root`
4. `Save` 클릭

## 5. 접속 주소 확인

설정 후 잠시 뒤 아래 형식의 주소가 표시됩니다.

```text
https://사용자ID.github.io/stock-calculator/
```

## 6. 수정 후 재배포

`index.html` 파일을 수정해서 다시 업로드하고 Commit하면 GitHub Pages가 자동으로 갱신됩니다.

## 7. 주의사항

- 현재 계산기는 정적 HTML 파일입니다. 입력한 값은 외부 서버로 전송되지 않습니다.
- 키움증권 국내주식 온라인 기본 수수료 기준으로 설정되어 있습니다.
- 실제 수수료, 세금, 이벤트 적용 여부, 계좌 유형에 따라 결과가 달라질 수 있습니다.
