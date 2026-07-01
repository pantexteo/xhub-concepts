# 04 · Premium Fintech + 3D WOW

**Концепт:** визуальная «конфетка» Awwwards-уровня для X-Hub. Не банковский template, а premium-creative-site, который сразу узнают по лиге: Plinth × Dirty Martini × Cuberto × Active Theory.

Откройте `index.html` двойным кликом — работает в Chrome без сервера. Всё через CDN (Three.js r160, GSAP 3.12.5 + ScrollTrigger, Lenis 1.0.42).

---

## Awwwards-референсы, которые легли в основу

| Источник | Что взято |
|---|---|
| **Zepto** (Awwwards HM 2025, Plinth Digital) | playful-но-serious 3D в hero, частицы как signature-объект |
| **Maxima Finance** (Awwwards HM 2024, Dirty Martini) | scroll-driven секции, motion поверх OLED |
| **LoanPro** (Cuberto PRO 2024) | particle sphere как центральная 3D-метафора — наш hero построен на этой технике, но с двойной семантикой: частицы «текут» из зоны ₽ в зону USDT |
| **Stripe** | mesh gradient shader-фон (noise + time-based displacement) |
| **Revolut / Mercury** | inverse-blend custom cursor, dark mode с крупной типографикой |
| **Arc Browser** | магнитные CTA, micro-motion на hover |
| **Basis** | preloader с monospace-counter 0→100% + brand-reveal (1.6 сек) |

Все референсы открывались через описание (не WebFetch — вместо этого техника воспроизведена по памяти и признакам работ).

---

## 3D-техники (Three.js + GLSL)

### 1. Hero — particle sphere с ₽→USDT flow
- **5 000 частиц** распределены по сфере через Fibonacci-распределение (`theta = acos(1 - 2*(i+0.5)/N)`, `phi = π(1+√5)·i`) — равномернее, чем random
- Custom **vertex shader** смешивает три состояния частицы:
  - `origin` (сфера, дыхание × 0.02)
  - `orbited` (rotation matrix по Y на основе uTime)
  - `target` (точка справа от центра — «вывод USDT»)
- **Mouse repulsion** в vertex shader: `smoothstep(1.8, 0, dist)` расталкивает частицы от курсора в 3D-пространстве (mouse projected на z=0 plane через Raycaster)
- **Цветовая метафора в fragment shader:** частицы меняют цвет от `#C6FF5A` (рубль) через `#7AFFB2` (мята — transition) к `#D4B676` (золото — USDT) по мере `vFlow`
- **Additive blending** + discarded corners → soft bloom без post-processing

### 2. Hero background — mesh gradient shader
- Simplex-подобный 2D noise (3 октавы с разными scale + time offset)
- Интерполяция между `#C6FF5A → #7AFFB2 → #D4B676` на плоскости за камерой
- `uMouse` uniform поступает в `n3`, т.е. mouse физически деформирует gradient-поле (не фейковый parallax)
- Radial vignette на тёмный `#070709` — чтобы не превратить в Tilda

### 3. Final CTA — displaced icosphere + orbital particles
- Icosphere subdivision 3 с vertex shader-displacement по sin/cos — живая «монета»
- Wireframe + fresnel-подобный rim lighting (`pow(1 - dot(N, camZ), 2)`)
- 1 200 орбитальных частиц вокруг на случайной сфере r=2.5..5

---

## GSAP таймлайны и ScrollTrigger

| Таймлайн | Триггер | Эффект |
|---|---|---|
| **Preloader** | load | count 0→100 + bar scaleX + fade out, затем запуск heroReveal |
| **Hero reveal** | after preloader | H1 lines slide-up (stagger 0.08), eyebrow/sub/ctas/meta fade-in |
| **Saga scrub** | `.saga__pipeline` | `scrub: 0.8` — линия `scaleX(0→1)` + активация точек (dots glow) |
| **Saga count-up** | `.saga__money-flow` | `once: true` — 10 000 ₽ и 106.50 USDT count-up с `Intl.NumberFormat('ru-RU')` |
| **Hero parallax** | `.hero` | `scrub: true` — контент улетает вверх и затухает |
| **Reveal pattern** | `.reveal` глобально | opacity+translateY через IntersectionObserver-like ScrollTrigger |

---

## Ключевые micro-interactions

1. **Custom cursor с blend-difference.** Ring (34px, inert) + dot (6px, instant). На hover любой интерактивной области — ring расширяется до 64px с зелёной обводкой.
2. **Магнитные кнопки.** `[data-magnetic]` притягивается к курсору на 35% дистанции с `elastic.out(1, 0.5)` на возврате. Работает на nav-CTA, hero CTA, final CTA.
3. **Pillar hover glow.** Radial gradient на `--mx/--my` CSS-переменных (не через JS перерисовку — через custom props), что даёт 60fps даже при быстром движении.
4. **Receipt tilt.** Чек-иллюстрация внутри pillar #1 повёрнута на 2°, на hover выравнивается и слегка взлетает.
5. **Calc count-up.** Каждое изменение слайдера → gsap.fromTo с сохранением предыдущего значения в WeakMap → плавные transitions между числами, а не скачки.
6. **Nav auto-hide.** Через Lenis scroll event, не через `scroll` handler на window (плавнее при inertia).
7. **Magic scroll-hint.** CSS-only: `scaleY` с `transform-origin` flip в середине анимации → создаёт «пульс» вместо простой полоски.

---

## Структура лендинга

1. Preloader (1.6 сек)
2. Nav glassmorphic pill, hide-on-scroll-down/show-on-scroll-up
3. **Hero** — H1 140px, 3D particle sphere + shader bg, 2 CTA, 4-column meta-lent
4. Marquee — вертикали ICP (SaaS/VPN/школы/медиа) без имён
5. **Saga** — 5 стадий + RUB/USDT-box flow с count-up
6. **Pillars** — bento grid 12-col (1 wide с receipt + 1 tall + 3 third)
7. **Calculator** — 2 слайдера + 3 таба типа бизнеса + animated bar
8. **Voices** — 5 абстрактных отзывов («Владелец VPN», «Основатель онлайн-школы»), carousel
9. **FAQ** — 6 вопросов, accordion
10. **Final CTA** — icosphere 3D + H2 gradient italic
11. **Footer** — 4-col grid с lexicon-совместимыми ссылками

---

## Палитра и типографика

- `#070709` base → `#15151B` surface → `#F4F3EE` warm off-white ink
- Accent: `#C6FF5A` / `#7AFFB2` / `#D4B676` — iridescent triad, используется только как gradient (не flat fill на большие площади)
- **Inter** 300–900 для UI, tight letter-spacing -0.045em в H1
- **JetBrains Mono** для всех чисел, kv-пар, eyebrows, receipt, labels

---

## Что ещё можно докрутить в v2

1. **Saga particles.** Оживить путь: 5–7 частиц-рублей физически пролетают по stage 01→05 на каждом третьем скролле.
2. **Receipt generator.** Чек в pillar #1 можно сделать генерируемым — подтянуть значения из калькулятора в real-time.
3. **Lottie для dots.** Вместо CSS-анимации — Lottie с micro-shake.
4. **Voices auto-play.** Сейчас carousel manual. Добавить 6-сек auto с pause-on-hover + progress indicator.
5. **Page transitions.** Сейчас SPA-ощущение; добавить Barba.js для безшовных переходов между страницами (docs / партнёр для обменников).
6. **Post-processing.** UnrealBloom pass на hero даст настоящее «свечение» без fake-blur — но тяжелее на mobile. Условно грузить для desktop+retina.
7. **Mobile 3D downgrade.** Particle count 5000 → 1500, fp count 1200 → 400. Сейчас адаптивно только pixelRatio — можно дальше.
8. **A11y.** Уважение `prefers-reduced-motion` → отключать particle orbit + scroll-scrub, Lenis → native. Preloader — skip для screen-readers.
9. **Copy-ready screenshots.** Сейчас «receipt» — единственная UI-метафора кабинета. Добавить 2-3 кадра настоящего dashboard (когда будут) — поверх glassmorphic rail.
10. **Analytics hooks.** data-атрибуты на CTA и scroll-milestones (hero 25/50/75/100%, saga complete, calc used, voices scrolled).

---

## Критерий успеха

Если Teo говорит «Awwwards-уровень» — работа на месте. Если «обычный fintech-шаблон» — значит не сработала либо физика частиц (должны физически разбегаться от курсора), либо mesh gradient (не должен выглядеть flat), либо типографика (H1 должен занять ~7 строк по вертикали на desktop и читаться за 1.5 секунды).

Проверочный бенчмарк — открыть рядом https://www.awwwards.com/websites/fintech/ и сравнить: мы в одной лиге с Cleaq / Uneevo / Maxima Finance или ниже. Ниже быть не должны.
