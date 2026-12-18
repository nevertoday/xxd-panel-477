<div align="center">

# XXD Panel 477｜고리선 스토리보드

**사진 속 요소를 따뜻한 흰 바탕의 둥근 컷으로 나누어 고리선으로 잇고, 아래에 체크 표를 놓습니다.**

<a href="README.md">简体中文</a> · <a href="README.en.md">English</a> · <a href="README.ja.md">日本語</a> · <strong>한국어</strong> · <a href="README.ar.md">العربية</a>

</div>

<table>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-01.png" alt="XXD Panel 477 · 01 · 딸기 크림 팬케이크"><br><sub>01 · 딸기 크림 팬케이크</sub></td>
    <td width="50%"><img src="./assets/examples/sample-02.png" alt="XXD Panel 477 · 02 · 핸드드립 커피 도구"><br><sub>02 · 핸드드립 커피 도구</sub></td>
  </tr>
</table>

<p align="center"><sub>위는 원본 사진, 아래는 이 스타일로 다시 그린 모습입니다.</sub></p>

## 무엇인가요

Claude Code, Codex 같은 AI 에이전트용 Skill입니다. 사진 한 장을 주면 Panel 477의 원본 프롬프트대로 완성된 PNG를 그립니다.

- **어떤 그림이 되나요:** 위쪽은 원래 사진 그대로여서 찍힌 당시의 사실적인 사진 모습이 남고, 주체와 물건과 현장 분위기가 고스란히 유지됩니다. 아래쪽은 따뜻한 흰 바탕 위의 미니멀한 벡터 인포그래픽으로, 사진 속 주체와 사물을 기하학 기호로 간추려 어긋나게 배치한 둥근 모서리 컷 프레임에 나누어 담고, 굵기가 일정한 단선과 그림자 없는 평면 채색으로 그리며, 끊어지지 않는 가느다란 고리선 한 줄이 각 프레임을 꿰어 이어 동선을 만들고, 색상은 사진을 따르되 밝은 하이키로 묶어 무채색의 옅은 면을 주로 두고 채도 높은 한 가지 색으로만 핵심 지점을 밝혀 맑고 투명하며 명랑하고 절제된 인상을 줍니다. 판면은 위·가운데·아래 세 단 그리드로 짜여 무게중심이 가운데 컷에 놓이고 위아래 글 덩어리가 세로로 균형을 이루며, 네 가장자리에 또렷하고 고른 여백을 두어 그림과 글자가 화면 끝에 닿지 않고, 아래쪽 화면은 그림과 글보다 빈 여백이 훨씬 넓으며 빈 곳에는 어떤 장식도 덧붙이지 않습니다. 위에는 묶음에서 가장 큰 왼쪽 정렬 제목이 사진 속 구체적인 물건이나 동작 또는 장소에서 뽑혀 올라가고, 아래에는 가는 가로줄로 나눈 두 칸 표가 놓여 왼쪽에 체크 표시, 오른쪽에 한 줄짜리 사실 설명이 들어가며 감상은 적지 않고, 글자는 어떤 언어든 쓸 수 있으며 중국어를 쓸 때는 간체자로 통일하고, 전시 라벨처럼 사진의 기질에 맞춘 글자꼴로 산뜻하고 이성적인 스위스 편집 지면을 이룹니다.
- **키워드:** 따뜻한 흰 바탕 벡터 인포그래픽 · 어긋난 둥근 모서리 컷 프레임 · 연속 고리선 동선 연결 · 무채 옅은 면과 단일 강조색 · 전시 라벨 서체와 체크 도표
- **만들 수 있는 것:** 위아래 비교(위 사진, 아래 디자인), 좌우 비교, 디자인만, 또는 휴대폰·태블릿·PC·워치 배경화면 세트. 여러 개를 함께 고를 수 있고 비율과 픽셀도 자유입니다.
- **이런 것은 아닙니다:** 필터도 템플릿도 아닙니다. 매번 사진에서 새로 그리며, 사진 한 장이 하나의 독립된 작업입니다.

## 세 단계로 시작하기

**1. 설치.** Claude Code, Codex 등 Skills를 지원하는 에이전트에서 쓸 수 있습니다:

```bash
npx skills add https://github.com/nevertoday/xxd-panel-477 --skill xxd-panel-477
```

설치 후 에이전트 세션을 다시 시작하세요. 이 저장소를 `git clone`한 뒤 `~/.claude/skills/xxd-panel-477` 또는 `~/.codex/skills/xxd-panel-477`에 링크해도 됩니다.

**2. 에이전트가 이미지를 생성할 수 있는지 확인.** 이 Skill에는 자체 이미지 모델이 없고, 에이전트의 이미지 생성(GPT Image 2 권장)을 사용합니다.

- Codex는 내장 이미지 생성이 켜져 있으면 바로 쓸 수 있습니다.
- Claude Code처럼 내장 이미지 생성이 없는 에이전트는 OpenAI 호환 이미지 API가 필요합니다. 5분 정도면 됩니다: [이미지 생성 설정](#이미지-생성-설정).

잘 모르겠다면 그냥 써 보세요. 생성할 수 없으면 작업을 시작하기 전에 Skill이 멈추고 알려 줍니다.

**3. 사진을 보내고 한 문장으로 말하기:**

> xxd-panel-477으로 이 사진을 3:4 위아래 비교 포스터로 만들고 한국어 제목을 붙여 줘.

요청이 충분하면 바로 생성하고, 빠진 것(레이아웃, 비율, 글자)은 보통 한두 가지만 묻습니다. 결과 PNG는 `~/Desktop/xxd/xxd-panel-477/` 아래 새 폴더에 저장됩니다.

## 잘 맞는 사진

**잘 맞아요**

- 여러 사물이나 단계로 나눌 수 있는 정물과 음식: 다기 한 벌, 물뿌리개와 화분, 조각 케이크, 나란히 놓인 꽃병
- 밝고 옅은 바탕에 선명한 강조색이 하나 살아 있는 장면: 흰 침대 위의 고양이와 과일, 잔디 위의 열기구, 옅은 벽 앞의 빨간 자전거
- 요소가 또렷한 작은 장소나 동작이 분명한 사람: 맑은 날 골목, 여행가방을 끌고 복도를 걷는 사람, 햇볕 드는 카페 한쪽

**잘 맞지 않아요**

- 여러 선명한 색, 어두운 분위기, 그림자와 명암, 사실적 묘사를 원하는 경우(아래쪽은 하이키 옅은 면과 단일 강조색, 그림자 없는 평면 칠만 씁니다)
- 화면을 꽉 채우거나 가장자리에 붙이거나 빈칸에 장식을 넣고 싶은 경우(아래쪽은 여백이 그림과 글보다 훨씬 넓어야 합니다)
- 어둡고 흐리거나 인파로 붐비고 물건이 잘게 섞여 구분되지 않는 사진(분할 컷 속 기하학 기호로 추리기 어렵습니다)
- 제목이나 설명에 감상적인 문구를 넣거나 중국어 번체를 쓰고 싶은 경우(사실만 적고 중국어는 간체만 씁니다)

## 샘플

아래 이미지는 모두 이 Skill이 사진 한 장으로 만든 완성작입니다. 위아래 비교와 좌우 비교는 서로 다른 사진을 썼습니다.

### 위아래 비교: 위 사진, 아래 디자인

<table>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-01.png" alt="XXD Panel 477 · 01 · 딸기 크림 팬케이크"><br><sub>01 · 딸기 크림 팬케이크</sub></td>
    <td width="50%"><img src="./assets/examples/sample-02.png" alt="XXD Panel 477 · 02 · 핸드드립 커피 도구"><br><sub>02 · 핸드드립 커피 도구</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-03.png" alt="XXD Panel 477 · 03 · 자른 오렌지"><br><sub>03 · 자른 오렌지</sub></td>
    <td width="50%"><img src="./assets/examples/sample-04.png" alt="XXD Panel 477 · 04 · 테이블 위 토기 다기"><br><sub>04 · 테이블 위 토기 다기</sub></td>
  </tr>
</table>

<details>
<summary>15장 더 보기</summary>

<table>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-05.png" alt="XXD Panel 477 · 05 · 바늘과 실, 자투리 천"><br><sub>05 · 바늘과 실, 자투리 천</sub></td>
    <td width="50%"><img src="./assets/examples/sample-06.png" alt="XXD Panel 477 · 06 · 따뜻한 불빛의 테이블 램프"><br><sub>06 · 따뜻한 불빛의 테이블 램프</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-07.png" alt="XXD Panel 477 · 07 · 창가의 토분 다육식물"><br><sub>07 · 창가의 토분 다육식물</sub></td>
    <td width="50%"><img src="./assets/examples/sample-08.png" alt="XXD Panel 477 · 08 · 화병 속 노란 튤립"><br><sub>08 · 화병 속 노란 튤립</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-09.png" alt="XXD Panel 477 · 09 · 창가에서 낮잠 자는 노란 고양이"><br><sub>09 · 창가에서 낮잠 자는 노란 고양이</sub></td>
    <td width="50%"><img src="./assets/examples/sample-10.png" alt="XXD Panel 477 · 10 · 공원의 웰시코기"><br><sub>10 · 공원의 웰시코기</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-11.png" alt="XXD Panel 477 · 11 · 피크닉 바구니를 든 사람"><br><sub>11 · 피크닉 바구니를 든 사람</sub></td>
    <td width="50%"><img src="./assets/examples/sample-12.png" alt="XXD Panel 477 · 12 · 발코니에서 꽃에 물 주는 사람"><br><sub>12 · 발코니에서 꽃에 물 주는 사람</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-13.png" alt="XXD Panel 477 · 13 · 벤치에서 책 읽는 사람"><br><sub>13 · 벤치에서 책 읽는 사람</sub></td>
    <td width="50%"><img src="./assets/examples/sample-14.png" alt="XXD Panel 477 · 14 · 하얀 벽의 파란 문과 창"><br><sub>14 · 하얀 벽의 파란 문과 창</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-15.png" alt="XXD Panel 477 · 15 · 햇살 드는 창가 독서 공간"><br><sub>15 · 햇살 드는 창가 독서 공간</sub></td>
    <td width="50%"><img src="./assets/examples/sample-16.png" alt="XXD Panel 477 · 16 · 물 위의 작은 빨간 배"><br><sub>16 · 물 위의 작은 빨간 배</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-17.png" alt="XXD Panel 477 · 17 · 벽 옆의 빈티지 자전거"><br><sub>17 · 벽 옆의 빈티지 자전거</sub></td>
    <td width="50%"><img src="./assets/examples/sample-18.png" alt="XXD Panel 477 · 18 · 푸른 하늘 아래 초록 언덕"><br><sub>18 · 푸른 하늘 아래 초록 언덕</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-19.png" alt="XXD Panel 477 · 19 · 맑은 하늘 아래 황금 밀밭"><br><sub>19 · 맑은 하늘 아래 황금 밀밭</sub></td>
  </tr>
</table>

</details>

### 좌우 비교: 왼쪽 사진, 오른쪽 디자인

<table>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-20.png" alt="XXD Panel 477 · 20 · 산길을 걷는 등산객의 뒷모습"><br><sub>20 · 산길을 걷는 등산객의 뒷모습</sub></td>
    <td width="50%"><img src="./assets/examples/sample-21.png" alt="XXD Panel 477 · 21 · 나뭇가지에 앉은 파란 새"><br><sub>21 · 나뭇가지에 앉은 파란 새</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-22.png" alt="XXD Panel 477 · 22 · 눈밭 위의 붉은 여우"><br><sub>22 · 눈밭 위의 붉은 여우</sub></td>
    <td width="50%"><img src="./assets/examples/sample-23.png" alt="XXD Panel 477 · 23 · 하얀 화병 속 빨간 양귀비"><br><sub>23 · 하얀 화병 속 빨간 양귀비</sub></td>
  </tr>
</table>

<details>
<summary>15장 더 보기</summary>

<table>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-24.png" alt="XXD Panel 477 · 24 · 하얀 벽 앞의 몬스테라"><br><sub>24 · 하얀 벽 앞의 몬스테라</sub></td>
    <td width="50%"><img src="./assets/examples/sample-25.png" alt="XXD Panel 477 · 25 · 푸른 하늘과 해바라기"><br><sub>25 · 푸른 하늘과 해바라기</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-26.png" alt="XXD Panel 477 · 26 · 유리잔 속 아이스 오렌지 주스"><br><sub>26 · 유리잔 속 아이스 오렌지 주스</sub></td>
    <td width="50%"><img src="./assets/examples/sample-27.png" alt="XXD Panel 477 · 27 · 겹겹이 쌓은 블루베리 팬케이크"><br><sub>27 · 겹겹이 쌓은 블루베리 팬케이크</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-28.png" alt="XXD Panel 477 · 28 · 딸기 콘 아이스크림"><br><sub>28 · 딸기 콘 아이스크림</sub></td>
    <td width="50%"><img src="./assets/examples/sample-29.png" alt="XXD Panel 477 · 29 · 하얀 벽의 둥근 벽걸이 거울"><br><sub>29 · 하얀 벽의 둥근 벽걸이 거울</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-30.png" alt="XXD Panel 477 · 30 · 미니멀한 플로어 램프"><br><sub>30 · 미니멀한 플로어 램프</sub></td>
    <td width="50%"><img src="./assets/examples/sample-31.png" alt="XXD Panel 477 · 31 · 나무 선반의 도자기 컵과 접시"><br><sub>31 · 나무 선반의 도자기 컵과 접시</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-32.png" alt="XXD Panel 477 · 32 · 바닷가의 하얀 등대"><br><sub>32 · 바닷가의 하얀 등대</sub></td>
    <td width="50%"><img src="./assets/examples/sample-33.png" alt="XXD Panel 477 · 33 · 하얀 나선형 계단"><br><sub>33 · 하얀 나선형 계단</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-34.png" alt="XXD Panel 477 · 34 · 햇살 드는 아치형 현관"><br><sub>34 · 햇살 드는 아치형 현관</sub></td>
    <td width="50%"><img src="./assets/examples/sample-35.png" alt="XXD Panel 477 · 35 · 산속의 빨간 케이블카"><br><sub>35 · 산속의 빨간 케이블카</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-36.png" alt="XXD Panel 477 · 36 · 맑은 하늘 아래 하얀 돛단배"><br><sub>36 · 맑은 하늘 아래 하얀 돛단배</sub></td>
    <td width="50%"><img src="./assets/examples/sample-37.png" alt="XXD Panel 477 · 37 · 황금빛 사구의 능선"><br><sub>37 · 황금빛 사구의 능선</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-38.png" alt="XXD Panel 477 · 38 · 맑은 바다의 하얀 파도"><br><sub>38 · 맑은 바다의 하얀 파도</sub></td>
  </tr>
</table>

</details>

## 이렇게 말하면 됩니다

파라미터를 외울 필요 없이 그대로 말하세요:

| 원하는 것 | 이렇게 말하기 |
|---|---|
| 위아래 비교 | 3:4 위아래 비교로 만들어 줘 |
| 좌우 비교 | 16:9 좌우 비교, 왼쪽에 사진 |
| 디자인만 | 사진 없이 디자인만, 9:16 세로 |
| 배경화면 세트 | 휴대폰, 태블릿, PC, 워치 배경화면을 통일된 세트로 |
| 여러 비율 | 같은 사진으로 1:1, 3:4, 16:9 한 장씩 |
| 내 글자 그대로 | 제목은 「바람이 지나가는 곳」, 한 글자도 바꾸지 마 |
| 글자 없음 | 글자는 하나도 넣지 마 |
| 글자 언어 | 글자는 일본어로 |
| 폴더 전체 | 이 폴더의 사진을 전부 위아래 비교로 |
| 지난번과 같이 | 지난번 설정 그대로 |

명령줄이 편하다면 파라미터가 위와 일대일로 대응합니다:

```text
/xxd-panel-477 photo.jpg --mode top-bottom --size 3:4 --text prompt --locale ko-KR
/xxd-panel-477 photo.jpg --mode design-only --size 9:16 --text none
/xxd-panel-477 ./photos --mode left-right --size 16:9 --text prompt --locale en-US
```

전체 파라미터는 [파라미터 목록](#파라미터-목록)에 있습니다.

## 자주 묻는 질문

**원본 사진이 꼭 들어가나요?** 아니요. "디자인만"이나 배경화면을 고르면 화면 전체가 디자인입니다.

**글자는 누가 쓰나요?** 기본적으로 이미지 모델이 사진을 보고 쓰고, 여러분은 언어만 고릅니다. 직접 쓴 글자를 주면 한 글자도 바꾸지 않고, 글자 없이도 만들 수 있습니다. 사실처럼 보이는 정보(지명, 날짜, 숫자)는 여러분이 준 것이나 사진에 보이는 것만 쓰고 지어내지 않습니다.

**마음에 들지 않으면요?** "한 장 더"라고 하세요. 이전 결과를 고치는 대신 원본 사진에서 다시 그리므로 매번 결과가 다릅니다.

**여러 장을 한꺼번에 하면 섞이지 않나요?** 섞이지 않습니다. 사진마다 따로 생성하고 다른 사진의 색, 글자, 구도를 빌리지 않습니다. 설정은 한 번만 묻습니다.

**제 사진은 어디로 가나요?** 에이전트가 쓰는 이미지 모델로만 갑니다. Skill은 다른 곳에 올리지 않고 접속 주소나 키도 표시하지 않습니다.

**다른 Panel과는 어떤 관계인가요?** XXD Panel은 번호마다 스타일이 하나씩인 독립된 모음입니다. 마음에 드는 것만 설치해도 됩니다. 사진에 맞는 스타일을 AI가 추천하게 하거나 여러 개를 비교하려면 카탈로그 [xxd-panel-all](https://github.com/nevertoday/xxd-panel-all)을 쓰세요.

## 원본 프롬프트

이 스타일은 샤오샤오둥이 쓴 [원본 프롬프트](references/original-prompt/zh-CN.md)(중국어)만으로 정해집니다. Skill은 여러분이 고른 레이아웃, 크기, 글자 설정을 뒤에 덧붙일 뿐, 요약하거나 번역하거나 고쳐 쓰지 않습니다.

참고 번역(읽기용이며 이미지 생성에는 쓰지 않음): [English](references/original-prompt/en.md) · [日本語](references/original-prompt/ja.md) · [한국어](references/original-prompt/ko.md) · [العربية](references/original-prompt/ar.md)

## 이미지 생성 설정

`gpt-image-2`(또는 호환 모델)를 제공하는 OpenAI 호환 API와 그 API 키가 필요합니다. 아래 방법은 별도 설정을 만들어 Codex 자체 설정에는 영향을 주지 않습니다:

```bash
mkdir -p ~/.xxd-imagegen
cat > ~/.xxd-imagegen/config.toml <<'EOF'
model_provider = "image"

[model_providers.image]
base_url = "https://api.openai.com/v1"   # 또는 호환 엔드포인트
env_key = "XXD_IMAGE_API_KEY"
EOF

# ~/.zshrc 또는 ~/.bashrc에 넣어 에이전트도 읽을 수 있게
echo 'export XXD_IMAGEGEN_CODEX_DIR=~/.xxd-imagegen' >> ~/.zshrc
echo 'export XXD_IMAGE_API_KEY=내-키' >> ~/.zshrc
```

터미널과 에이전트를 다시 연 뒤, 이 Skill 폴더에서 한 번 확인하세요:

```bash
python3 scripts/configured_imagegen.py probe
```

`"ok":true`가 나오면 성공입니다. 사용 가능 여부만 보여 주고 주소나 키는 출력하지 않습니다. Codex가 이미 호환 API로 이미지를 만들고 있다면 이 단계는 필요 없습니다.

## 파라미터 목록

| 파라미터 | 값 |
|---|---|
| `--mode` | `top-bottom` 위아래 비교 · `left-right` 좌우 비교 · `design-only` 디자인만 · `wallpaper-pack` 4종 배경화면; 여러 개 선택 가능 |
| `--size` | `auto` 추천 · `source` 사진 비율 · `1:1` `3:4` `4:3` `4:5` `5:4` `2:3` `3:2` `9:16` `16:9` `21:9` `5:7` `7:5` · 정확한 픽셀(예 `2160x3840`); 여러 개 선택 가능 |
| `--text` | `prompt` 사진을 보고 작성 · `exact` 내 글자 그대로(`--copy "…"`와 함께) · `none` 글자 없음 |
| `--locale` | 글자 언어. 예: `zh-CN` `en-US` `ja-JP` `ko-KR` `ar` |
| `--wallpaper` | `linked` 통일된 세트 · `independent` 네 장 각각 독립 |
| `--wallpaper-size` | 기기별 픽셀. 예: `phone=1440x3200,desktop=3840x2160` |
| `--out` | 출력 루트 변경(기본 `~/Desktop/xxd/xxd-panel-477/`) |
| `--prefs` | `last` 지난번 그대로 · `edit` 지난번에서 수정 · `new` 새로 고르기 · `off` 이번엔 기억 안 함 · `clear` 기록 삭제 |

- 값이 모두 있으면 묻지 않고, 빠진 것만 묻습니다. `photo.jpg` 대신 폴더를 주면 일괄 처리합니다.
- 조합은 한 장씩 생성합니다. 모드 2개 × 크기 3개 = 6장이며, 잘라 낸 것이 아니라 캔버스마다 구도를 새로 잡습니다.
- 비교 이미지는 정확히 50:50입니다. 보통 모델은 디자인 쪽만 그리고 스크립트가 원본 사진을 그대로 옆에 붙이므로, 경계는 가운데이고 사진은 바뀌지 않습니다.
- 파일 이름은 `source-001-street-top-bottom-3x4-1152x1536.png` 형식이며 모두 작업 폴더 하나에 평평하게 저장됩니다.
- 레이아웃, 크기, 글자 방식과 언어만 기억하고 사진, 문구, 키는 저장하지 않습니다.

<!-- xxd-readme-ads:start -->
## XXD 소개

XXD는 Xiaoxiaodong 브랜드 이름의 약자입니다. 이 프로젝트는 [@xiaoxiaodong01](https://x.com/xiaoxiaodong01)이 만들고 관리합니다.

## Xiaoxiaodong 멀티플랫폼 멤버십 · CNY 699/년

> **광고 안내:** 아래 QR 코드와 멤버십·유료 서비스 링크는 XXD의 홍보 정보입니다. 스캔이나 구매는 선택 사항이며 이 프로젝트 이용에는 영향을 주지 않습니다.

연간 멤버십 하나로 **Knowledge Planet + XXD 회원 프롬프트 라이브러리 + 모든 General Skills 멤버십**을 함께 이용할 수 있습니다. 각각 따로 구매할 필요가 없습니다.

<!-- xxd-panel-command-system:start -->

### Skills가 함께 작동하는 방식

| 등급 | 포함 내용 | 역할 |
|---|---|---|
| **General** | [`xxd-panel-all`](https://github.com/xiaoxiaodong-ai/xxd-panel-all) | 사용 가능한 번호형 Skills를 찾고, 이미지·주제·용도에 맞춰 추천하며, 여러 스타일과 일괄 작업을 정리합니다. |
| **Soldier** | `xxd-panel-NNN` | 각 번호가 고유한 원본 프롬프트와 미학에 따라 General이 배정한 구체적인 작업을 완성합니다. |

<!-- xxd-panel-command-system:end -->

### 회원 혜택

1. **WeChat 일대일 AI 학습·프로젝트 상담**
   아래 QR 코드로 Xiaoxiaodong의 WeChat을 추가해 AI 학습, 도구, 실제 프로젝트를 일대일로 상담하고 실용적인 답변과 안내를 받을 수 있습니다. 대표적인 질문은 회원 자료로 정리됩니다.
2. **계속 업데이트되는 회원 프롬프트 라이브러리**
   [XXD 회원 프롬프트 라이브러리](https://vip.xiaoxiaodong.ai/)에는 현재 약 14만 개의 프롬프트가 있으며, 계속 정리하고 확장합니다.
3. **모든 General Skills와 사용 지원**
   하나의 멤버십으로 모든 General Skills를 이용하고, 사용 중 도움이 필요할 때 안내와 Q&A를 받을 수 있습니다.
4. **필요성이 높은 요청을 우선 검토**
   회원이 제안한 수요가 높고 꼭 필요한 프롬프트와 Skills는 우선 검토하고 개발합니다.

### 가입 방법

- [회원 웹사이트에서 직접 가입](https://vip.xiaoxiaodong.ai/)할 수 있습니다.
- 또는 아래 QR 코드로 Xiaoxiaodong의 WeChat을 추가해 일대일 가입 지원을 받을 수 있습니다.

<p align="center"><a href="https://xiaoxiaodong.pages.dev/assets/wechat-qr.png"><img src="https://xiaoxiaodong.pages.dev/assets/wechat-qr.png" alt="Xiaoxiaodong 연락처" width="280"></a></p>
<!-- xxd-readme-ads:end -->

## 라이선스

**비상업적 이용은 무료이며, 상업적 이용은 별도 허가가 필요합니다.** 이 프로젝트(Skill, 원본 프롬프트, 스크립트, 문서)는 [PolyForm Noncommercial 1.0.0](LICENSE)을 따릅니다. 소스는 공개되어 있지만 OSI가 정의한 오픈 소스는 아닙니다.

- **무료:** 개인 학습과 취미 창작, 내 사진으로 만든 이미지를 보관하거나 개인 계정에 공유하는 것(광고, 협찬, 상품 홍보 제외), LICENSE를 함께 제공하는 비상업적 수정과 재배포.
- **개인의 상업적 이용은 허가 필요:** 의뢰받은 유료 작업, 광고·상품 홍보 콘텐츠, 소량 굿즈 판매, 유료 강의나 커뮤니티. 대체로 협의할 수 있으며 작성자의 서면 확인을 기준으로 합니다.
- **기관 이용은 계약 필수:** 회사, 스튜디오, MCN, 브랜드 등의 모든 상업적 이용(내부 이용 포함)과 앱, 웹사이트, SaaS, API로의 통합.
- **허가하지 않음:** Skill, 프롬프트, 샘플의 재판매, 이름 변경, 재포장 배포.
- Xiaoxiaodong 멤버십에는 상업 라이선스가 포함되지 않습니다. 샘플의 원본 사진은 각 촬영자에게 권리가 있으며 효과를 보여 주기 위해서만 싣습니다.

신청하려면 Xiaoxiaodong의 WeChat을 추가하고 "상업 라이선스"라고 적어 주세요. 전체 조건과 QR 코드는 [상업 라이선스 안내](COMMERCIAL.md)(중국어·영어)에 있습니다.
