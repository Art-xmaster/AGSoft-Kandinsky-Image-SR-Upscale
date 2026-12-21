# ✨ AGSoft Kandinsky Image SR Upscale

[English](README.md) | **Русский**

[![Release](https://img.shields.io/github/v/release/Art-xmaster/AGSoft-Kandinsky-Image-SR-Upscale?label=release)](https://github.com/Art-xmaster/AGSoft-Kandinsky-Image-SR-Upscale/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/Art-xmaster/AGSoft-Kandinsky-Image-SR-Upscale/total)](https://github.com/Art-xmaster/AGSoft-Kandinsky-Image-SR-Upscale/releases)
![Platform](https://img.shields.io/badge/platform-Windows%2010%2F11%20x64-blue)
![GPU](https://img.shields.io/badge/GPU-NVIDIA%20CUDA-76B900)
![License](https://img.shields.io/badge/license-MIT-green)

**Нативное автономное приложение для Windows: AI-апскейл, восстановление и редактирование изображений
на нейросети [Kandinsky ImageSR 2.0](https://huggingface.co/kandinskylab/Kandinsky-ImageSR-2.0)
(одношаговая диффузионная супер-резолюция) и 16-канальном Flux VAE. Без Python, PyTorch, ComfyUI и
CUDA Toolkit — скачал, распаковал, запустил. Работает на видеокартах с 8 ГБ.**

![Главное окно](docs/main_window_ru.png?v=120)

## Что это и зачем

AGSoft Kandinsky Image SR Upscale оборачивает Kandinsky ImageSR 2.0 в быстрый нативный движок C++17
(DirectX 11 + Dear ImGui + GGML CUDA), добавляя полноценную CPU-панель редактирования и очередь
пакетной обработки. Инференс идёт на GPU (FlashAttention, FP16 Tensor Cores), правка — мгновенно на
CPU. Программа автономна: все DLL в архиве, нужен только свежий драйвер NVIDIA.

Подходит для:
- увеличения и восстановления старых, маленьких и пережатых фото;
- апскейла изображений из Stable Diffusion, Flux, Kandinsky;
- цветокоррекции и доводки результата как в фоторедакторе (кривые, OkLab, LUT, Lift/Gamma/Gain);
- пакетной обработки папок с живой очередью;
- полной повторяемости: каждый PNG хранит точные настройки.

## Возможности

**Движок**
- C++17 + GGML CUDA: FlashAttention, FP16 Tensor Cores, одношаговая диффузия.
- INT8-веса как **Q8_0 в VRAM** (~вдвое меньше F16). Автовключение для `int8_convrot`, работает и с
  BF16. **Кэш Q8 на диске**: квантование один раз, дальше загрузка ~1 с вместо 12–16 с.
- Оба формата: `bf16` (9.06 ГБ) и `int8_convrot` (5.14 ГБ).
- Flux VAE с тайловыми Encode/Decode и чанковым attention. **Тайл VAE**: Auto / 1024 / 768 / 512 / 256.
- Проверка содержимого модели; чужой файл отклоняется.

**Увеличение**
- Режимы: `2x`, `4x`, `2x+2x` (два прохода, итог 4x), `4x->2x` (проход 4x с уменьшением до чистого 2x).
  Бесшовный тайлинг окном Ханна, настройка перекрытия; результат кратен 16.
- **STOP / continue**: отмена на границе тайла, готовые тайлы в RAM, продолжение с места остановки.
- Оценка до запуска: `N тайлов · ~X с · ~Y ГБ`. Прогресс в таскбаре; ПК не засыпает во время прогона.

**Панель редактирования (Ctrl+E, только результат, мгновенно на CPU)**
- Тон: экспозиция EV, контраст, гамма.
- Кривые: RGB + R/G/B, до 8 точек, монотонный сплайн PCHIP (клик — добавить, тянуть — двигать, ПКМ — удалить).
- Цвет: температура, оттенок, насыщенность, vibrance.
- OkLab: светлота, контраст, chroma, сдвиг оттенка (без ухода оттенка при правке светлоты/контраста).
- Каналы: Lift / Gamma / Gain для Master + R/G/B (первичный корректор как в Resolve).
- Детали: clarity, дымка, резкость (Unsharp / Edge-aware).
- Подгонка к исходнику: цветокорр. (none / wavelet / adain), схожесть.
- LUT: любые 3D `.cube` (2–256) с регулировкой силы.
- Геометрия: поворот 0/90/180/270, отражения — без потерь.
- Пресеты: Neutral, Warm photo, Cool, Punch, Soft, Dehaze + 3 своих слота. Гистограмма + % среза.
- «Применять к пакету». «Сбросить всё» сбрасывает и резкость / схожесть / цветокор / кривые.

**Очередь и повторяемость**
- Очередь (Ctrl+Q): статус каждого файла (ожидает / считается / готово / ошибка / пропущен), размер и
  время; докидывание файлов/папок во время работы; убрать выбранный / очистить готовые / очистить всё.
- **Параметры внутри PNG**: tEXt-запись хранит все настройки (включая кривые), имена моделей и
  отпечаток исходника. Открытие такого PNG восстанавливает настройки; очередь пропускает готовые.
- **EXIF / XMP** переносятся из исходника в PNG / JPEG.
- Пакет: снимок настроек на файл и своя папка вывода (результаты не смешиваются); seed +1 на файл.

**Рабочий процесс**
- Сравнение До/После: разделитель, клик — Fit/100%, колесо — зум (0.1–16×), ПКМ/СКМ — сдвиг,
  **B** (удерж.) — «до». Drag & Drop: файл — загрузка, несколько файлов / папка — очередь.
- **Сохранить** перезаписывает файл последнего прогона; **Сохранить как** (Ctrl+Shift+S) спрашивает;
  `*` = несохранённые правки.
- Настройки сохранения: output/ программы, рядом с оригиналом или своя папка; PNG / JPEG / WebP;
  качество 1–100; сжатие PNG 0–9; суффикс; защита от перезаписи (`_2, _3…`). PNG/WebP хранят прозрачность.
- Буфер обмена: Ctrl+C копирует результат, Ctrl+V вставляет картинку.
- **Скачать модели** (Hugging Face → `models/`, докачка `.part`, автовыбор); **Освоб. VRAM**;
  **Открыть лог**. Если папка программы без права записи — данные в `%APPDATA%\AGSoftUpscaler`.
- INFO в подвале: размеры, режим, `t`, тайлы, время, пик VRAM, режим весов, тайл VAE.
- Настройки в `agsoft_upscaler.ini`; языки EN / RU / 中文 + свои через `languages.ini`.

## Горячие клавиши
Ctrl+O открыть · Ctrl+Shift+O папка · Ctrl+S сохранить · Ctrl+Shift+S сохранить как · Ctrl+Enter запуск ·
Esc стоп · Ctrl+C копировать · Ctrl+V вставить · Ctrl+E панель правки · Ctrl+Q очередь · B (удерж.) «до».

## Установка

### 1. Программа
Скачайте `AGSoftUpscaler_v1.2.0_win64.zip` со
[страницы Releases](https://github.com/Art-xmaster/AGSoft-Kandinsky-Image-SR-Upscale/releases/latest)
и распакуйте в любую папку. Без установщика, CUDA Toolkit и VC++ Redistributable.

### 2. Модели
| Файл | Размер | Назначение |
|---|---|---|
| [kandinsky_image_sr_2.0_int8_convrot.safetensors](https://huggingface.co/art0123/Kandinsky-SR/tree/main/Kandinsky-SR/diffusion_models) | 5.14 ГБ | SR-модель, INT8 — рекомендуется |
| [kandinsky_image_sr_2.0_bf16.safetensors](https://huggingface.co/art0123/Kandinsky-SR/tree/main/Kandinsky-SR/diffusion_models) | 9.06 ГБ | SR-модель, BF16 — макс. качество |
| [ae.sft](https://huggingface.co/art0123/Kandinsky-SR/tree/main/Kandinsky-SR/vae) | 335 МБ | 16-канальный Flux VAE — обязателен |

Нужна **одна** SR-модель **плюс** VAE.

### 3. Куда положить модели
- **Кнопка «Скачать модели...»** (проще всего): выберите INT8 или BF16 + VAE; файлы качаются в
  `models\diffusion_models\` и `models\vae\` рядом с exe и выбираются автоматически.
- **Вручную**: положите файлы в эти папки — найдутся при запуске.
- **ComfyUI**: выберите свои существующие модели ComfyUI — пути запомнятся.

### 4. Первый запуск
Запустите `AGSoftUpscaler.exe`, выберите обе модели. Зелёный статус подтверждает загрузку
(`OK: Kandinsky SR [INT8_CONVROT, 1357 tensors]`, `OK: FLUX/SD VAE [FP32, 244 tensors]`) и строка
`Weights in VRAM: Q8_0 / INT8 (~5 GB)`.

## Как пользоваться
1. Перетащите фото (или Ctrl+O). При необходимости настройте пре-ресайз.
2. Выберите масштаб / параметры или оставьте дефолты. Нажмите **ЗАПУСТИТЬ АПСКЕЙЛ** (Ctrl+Enter).
3. Сравните (разделитель / клик / B). Доведите результат в панели правки (Ctrl+E) — мгновенно, без повторного прогона.
4. **Сохранить** (Ctrl+S) или доверьтесь автосохранению. Для папок — очередь (Ctrl+Q).
5. Откройте сохранённый PNG, чтобы восстановить его настройки; очередь пропускает уже готовые файлы.

## Примеры До / После

Примеры: [PedroMarinhoDev/Kandinsky-SR-ComfyUI](https://huggingface.co/PedroMarinhoDev/Kandinsky-SR-ComfyUI) (MIT),
та же модель, bf16, креативность 4; исходник увеличен бикубиком.

![x4 лицо](https://huggingface.co/PedroMarinhoDev/Kandinsky-SR-ComfyUI/resolve/main/assets/cards/freckles.webp)
![x4 текст этикетки](https://huggingface.co/PedroMarinhoDev/Kandinsky-SR-ComfyUI/resolve/main/assets/cards/perfume.webp)

**Производительность** (RTX 5080 16 ГБ, 4x, INT8, креативность 4, перекрытие 0.25):

| Вход → Выход | Тайлы | Время | Пик VRAM |
|---|---|---|---|
| 280×432 → 1120×1728 (VAE 256) | 4 | 5.7 с | 6.8 ГБ |
| 512×512 → 2048×2048 (VAE 256) | 9 | 12.3 с | 6.8 ГБ |
| 752×752 → 3008×3008 (VAE 256) | 16 | 22.5 с | 6.9 ГБ |
| 752×752 → 3008×3008 (VAE 1024) | 16 | 22.0 с | 14.7 ГБ |

Загрузка модели из кэша Q8 ≈ 1 с. Тайл VAE 1024 — лучшие мелкие детали; 256 — почти та же скорость при
вдвое меньшей памяти (для 8 ГБ карт); 512/768 медленнее из-за перекрытий.

## Системные требования
- **ОС:** Windows 10 / 11 (x64)
- **Видеокарта:** NVIDIA RTX 20 / 30 / 40 / 50 или GTX 16xx (CUDA sm_75/86/89/120). **GTX 10xx и старше не поддерживаются.** AMD/Intel не поддерживаются.
- **VRAM:** от 8 ГБ (INT8 + VAE 256, пик ~6.8 ГБ); 16 ГБ для BF16 или VAE 1024.
- **CPU:** AVX2 (Intel Haswell 2013+ / AMD Excavator+). AVX-512 не требуется.
- **ОЗУ:** от 16 ГБ. **Драйверы:** актуальный NVIDIA.
- Протестировано на **RTX 5080 16 ГБ + Ryzen 9 9900X3D + 64 ГБ DDR5**.

## Решение проблем
- **Мало VRAM:** программа предупреждает и продолжает (драйвер может выгрузить часть в ОЗУ — медленнее).
  Используйте INT8 + VAE 256 или меньший пре-ресайз. Отказ только если сама CUDA не стартует.
- **Не тот файл:** `WARNING: Not a Kandinsky SR model / Not a valid VAE`.
- **Диагностика:** Открыть лог → пришлите `agsoft_log.txt` (прошлая сессия `agsoft_log_prev.txt`).
  Вылеты перехватываются с кодом, адресом, модулем и стеком.
- **Сброс:** удалите `agsoft_upscaler.ini`; удалите `languages.ini` для обновления строк интерфейса.
- **Очистить кэш Q8:** Настройки сохранения → Очистить кэш Q8.

## Обновление с v1.1.0
Настройки сохраняются. Удалите старый `languages.ini` один раз, чтобы подтянулись новые строки.
Новые секции `[Edit]` / `[EditSlot1–3]` и `png_level` создаются автоматически.

## Добавление своего языка
При первом запуске создаётся `languages.ini`. Скопируйте секцию `[en]`, переименуйте (например `[de]`),
укажите `_name=Deutsch`, переведите строки — язык появится в списке при следующем запуске.

## 💖 Поддержать проект

Программа **полностью бесплатна**. Если она сэкономила вам время или помогла в работе,
поддержать выход новых версий можно здесь:

- ☕ [Разовый донат (Карты РФ и мира)](https://app.lava.top/products/2efe8e50-986b-4e56-8cde-7cd244e12a5a/c66fa672-a206-433d-83b9-04632e91b699?currency=RUB)
- 💖 [Ежемесячная подписка (Lava.top)](https://app.lava.top/agsoft)
- ✈️ [Telegram-канал](https://t.me/prompt_by_art)

## Лицензия
Сборки и документация: **MIT** (см. `LICENSE`). Исходный код не публикуется. Веса скачиваются отдельно:
Kandinsky ImageSR 2.0 — MIT (© kandinskylab); Flux VAE (FLUX.1-schnell) — Apache-2.0 (© Black Forest
Labs); libwebp — BSD. Уведомления о сторонних компонентах — в `LICENSE`.

## Благодарности
[Kandinsky Lab](https://huggingface.co/kandinskylab) за модель
[Kandinsky ImageSR 2.0](https://github.com/kandinskylab/kandinsky-image-sr); авторам GGML,
stable-diffusion.cpp, Dear ImGui и libwebp;
[PedroMarinhoDev](https://huggingface.co/PedroMarinhoDev/Kandinsky-SR-ComfyUI) за примеры сравнения.

## Автор
**Art-xmaster** — [GitHub](https://github.com/Art-xmaster) ·
[comfyui-AGSoft](https://github.com/Art-xmaster/comfyui-AGSoft) ·
Telegram: [SD_Prompt_by_Art](https://t.me/prompt_by_art)