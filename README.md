# 표를 마크다운으로 · Table to MD

[바로 실행하기](https://plllar.github.io/table-to-md-ko/) · [한글 CSV](https://plllar.github.io/hangul-csv/)

엑셀에서 복사한 표를 GitHub 마크다운으로 변환 · Clipboard TSV to Markdown with quoted multiline cells

## 사용법

엑셀이나 구글 시트에서 셀 범위를 복사하고 입력란에 붙여넣으세요. 첫 줄이 데이터라면 제목 옵션을 끄세요. 결과를 복사해 GitHub 이슈나 README에 붙이면 됩니다.

## 확인 방법

1. 예제 넣기를 누르면 데이터 2행, 3열이 표시됩니다. 오전과 배송 사이에는 `<br>` 태그가 들어가며 A와 B 사이의 세로줄은 새 열로 분리되지 않습니다.
2. 제목 옵션을 끄면 열 1, 열 2, 열 3이 추가되고 데이터가 3행이 됩니다.
3. 닫는 따옴표 없이 셀을 시작하면 경고가 나오고 복사 버튼이 비활성화됩니다.

탭 구분 텍스트 전용입니다. 셀 서식과 병합 정보는 포함하지 않습니다. 최대 50만 UTF-16 코드 단위, 빈칸 포함 5만 셀을 지원합니다.

설치 없이 브라우저에서 작동합니다. Code → Download ZIP으로 내려받아 압축을 풀고 index.html을 열면 오프라인에서도 사용할 수 있습니다. 오류는 개인 정보가 없는 예제와 함께 Issues에 남겨 주세요.

## MIT License

Copyright (c) 2026 plllar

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
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
