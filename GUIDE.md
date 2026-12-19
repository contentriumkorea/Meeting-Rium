# Meeting Rium 설치와 사용

[온라인 설치기](https://github.com/contentriumkorea/Meeting-Rium/releases/latest/download/MeetingRiumOnlineSetup.exe)는 Windows x64용 최신 정식 버전을 내려받아 설치합니다. 직접 설치하려면 [전체 설치 파일](https://github.com/contentriumkorea/Meeting-Rium/releases/latest/download/MeetingRiumSetup.exe)을 사용하세요. [포터블 ZIP](https://github.com/contentriumkorea/Meeting-Rium/releases/latest/download/MeetingRiumPortable.zip)은 압축을 모두 풀고 `PlaudDesktop.exe`를 실행합니다.

**이름 변경 안내**

Contentrium Meeting이 Meeting Rium으로 바뀌었습니다. 1.0.40까지의 기존 파일과 바로가기에는 이전 이름이 표시됩니다. 계정과 녹음 폴더는 계속 사용할 수 있습니다.

## 최초 설정

1. Plaud CLI 준비 후 본인 Plaud 계정에 로그인합니다.
2. 다운로드 폴더를 지정합니다.
3. 전사 조합 한 가지를 선택합니다. Whisper Large v3 + Community-1은 Hugging Face에서 모델 접근 조건을 확인하고 계정 연결을 완료해야 합니다.
4. AI 연결과 모델·추론 강도를 선택합니다. API 방식은 본인의 키를 앱 설정창에 입력하며 GitHub 이슈에 올리지 마세요.
5. 설정을 저장하면 새 녹음의 자동 처리를 시작합니다.

## 모델과 추론 강도

요약과 채팅의 모델 버튼 또는 설정에서 계정에 표시되는 GPT-6 이상 모델을 선택합니다. 목록을 새로고침하면 새 모델이 최신 버전 순으로 표시되며 기존 선택은 유지됩니다.

- 새 설정의 추천값은 GPT-6.3 Astra와 Low입니다. 계정에서 사용할 수 있는 모델은 다를 수 있습니다.
- 기존 ‘기본’ 선택은 Low를 지원하는 모델에서 Low로 표시됩니다. 직접 선택한 강도는 유지됩니다.
- 강도 지원 범위를 확인하지 못한 모델은 강도 선택란을 숨기고 강도를 지정하지 않은 채 요청합니다.

## 일정과 Google 캘린더

녹음에서 **일정 → 일정 검토**를 열고 근거 구간을 들으며 날짜와 시간을 확인하세요. 동기화나 추천만으로는 일정이 등록되지 않습니다.

- PC에만 저장하려면 Google 캘린더를 끄고 한 건씩 승인하세요.
- Google에 연결하지 않은 상태에서는 **승인 후 Google 열기**를 누르고 브라우저에서 계정을 확인한 다음 **저장**을 누릅니다.
- 앱에서 직접 등록하려면 Google Calendar API 및 데스크톱용 OAuth 클라이언트 설정이 필요합니다. 연결한 뒤 **승인하고 추가**를 누르면 해당 Google 계정의 기본 캘린더에 추가합니다. 개인별 인증 설정은 배포 파일에 포함돼 있지 않습니다.

## 공유

공개 배포용 공유 서비스는 준비 중입니다. 링크 생성과 재생, 7일 후 자동 삭제가 검증되기 전까지 공유 기능을 사용하지 마세요. 현재 공개 배포본의 기본 공유 주소는 개인 홈페이지와 분리되어 있습니다.

## 모델과 자료

전사는 PC에서 수행됩니다. AI 요약과 채팅은 선택한 서비스로 전사 내용을 전송합니다. 웹 공유는 사용자 선택에 따라 음성까지 업로드합니다. 다운로드 모델은 설치 패키지에 포함되지 않습니다. PC 보관기간과 웹 공유 링크의 유효기간은 별개입니다.

## 업데이트와 검증

1.0.40 이하 버전은 이전 저장소 주소만 확인합니다. 기존 온라인 설치기나 앱 내 업데이트 대신 [전체 설치 파일](https://github.com/contentriumkorea/Meeting-Rium/releases/latest/download/MeetingRiumSetup.exe)을 사용하세요. 설치 전 작업을 저장하고 트레이에서 **완전 종료**를 선택하세요. 프로그램을 먼저 제거할 필요는 없습니다.

[정식 릴리스](https://github.com/contentriumkorea/Meeting-Rium/releases/latest)에서 [SHA256SUMS.txt](https://github.com/contentriumkorea/Meeting-Rium/releases/latest/download/SHA256SUMS.txt)를 받아 파일별 SHA-256을 비교할 수 있습니다. 설치 파일에는 Windows 코드 서명이 없습니다.

```powershell
Get-FileHash -Algorithm SHA256 .\MeetingRiumSetup.exe
```

문의·오류 보고 시 계정 키, 공유 링크, 원본 녹음, 개인정보가 들어 있는 로그를 공개 이슈에 첨부하지 마세요.
