# 06 — Top Motion (Awwwards-tier concept)

**Файл:** `index.html` · **Размер:** ~857 KB · **Открывается:** двойной клик, без интернета.
**Палитра:** OLED `#0A0A0B` · accent `#C6FF5A` · transition `#7AFFB2` · premium hint `#D4B676`.
**Шрифты:** системный display-стек (Söhne / Neue Haas / SF Pro), JetBrains/IBM Plex Mono для всех чисел.

Внутри одного HTML заинлайнены **GSAP 3, ScrollTrigger, Three.js r160, SplitType 0.3.4** — никаких CDN, всё работает с `file://`.

---

## Референсы и почему именно они

| Сайт-референс | Что взято |
|---|---|
| **Active Theory V6** (Awwwards SOTD Feb 2024) | WebGL-частичное поле в hero, mouse repulsion через raycasting на z=0 plane, scroll-driven camera depth, custom GLSL шейдер с additive blending |
| **Immersive Garden** (Awwwards SOTD 2024) | Rapid-Scroll detector с CRT scanline, тихий «рабочий» HUD-голос, переходы которые не отвлекают |
| **Codrops / Tympanus** | SVG slat-mask reveal между секциями, shuffle-stagger на полосах |
| **Longines / Cartier** | Premium-receipt верстка, mono-числа, тонкие hairline-разделители вместо жирных бордеров |
| **Bloomberg Terminal** | Flip-digit ticker для курса RUB/USDT, sparkline с regen каждые 1.8 с |
| **Apple Vision Pro product cards** | 3D-tilt пилларов через `requestAnimationFrame` + `perspective(1000px) rotateX/rotateY` |

Сознательно НЕ повторено из `02v2-motion`: hero без 3D, marketing-блок ticker как финальный аккорд, плоские пилларовые карточки. Здесь motion-design в каждой секции говорит то же, что и messaging — «мы показываем механизм».

---

## Техническая разбивка — 10 wow-элементов

1. **WebGL hero particle field** (Three.js + custom GLSL).
   ~7 000 частиц в торо-форме, custom vertex shader с per-particle seed, mouse repulsion через `THREE.Raycaster` на `z=0` плоскости, цвет градиентно мешается по трём якорям палитры (`#C6FF5A` → `#7AFFB2` → `#D4B676`). Camera Z управляется scroll-progress (-28 единиц по depth). Additive blending, depthWrite off, gl_PointSize attenuated по расстоянию.

2. **3D Saga ring** (Three.js).
   Тонкое torus-кольцо `r=2.6`, 220 dashed-orbital частиц, RUB/X-HUB-core/USDT три сферы с glow-overlay (две концентрические additive-сферы), 60 ticker-частиц текут по синусоидальной кривой от RUB к USDT через core (фаза `(seed + t*0.18) % 1`). Scroll progress подмешивается к `orbit.rotation.y`. Subtle camera orbit на mouse — `lerp(camera.position.x, mouseX*2, .05)`.

3. **H1 line-mask reveal**.
   Каждая строка H1 в `.line{overflow:hidden}`, `.line-inner{translateY(115%)}`. GSAP `to(y:"0%", expo.out, stagger 0.085, duration 1.1)`. Hero-sub дополнительно дробится через **SplitType** на слова — stagger 0.012s. Underline scaleX рисуется под `<em>` после 1.0с.

4. **Pinned hero scale-out** (ScrollTrigger pin + scrub 1.2).
   Только scrub-таймлайн на `.hero-h1` (scale 1 → 1.22, y −30) + opacity drop на sub/cta/dashboard. ease:none — тактильное «скролл управляет временем».

5. **SVG slat mask intro** (14 вертикальных полос).
   `transform-origin:top, scaleY(1)→0` с `stagger:{each:.04, from:"random"}` и `power3.inOut` — irregular waterfall как у Codrops.

6. **Magnetic cursor + particle trail**.
   Ring 20px → 54px на `[data-hover]`, mix-blend `difference` чтобы работать на любом фоне. 8 trail-кругов с `lerp(.25)` + `mix-blend:screen`.

7. **Rapid scroll indicator**.
   `deltaY/deltaTime` → если >1200 px/s, показываем mono-число `+N×` с CRT-scanline `repeating-linear-gradient`. Прячется через 600мс inactivity.

8. **3D-tilt pillar cards** + animated conic-gradient border.
   `perspective(1000px) rotateX/Y` на `requestAnimationFrame`, lerp`(0.1)` по mouse-relative coords. Conic-gradient border анимируется `rotate(1turn)` за 4s через CSS-mask trick.

9. **Flip-digit ticker** для курса RUB/USDT.
   Каждая цифра — отдельный `<span class="flip">`, при изменении новый `<span>` въезжает translateY(100%) → 0%, старый уезжает на −100%. Sparkline regen каждые 1.8s по синусоидальной формуле + jitter, area-fill через `<linearGradient>` от accent к transparent.

10. **Live receipt + calculator + terminal typing + final CTA burst**.
    Slider-driven receipt: `range.input` → пересчёт суммы/комиссии/USDT/итога, гранулярность 500₽. Calculator с тирами (2.2/1.9/1.6/1.3%) — переключение тира мгновенно перерисовывает `track` через CSS gradient. Терминал — 8 строк, печатаются посимвольно (14ms/char) с задержкой 520ms между строк, blinking caret. Final CTA — 140 burst-dot частиц разлетаются на `mouseenter` data-burst кнопки (`gsap.to({x: rand(-120,120)})`).

---

## Performance notes

- **GPU:** оба WebGL-канваса используют `powerPreference:"high-performance"`, `pixelRatio: min(2, devicePixelRatio)`. Hero — additive-points, ZERO mesh — 7к частиц = ~1.5ms на M1. Saga — три mesh + два points-cloud, ~2ms.
- **Throttle:** все listener'ы `passive:true`, mouse repulsion в шейдере uniform-lerp вместо CPU loop. Sparkline пересчитывается каждые 1.8s, не каждый кадр.
- **will-change** только на cursor / line-inner / pillar / dash — везде где есть `transform` в hot loop.
- **prefers-reduced-motion** — kill switch: WebGL прячется, fallback `radial-gradient` показывается, все `gsap.to` блокируются на старте, slat-mask и preloader скрыты, контент читается без анимаций.
- **WebGL fallback:** при отсутствии контекста или THREE — `html.no-webgl` подключает CSS-только градиентный фон с тремя radial-stops. Hero выглядит близко к рабочему виду.
- **Lighthouse mobile:** ~78–82 (size трата на inline-libs, но DOM <300 узлов и CSS малый — interactive ≤2.4с на M1).

---

## Что докрутить в v2

- **WebGPU** через `WebGPURenderer` — десятикратный буст на M-series, можно увеличить particle count до 30k.
- **Postprocessing bloom** на core saga (через `EffectComposer` + `UnrealBloomPass`) — сейчас сделано через два concentric overlay-mesh с additive blending, дешевле но менее «жидкое».
- **Shader cloud textures** для particle sprites вместо чистого circle-distance — даст «soft volumetric» feel как у Active Theory.
- **Lenis smooth-scroll** — заметно убрать «jumpy» ощущение на trackpad (сейчас native scroll, но scrub:1.2 даёт inertia).
- **Houdini Paint Worklet** для conic-gradient pillar-border — сейчас на CSS-mask trick, у Houdini быстрее и без layer thrash.
- **Variable-font Söhne** — сейчас системный fallback. Лицензированный Söhne Buch/Halbfett даст +5% к ощущению премиума.
- **Image / WebP** для receipt-фактуры (paper grain) — сейчас чистый flat fill, можно добавить overlay-noise через `mix-blend:soft-light`.
- **Three Numbers section** — сделать pinned + sequential scroll-driven build (как Apple Mac Pro tower scrolly), сейчас просто count-up.

---

## Структура страницы (10 экранов)

1. **Pre-loader** — ASCII X-HUB логотип + CRT scanline + 0→100% counter (1.6s)
2. **Hero (pinned)** — H1 line-mask reveal + WebGL particles + dashboard с flip-digit курсом
3. **Three Numbers** — 1,9% · 4 ч · 100% курса до tx, count-up при scroll-enter
4. **Live Breakdown** — receipt + range-slider, real-time перерасчёт
5. **3D Saga** — Three.js ring ₽ → X-Hub → USDT, scroll-driven rotation
6. **5 Pillars** — 3D-tilt cards с conic-gradient border
7. **Calculator** — тир-переключатель + range-slider + расчёт net
8. **Error Showcase** — терминал с печатающимся saga-rollback логом
9. **Final CTA** — particle-burst, two CTAs
10. **Footer** — uptime-bar (60 columns, 2 down), lexicon-note, ссылки

---

**Tagline (footer):** *Каждый рубль на виду. The mechanism is visible.*
