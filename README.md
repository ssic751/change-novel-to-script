# 소설 오디오 대본 변환기

소설 원고를 붙여 넣으면 Claude가 **장면 · 해설 · 인물별 대사 · 효과음 · 음악 지시**로 나눈 오디오 드라마 대본으로 각색해 주는 웹 페이지입니다.

- 대본 형식(오디오 드라마 / 오디오북 낭독 / 낭독극), 해설 비중, 각색 정도를 고를 수 있어요.
- 긴 원고는 자동으로 나눠 차례로 변환하고, 인물 이름과 흐름을 이어 갑니다.
- 대본의 각 줄을 바로 고치고, 줄 종류 바꾸기·추가·삭제·되돌리기를 할 수 있어요.
- 배역마다 목소리와 높이를 정해 브라우저 음성으로 미리 들을 수 있어요.
- 텍스트로 복사하거나 `.txt` 파일로 저장할 수 있어요.

## 쓰는 법

1. 페이지 맨 위 **AI 연결**에서 서비스를 골라요.
   - **Anthropic · Claude**: Anthropic API 키를 넣어요. 키는 [Anthropic 콘솔](https://console.anthropic.com/settings/keys)에서 만들 수 있어요.
   - **OpenAI 호환 API**: OpenAI 형식의 `/chat/completions`를 지원하는 서비스(OpenRouter, OpenAI 등)의 API 주소, 키, 모델 이름을 넣어요.
2. 원고를 붙여 넣거나 `.txt` 파일을 열어요.
3. 옵션을 고르고 **대본으로 바꾸기**를 눌러요.

API 키는 방문자 본인의 브라우저에만 저장되고 선택한 서비스로만 보내집니다. 사용 요금은 키 주인에게 청구돼요. 이 저장소에는 키가 들어 있지 않아요.

OpenAI 호환 API를 쓸 때는 ‘노골적인 장면은 암시로 처리’ 규칙을 켜고 끌 수 있어요. Claude를 쓸 때는 Anthropic 이용 정책에 따라 항상 켜져 있어요. 원고와 결과물이 쓰는 서비스의 이용 정책에 맞는지는 직접 확인해 주세요. 브라우저에서 직접 부르는 것을 막아 둔 서비스는 이 페이지만으로는 연결되지 않아요.

## GitHub Pages로 올리기 (명령어 없이)

1. GitHub에 로그인한 뒤 오른쪽 위 **+ → New repository**를 눌러요.
2. 저장소 이름(예: `novel-audio-script`)을 쓰고 **Public**을 고른 뒤 **Create repository**를 눌러요.
3. 새 저장소 화면에서 **uploading an existing file** 링크를 누르고 `index.html`과 `README.md`를 끌어다 놓은 뒤 **Commit changes**를 눌러요.
4. 저장소의 **Settings → Pages**로 가서 *Source*를 **Deploy from a branch**, *Branch*를 **main** / **/(root)**로 고르고 **Save**를 눌러요.
5. 1~2분 뒤 같은 화면 위쪽에 주소가 나타나요: `https://<내 아이디>.github.io/novel-audio-script/`

페이지를 고치려면 저장소에서 `index.html`을 다시 올리면(같은 이름으로 업로드하면 덮어써져요) 몇 분 안에 반영됩니다.

## 참고

- 파일 하나(`index.html`)로 된 정적 페이지라 서버가 필요 없어요.
- 듣기 기능은 기기에 설치된 음성(Web Speech API)을 씁니다. 기기와 브라우저마다 음성이 달라요.
- 원고와 대본은 방문자 브라우저의 localStorage에만 저장돼요.
