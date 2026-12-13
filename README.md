# 학급 스마트 자리 배치 매니저 (v4.0.60)

설치 없이 명렬표를 불러와 교실 자리를 배정하고 배치표를 출력할 수 있습니다.

**[웹에서 바로 실행](https://eggcooky.github.io/seating/)** · 오프라인에서는 앱의 **최신 버전 받기**로 저장한 `자리바꾸기(v4.0.60).html`을 Chrome이나 Edge에서 여세요.

## 사용 방법

1. **명렬표 입력** — 나이스에서 [학적] → [기본학적관리] → [명렬표출력]으로 이동합니다. 명단을 복사해 **엑셀 붙여넣기**에 붙이거나 **파일 열기**로 불러오세요. 비고가 있거나 열 순서가 다르면 제목 행도 함께 복사하세요.
2. **교실 설정** — **책상 대형**에서 5~8열로 정렬하거나 짝 대형·4인 모둠·6인 모둠을 선택해 통로를 자동으로 만드세요. 직접 만든 대형은 6개까지 저장할 수 있습니다.
3. **자리 배정** — 짝 배정, 앞줄 우선, 이전 자리 제외 등의 조건을 정합니다. 시력 보호·배려석에서는 양쪽 끝자리를 제외하거나 첫째 줄을 우선할 수 있습니다. 한 번에 배정하거나 룰렛으로 추첨하고, 필요한 자리는 클릭해 교환하거나 고정하세요.
4. **출력** — 학생용 또는 교탁용 시점으로 인쇄하거나 한글 문서(`.hwpx`), PNG 이미지, 표 복사로 배치표를 내보낼 수 있습니다.

## 저장과 개인정보

- 최대 7개 학급의 명단과 자리 배치를 현재 브라우저에 저장합니다. 학생 정보는 서버로 전송하지 않습니다.
- PC나 브라우저를 바꾸거나 새 HTML 파일을 열기 전에 **백업 저장**으로 JSON 파일을 보관하세요. 새 환경에서는 **백업 복원**으로 불러옵니다. 프로그램 파일에는 학급 데이터가 포함되지 않습니다.
- 공용 PC에서 사용을 마친 뒤에는 **도움말 → 이 브라우저 데이터 초기화**로 이 브라우저에 남은 학급 데이터만 정리할 수 있습니다. 초기화 전 파일 탐색기에서 USB·개인 폴더로 먼저 백업할 수 있으며, 다른 사이트의 데이터는 건드리지 않습니다.
- 백업과 출력물, 캡처, 클립보드에 학생 정보가 포함될 수 있으니 공유에 주의하세요.
- 인터넷에 연결되면 시작할 때 [버전 정보](./version.json)를 확인합니다. **도움말 → 시작할 때 새 버전 확인**에서 끌 수 있습니다.

## 이용 조건

Copyright (c) 2026 eggcooky. 모든 권리 보유.

개인·학급·비영리 교육 목적으로 무료로 사용할 수 있습니다. 저작권 표시를 유지한 원본을 공유할 수 있습니다. 수정, 파생물 제작, 명칭 변경, 저작권 표시 삭제, 상업적 재판매에는 사전 서면 허가가 필요합니다. 별도 보증은 제공하지 않습니다. 자세한 조건은 [이용 허가서](./LICENSE)를 참고하세요.

이 저장소에는 실행 파일과 업데이트 정보를 제공합니다. 소스 코드는 공개하지 않습니다. eggcooky가 AI 코딩 도구의 도움을 받아 기획하고 설계·검토·검증했습니다.

<details>
<summary>오픈소스 저작권 및 MIT 라이선스 원문</summary>

- **React**, **React DOM**, **Scheduler** — Copyright (c) Meta Platforms, Inc. and affiliates. (MIT License)
- **Zustand** — Copyright (c) 2019 Paul Henschel. (MIT License)
- **Tailwind CSS** (컴파일된 스타일시트) — Copyright (c) Tailwind Labs, Inc. (MIT License)

```text
Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE, AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

</details>
