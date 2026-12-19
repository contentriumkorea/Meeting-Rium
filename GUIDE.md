# Meeting Rium 설치와 사용

[정식 릴리스](https://github.com/contentriumkorea/Meeting-Rium/releases/latest)에서 Windows x64 전체 설치 파일 또는 포터블 ZIP을 받으세요. ZIP은 압축을 모두 풀고 `PlaudDesktop.exe`를 실행합니다.

**이름 변경 안내**

Contentrium Meeting이 Meeting Rium으로 바뀌었습니다. 1.0.40까지의 기존 파일과 바로가기에는 이전 이름이 표시됩니다. 계정과 녹음 폴더는 계속 사용할 수 있습니다.

## 최초 설정

1. Plaud CLI 준비 후 본인 Plaud 계정에 로그인합니다.
2. 다운로드 폴더를 지정합니다.
3. 전사 조합 한 가지를 선택합니다. Whisper Large v3 + Community-1은 Hugging Face에서 모델 접근 조건을 확인하고 계정 연결을 완료해야 합니다.
4. AI 연결과 모델·추론 강도를 선택합니다. API 방식은 본인의 키를 앱 설정창에 입력하며 GitHub 이슈에 올리지 마세요.
5. 설정을 저장하면 새 녹음의 자동 처리를 시작합니다.

## 공유

공개 배포용 공유 서비스는 준비 중입니다. 링크 생성과 재생, 7일 후 자동 삭제가 검증되기 전까지 공유 기능을 사용하지 마세요. 현재 공개 배포본의 기본 공유 주소는 개인 홈페이지와 분리되어 있습니다.

## 모델과 자료

전사는 PC에서 수행됩니다. AI 요약과 채팅은 선택한 서비스로 전사 내용을 전송합니다. 웹 공유는 사용자 선택에 따라 음성까지 업로드합니다. 다운로드 모델은 설치 패키지에 포함되지 않습니다. PC 보관기간과 웹 공유 링크의 유효기간은 별개입니다.

## 업데이트와 검증

1.0.40 이하 버전은 이전 저장소 주소만 확인합니다. 기존 온라인 설치기나 앱 내 업데이트 대신 [전체 설치 파일](https://github.com/contentriumkorea/Meeting-Rium/releases/download/v1.0.40/ContentriumMeetingSetup.exe)을 사용하세요. 설치 전 작업을 저장하고 트레이에서 **완전 종료**를 선택하세요. 프로그램을 먼저 제거할 필요는 없습니다.

배포 파일 옆의 SHA256SUMS.txt로 파일을 확인할 수 있습니다.

```powershell
Get-FileHash -Algorithm SHA256 .\ContentriumMeetingSetup.exe
```

문의·오류 보고 시 계정 키, 공유 링크, 원본 녹음, 개인정보가 들어 있는 로그를 공개 이슈에 첨부하지 마세요.
