<p align="center">
  <a href="README.es.md">Español</a> · <a href="../README.md">English</a> · <a href="README.zh.md">简体中文</a> · <a href="README.ja.md">日本語</a> · <strong>한국어</strong> · <a href="README.hi.md">हिन्दी</a> · <a href="README.ru.md">Русский</a> · <a href="README.fr.md">Français</a> · <a href="README.de.md">Deutsch</a> · <a href="README.tr.md">Türkçe</a> · <a href="README.pt.md">Português</a>
</p>

<a href="https://yakotoshi.github.io/radeon-7800-xt-3d/?lang=ko"><img src="cover.ko.png" width="100%" alt="AMD Radeon RX 7800 XT · 직접 분해하는 3D 모델"></a>

<p align="center">
  <strong><a href="https://yakotoshi.github.io/radeon-7800-xt-3d/?lang=ko">3D 모델 열기</a></strong> · <a href="https://github.com/yakotoshi/radeon-7800-xt-3d/raw/refs/heads/main/index.html">HTML 다운로드</a> · <a href="#controls">조작법</a> · <a href="#sources">출처</a>
</p>

## 팬 아래에는 무엇이 있을까요?

덮개와 방열판을 들어 올리면 메모리 칩 8개로 둘러싸인 Navi 32 GPU가 보입니다. 기판을 뒤집고 GPU 바로 뒤의 작은 커패시터를 확대해 보세요.

**부품 2,133개**를 하나씩 선택하고 분리해서 돌려 볼 수 있습니다. 각 부품에 간단한 설명이 있고 ‘작동 원리’를 열면 더 자세히 알아볼 수 있습니다.

<a href="https://yakotoshi.github.io/radeon-7800-xt-3d/?lang=ko&amp;view=exploded"><picture><source media="(prefers-reduced-motion: reduce)" srcset="../explore.png"><img src="../teardown.webp" width="100%" alt="분해도, GPU, 기판 뒷면의 부품"></picture></a>

### 1분 체험

1. **투어 시작**을 선택하세요. 소리 없이 2분 17초 동안 진행됩니다.
2. 방열판이 들리는 [**0:42**](https://yakotoshi.github.io/radeon-7800-xt-3d/?lang=ko&t=42) 무렵에 일시 정지하세요.
3. **부품**을 열고 [**0408**](https://yakotoshi.github.io/radeon-7800-xt-3d/?lang=ko&t=42&part=0408)을 검색하세요. 세라믹 커패시터를 선택하면 확대됩니다.
4. **분리**를 선택하세요. 점선이 원래 자리를 알려 줍니다. **단독 보기**로 접점을 가까이에서 살펴보세요.
5. **계속**을 선택하세요. 커패시터가 제자리로 돌아가고 방열판은 멈췄던 지점부터 다시 움직입니다.

<a id="controls"></a>
## 조작법

| 동작 | 스마트폰 | 컴퓨터 |
| --- | --- | --- |
| 회전 | 한 손가락으로 드래그 | 왼쪽 버튼으로 드래그 또는 방향키 |
| 확대·축소 | 두 손가락을 모으거나 벌리기 | 원하는 곳에서 휠 돌리기 |
| 화면 이동 | 두 손가락으로 드래그 | 오른쪽 또는 가운데 버튼으로 드래그 |
| 시선 축 회전 | 두 손가락으로 돌리기 | Shift + 드래그 또는 Q / E |
| 부품 확대 | 두 번 탭 | 더블 클릭 또는 F |
| 카드 뒤집기 | 뒤집기 버튼 | B |
| 화면 맞춤 | 프레임 버튼 | Home |

### 시작하기

스마트폰이나 컴퓨터에서 WebGL을 지원하는 브라우저로 모델을 여세요. 지구본 아이콘으로 언어를 바꿀 수 있습니다. 컴퓨터에서는 `index.html`을 다운로드해 오프라인으로 열 수도 있습니다.

장면, 3D 형상, 설명, 11개 언어 전체, [Three.js](https://threejs.org/)와 [Manrope](https://github.com/sharanda/manrope) 글꼴 및 각각의 라이선스가 하나의 HTML 파일에 들어 있습니다. 별도 빌드나 서버가 필요 없습니다.

<a id="sources"></a>
## 모델의 정확도

**Radeon RX 7800 XT Made by AMD** 레퍼런스 설계를 바탕으로 했습니다. 기판 양면과 냉각 장치, 고정부품은 사진에서 복원했습니다. 치수와 가려진 표면, 배선, 일부 작은 부품은 추정한 것입니다. 확인되지 않은 정격값과 회로 내 역할은 부품 설명에 표시했습니다.

납땜된 부품도 가상으로 분리할 수 있습니다. 이 교육용 모델은 카드의 작동 원리를 보여 줍니다. 수리 절차는 사용 중인 기판의 기술 문서를 참조하세요.

- 레퍼런스 카드 사양 — [AMD](https://www.amd.com/en/products/graphics/desktops/radeon/7000-series/amd-radeon-rx-7800-xt.html)
- 기판과 전원 공급 — [Igor’sLAB](https://www.igorslab.de/en/radeon-rx-7800xtx-and-rx-7700xt-review/4/)
- 냉각 장치 — [Igor’sLAB](https://www.igorslab.de/en/radeon-rx-7800xtx-and-rx-7700xt-review/5/)
- 분해 사진 — [TechPowerUp](https://www.techpowerup.com/review/amd-radeon-rx-7800-xt/3.html) · [Hardware Busters](https://hwbusters.com/gpu/amd-radeon-rx-7800-xt-rx-7700-xt-performance-power-analysis-noise-output/5/)
- 외관, 단자와 치수 — [LanOC](https://lanoc.org/review/video-cards/amd-radeon-rx-7800-xt?start=2)
