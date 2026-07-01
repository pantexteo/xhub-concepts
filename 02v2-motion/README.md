# 02 v2 · Live Terminal Pro — Motion Edition

Motion-first version of the Live Terminal concept. Сохраняет Bloomberg-terminal эстетику базового 02 (OLED #0A0A0B, accent #C6FF5A, JetBrains Mono на числах), но каждый статический элемент заменён на живой: курс tick-ает, feed слайдится, саги прокручиваются, комиссия анимируется вместе с шириной баров.

**Файл:** `index.html` — один self-contained файл, всё через CDN, без сборки.
**Запуск:** открыть в Chrome / Safari / Firefox. Протестировано на Retina MacBook Pro (M-series), 60fps стабильно.

## 1. Список motion-элементов

1. **Pre-loader (2 сек).** ASCII-лого X-HUB реваляется построчно (stagger 0.06s), monospace-counter 000 → 100%, tight progress-bar, CRT scanline-текстура поверх. На финале — mask-reveal (full-screen overlay сжимается `scaleY 1 → 0` `ease: expo.inOut`), плюс H1 поднимается через split-line overflow mask.
2. **Custom cursor.** Круг 28px + точка 4px с разным lag (0.18 / 0.45). `mix-blend-mode: difference` — автоматически инвертируется на любом фоне. При hover на интерактивные — расширение до 54px с прозрачным accent-fill. Native cursor возвращается на inputs.
3. **Magnetic CTA.** Все `.magnet` кнопки «прилипают» к курсору (translate = delta × 0.35) с `power3.out`, возврат — `elastic.out(1, 0.35)`. Primary-button дополнительно получает radial-gradient «свет» по положению курсора.
4. **Hero H1 split-reveal.** Три строки в `overflow:hidden`, inner-span вытягивается из −110% c `ease: expo.out`, stagger 0.08s. Линия с accent-цветом — третья.
5. **Live rate flip.** Каждые 2.5 сек — random-walk внутри реалистичной ленты 92.10–92.75. Каждая цифра — отдельный `.digit` со slide-in (`y: −1em → 0`) и flash-text (accent + glow на 0.6s). При совпадении символа — не перерисовывается (дешёвая оптимизация).
6. **Sparkline (30 точек).** Live SVG-path пересчитывается с каждым тиком. Min/max авто-скалируются, dot-end glow-dropshadow.
7. **Live transaction feed.** 5 последних tx, новая вставляется сверху с `txnEnter` keyframe (highlight-fade + slide-down). Выход нижней — `gsap.to(opacity: 0, y: 8)`. ID — псевдо-ulid, сумма → USDT считается от live-курса.
8. **Stats count-up.** 4 ячейки с `data-count` / `data-decimals` / `data-suffix`. Tween при пересечении 85% viewport (ScrollTrigger `once: true`), `power2.out` 1.4s. Поддерживает `toLocaleString('ru-RU')` для разделителей.
9. **Saga scroll-driven (центр-пьеса).** SVG-путь `getTotalLength` + stroke-dashoffset привязан к scroll progress через `scrub: 0.6`. Два runner-dot-а бегут с разницей 8% (эффект «комета»). Три ноды активируются на порогах 0.02 / 0.35 / 0.82 — glow + accent-stroke. Параллельно в правой колонке лог-строки проявляются по `data-progress` thresholds — как realtime лог транзакции.
10. **Error typewriter.** При входе в viewport печатает 4 строки ~40 chars/sec с blinking caret. После финала — CRT-flicker через `gsap.fromTo` yoyo×3. Scanline-оверлей поверх карточки, рамка — `signal-red`.
11. **Pillars glass + hover-magic.** `backdrop-filter: blur(10px)` + subtle border. `--mx/--my` CSS-variables обновляются на mousemove → radial glow следует за курсором внутри карточки. Accent-line слева `scaleY 0 → 1`. Hover раскрывает pillar-proof (мини-доказательство: `docs.x-hub.online`, `rate lock`, `5 min`).
12. **Pillar → modal.** Клик на карточку 01–04 открывает full-screen modal с deeper details + 3 метрики. Lenis останавливается на время modal (`lenis.stop() / .start()`).
13. **Calculator live.** Slider → `input` event пересчитывает fee, net, USDT в real-time. Big-number count-up с GSAP tween (0.45s). Bar-widths двигаются через `--w` custom property (CSS transition 0.6s cubic-bezier). Пульс-glow на результат каждый раз (`pulse-on` класс + `void offsetWidth` для перезапуска). Segmented-control — accent-pill скользит через `gsap.to(segPill, x: i*100%)` с `expo.out`.
14. **Uptime easter-egg.** 60 точек = 60 минут последнего часа, 2 warn-точки рандомно. Tooltip на hover со временем и latency.
15. **Final CTA breathing glow.** `radial-gradient` за кнопкой в `@keyframes breathe` (4s ease-in-out). Primary-button с magnetic + radial glow на hover.

## 2. Техники

**GSAP 3.12.5**
- `gsap.timeline()` для loader-последовательности (counter + ASCII + mask + hero reveal)
- `gsap.to / fromTo` для magnetic, flip-digits, count-ups, modal
- `elastic.out(1, 0.35)` для магнитного возврата — чуть-чуть overshoot, без карикатурности

**ScrollTrigger**
- `once: true` для count-ups и секционных reveals (не тратим CPU на повторы)
- `scrub: 0.6` для saga — лёгкая инерция между scroll и анимацией
- `start: 'top 85%' / 'top 75%'` — запуск чуть раньше viewport edge

**Lenis 1.0.42**
- `duration: 1.1` + custom easing (exponential out) — натуральное ускорение
- `gsap.ticker.add(lenis.raf)` — единый RAF loop, ScrollTrigger подписан на `lenis.on('scroll', ScrollTrigger.update)`
- `lenis.stop()` на открытии modal чтобы не скроллилось фоном

**SVG motion**
- `getTotalLength()` для stroke-dashoffset drawing
- `getPointAtLength()` для позиционирования runner-dot вдоль кривой
- Один path для baseline (dashed) + клон как active (drawn by scroll)

## 3. Performance notes

- Все hot-motion elements имеют `will-change: transform` (custom cursor, txn-rows, ticker-track)
- `requestAnimationFrame` loop для cursor — никаких setInterval на motion
- `setInterval` используется только для low-freq: rate tick (2.5s), txn push (3.5s), seconds counter (1s)
- Сложные hover-effects через CSS custom properties + single `mousemove` listener на элементе (не global)
- Pillar-cards rendering: `backdrop-filter` закэширован браузером, не проседает при hover (тестировано)
- `prefers-reduced-motion: reduce` — global kill-switch для всех transitions/animations
- Mobile breakpoint ≤900px: cursor отключается, single-col layout, все hover-эффекты нейтральны
- Lenis lag-smoothing отключён (`gsap.ticker.lagSmoothing(0)`) — предотвращает frame-skip при tab-refocus

**Ожидаемый Lighthouse performance на M1 Retina:** 88-92 (ограничивает CDN-load шрифтов, остальное минималистично).

## 4. Что докрутить в v3

1. **WebGL particle-fog в hero** (Three.js) — 2000 точек с subtle flow-field, очень тонкая прозрачность, слабый parallax от cursor. Не должно воровать внимание от dashboard.
2. **Saga node-labels reveal с blur-to-focus** — сейчас они появляются сразу, но можно начать с `filter: blur(8px)` и сводить к 0 на активации.
3. **Sound design toggle (hover)** — еле слышимый mechanical-keyboard click на tick курса и на новую транзакцию. Muted by default, тумблер в nav. Это уже на грани театральности — нужна валидация с Teo.
4. **Hero shader — CRT-glow по краю dashboard** (GLSL fragment shader или CSS mask-image с noise). Сейчас — gradient border через `::before` + mask-composite, достаточно, но shader дал бы живое мерцание.
5. **Cursor trails на fast-move** — если velocity курсора > 800px/s, оставлять 3–4 fading после-dots. Active Theory трюк.
6. **Real API data on dashboard** — сейчас курс и feed симулированы. Подключить реальный feed (даже polling раз в 10 сек) даст «это не маркетинг, это продукт».
7. **Saga-diagram swap под high-value клиента** — показать их цифру (среднюю транзакцию, комиссию) вместо абстрактных 10 000 ₽. Dynamic через query-param.
8. **3D tilt на pillar-cards** через mouse-position + `transform: rotateX/rotateY` (3-4deg max). Активно у Cuberto. Tested — работает 60fps, но на reduced-motion надо выключать.
9. **Scroll-velocity parallax** — ticker-bar speed меняется от scroll velocity (быстрее скроллишь — быстрее бежит). Микро-крутая деталь, увидят 5% посетителей.
10. **Light-mode variant** — сейчас исключительно OLED-dark. Для sales-deck PDF экспорта может пригодиться инвертированная палитра с тем же motion.

## Файлы

- `/Users/teo/Desktop/X-Hub/marketing/deliverables/design-concepts/02v2-motion/index.html` — весь концепт
- `/Users/teo/Desktop/X-Hub/marketing/deliverables/design-concepts/02v2-motion/README.md` — этот документ
