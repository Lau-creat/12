---
title: "Практическая работа №12: Управление ресурсами и ассетами в приложениях на Flutter"
discipline: "Разработка мобильных приложений"
tags:
  [
    flutter,
    assets,
    resources,
    images,
    svg,
    lottie,
    fonts,
    rootbundle,
    fluttergen,
    precache,
  ]
---

# Практическая работа: Ресурсы приложения во Flutter (Assets, Fonts, Media, Bundle)

> [!NOTE]
> **Цель работы:** Освоить подсистему работы со статическими ресурсами (AssetBundle) во Flutter. Научиться подключать и масштабировать растровую графику с учетом плотности экранов (`1.0x`, `2.0x`, `3.0x`), интегрировать векторные форматы (SVG) и анимации Lottie, настраивать кастомную типографику, считывать локальные конфигурационные файлы и бинарные данные через `rootBundle`, применять предзагрузку (`precacheImage`) и внедрять типобезопасную кодогенерацию ассетов (`FlutterGen`).

---

## 📋 Содержание

1. [Подсистема AssetBundle и механизм сборки ресурсов](#1-подсистема-assetbundle-и-механизм-сборки-ресурсов)
2. [Тема 1. Растровая графика и учет плотности экранов (Density-aware Assets)](#тема-1-растровая-графика-и-учет-плотности-экранов-density-aware-assets)
3. [Тема 2. Векторная графика (SVG) и микро-анимации Lottie](#тема-2-векторная-графика-svg-и-микро-анимации-lottie)
4. [Тема 3. Типографика: шрифты, начертания и кастомные иконки](#тема-3-типографика-шрифты-начертания-и-кастомные-иконки)
5. [Тема 4. Текстовые и бинарные ресурсы: rootBundle и чтение файлов](#тема-4-текстовые-и-бинарные-ресурсы-rootbundle-и-чтение-файлов)
6. [Тема 5. Типобезопасность ассетов (FlutterGen) и предзагрузка (Precaching)](#тема-5-типобезопасность-ассетов-fluttergen-и-предзагрузка-precaching)
7. [50 Смешанных заданий по работе с ресурсами (Asset Mastery)](#50-смешанных-заданий-по-работе-с-ресурсами)

---

## 1. Подсистема AssetBundle и механизм сборки ресурсов

Во Flutter статические ресурсы не зашиваются напрямую в бинарный исполняемый файл приложения, а упаковываются в специальный контейнер ресурсов — **AssetBundle**.

При сборке инструментарий Flutter формирует бинарный реестр `AssetManifest.bin` (или JSON в веб-сборках), где каждому строковому пути сопоставляются его физические копии разного разрешения.

```
                    ┌───────────────────────────────────┐
                    │      Файловая система assets/     │
                    └─────────────────┬─────────────────┘
                                      │ flutter build
                                      ▼
                    ┌───────────────────────────────────┐
                    │            AssetBundle            │
                    ├───────────────────────────────────┤
                    │ • AssetManifest.bin (Реестр путей)│
                    │ • FontManifest.json (Шрифты)      │
                    │ • Сжатые бинарные файлы ресурсов  │
                    └─────────────────┬─────────────────┘
                                      │
         ┌────────────────────────────┴────────────────────────────┐
         ▼                                                         ▼
┌──────────────────┐                                     ┌──────────────────┐
│ rootBundle       │                                     │ DefaultAssetBundle│
│ (Глобальный I/O) │                                     │ (Привязан к UI)  │
└──────────────────┘                                     └──────────────────┘
```

---

## Тема 1. Растровая графика и учет плотности экранов (Density-aware Assets)

Мобильные экраны имеют разную плотность пикселей на дюйм (DPI / Device Pixel Ratio). Если на экране с коэффициентом `3.0x` отобразить маленькую картинку `1.0x`, она станет размытой. Если везде использовать картинки `3.0x`, память старых бюджетных телефонов переполнится (Out Of Memory Crash).

### Структура подпапок плотности

Flutter автоматически выбирает оптимальный файл по правилу именования подпапок:

```
assets/
└── images/
    ├── banner.png          <-- Базовый размер 1.0x (например, 200x100 px)
    ├── 2.0x/
    │   └── banner.png      <-- Размер 2.0x (400x200 px)
    └── 3.0x/
        └── banner.png      <-- Размер 3.0x (600x300 px)
```

Регистрация в `pubspec.yaml`:
Достаточно зарегистрировать только базовую родительскую папку:

```yaml
flutter:
  assets:
    - assets/images/
```

### Пример использования и оптимизация памяти

```dart
import 'package:flutter/material.dart';

class ProductImageWidget extends StatelessWidget {
  const ProductImageWidget({super.key});

  @override
  Widget build(BuildContext context) {
    return Image.asset(
      'assets/images/banner.png',
      width: 200,
      height: 100,
      fit: BoxFit.cover,

      // КРИТИЧЕСКАЯ ОПТИМИЗАЦИЯ ПАМЯТИ:
      // Принудительное декодирование в меньший буфер GPU
      cacheWidth: 400, // Пиксели для отрисовки (с учетом 2x плотности)

      // Плейсхолдер при медленном чтении из хранилища
      frameBuilder: (context, child, frame, wasSynchronouslyLoaded) {
        if (wasSynchronouslyLoaded || frame != null) {
          return child;
        }
        return const Center(child: CircularProgressIndicator());
      },

      // Защита от отсутствующих ассетов
      errorBuilder: (context, error, stackTrace) {
        return const Icon(Icons.broken_image, size: 50, color: Colors.grey);
      },
    );
  }
}
```

### Задания для закрепления

1. **Создание иерархии плотностей:** Подготовьте тестовое изображение в трех разрешениях (100x100, 200x200, 300x300) и разместите их по папкам `1.0x`, `2.0x`, `3.0x`.

```yaml
flutter:
  assets:
    - assets/images/
    - assets/images/2.0x/
    - assets/images/3.0x/
```

```dart
import 'package:flutter/material.dart';

void main() => runApp(const MyApp());

class MyApp extends StatelessWidget {
  const MyApp({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      home: Scaffold(
        appBar: AppBar(title: const Text('Иерархия плотностей')),
        body: Center(
          child: Column(
            mainAxisAlignment: MainAxisAlignment.center,
            children: [
              const Text('Один и тот же asset на разных DPR:'),
              const SizedBox(height: 16),
              Image.asset(
                'assets/images/test_image.png',
                width: 100,
                height: 100,
              ),
              const SizedBox(height: 8),
              Builder(
                builder: (context) {
                  // Лог, чтобы видеть, какой файл реально грузится
                  final resolver = AssetImage(
                    'assets/images/test_image.png',
                  );
                  resolver.obtainKey(ImageConfiguration(
                    devicePixelRatio: MediaQuery.of(context).devicePixelRatio,
                  )).then((key) => debugPrint('Загружен вариант: $key'));
                  return Image.asset(
                    'assets/images/test_image.png',
                    width: 100,
                    height: 100,
                  );
                },
              ),
            ],
          ),
        ),
      ),
    );
  }
}
```
2. **Эксперимент с плотностью эмулятора:** Запустите приложение на эмуляторах с разным DPR (например, mdpi и xxhdpi) и проверьте через логи, какой конкретно файл загружается.

```dart
import 'package:flutter/material.dart';

class DensityCheckScreen extends StatelessWidget {
  const DensityCheckScreen({super.key});

  void _check(BuildContext context) {
    final dpr = MediaQuery.of(context).devicePixelRatio;
    debugPrint('Device Pixel Ratio: $dpr');

    // Какой вариант выберет фреймворк для этого DPR
    final asset = const AssetImage('assets/images/test_image.png');
    final key = asset.obtainKey(
      ImageConfiguration(devicePixelRatio: dpr),
    );
    key.then((k) => debugPrint('Выбранный asset: $k'));
  }

  @override
  Widget build(BuildContext context) {
    _check(context);
    return Scaffold(
      appBar: AppBar(title: const Text('DPR experiment')),
      body: Center(
        child: Image.asset('assets/images/test_image.png', width: 100),
      ),
    );
  }
}
```
3. **Оптимизация через cacheWidth:** Продемонстрируйте снижение потребления оперативной памяти при загрузке 4K-картинки в иконку размером 50x50 с помощью параметра `cacheWidth`.

```dart
import 'package:flutter/material.dart';

void main() => runApp(const OptimizedApp());

class OptimizedApp extends StatelessWidget {
  const OptimizedApp({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      home: Scaffold(
        appBar: AppBar(title: const Text('cacheWidth demo')),
        body: Center(
          child: Column(
            mainAxisAlignment: MainAxisAlignment.center,
            children: [
              const Text('Без cacheWidth — ~33 МБ в памяти:'),
              Image.asset('assets/images/photo_4k.jpg', width: 50, height: 50),
              const SizedBox(height: 24),
              const Text('С cacheWidth: 50 — декодируется только 50px:'),
              Image.asset(
                'assets/images/photo_4k.jpg',
                width: 50,
                height: 50,
                cacheWidth: 50, // ← ключевой параметр
                fit: BoxFit.cover,
              ),
            ],
          ),
        ),
      ),
    );
  }
}
```
4. **Овальный аватар из ассета:** Отобразите изображение внутри виджета `CircleAvatar` с использованием провайдера `AssetImage`.

```dart
import 'package:flutter/material.dart';

void main() => runApp(const MyApp());

class MyApp extends StatelessWidget {
  const MyApp({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      home: Scaffold(
        appBar: AppBar(title: const Text('Аватар')),
        body: const Center(
          child: Column(
            mainAxisAlignment: MainAxisAlignment.center,
            children: [
              CircleAvatar(
                radius: 40,
                backgroundImage: AssetImage('assets/images/avatar.png'),
                backgroundColor: Colors.grey.shade200,
              ),
              SizedBox(height: 12),
              Text('Пользователь'),
            ],
          ),
        ),
      ),
    );
  }
}
```
5. **Безопасная обработка сбоев:** Сделайте намеренную ошибку в пути файла и настройте показ красивого виджета-заглушки через `errorBuilder`.

```dart
import 'package:flutter/material.dart';

void main() => runApp(const MyApp());

class MyApp extends StatelessWidget {
  const MyApp({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      home: Scaffold(
        appBar: AppBar(title: const Text('errorBuilder demo')),
        body: Center(
          child: Image.asset(
            'assets/images/nesushchestvuyushchiy_fayl.png', // намеренная ошибка
            width: 200,
            height: 200,
            errorBuilder: (context, error, stackTrace) {
              debugPrint('Ошибка загрузки: $error');
              return Container(
                width: 200,
                height: 200,
                decoration: BoxDecoration(
                  color: Colors.blueGrey.shade50,
                  borderRadius: BorderRadius.circular(16),
                ),
                child: const Column(
                  mainAxisAlignment: MainAxisAlignment.center,
                  children: [
                    Icon(Icons.image_not_supported,
                        size: 48, color: Colors.blueGrey),
                    SizedBox(height: 8),
                    Text(
                      'Картинка не загрузилась',
                      textAlign: TextAlign.center,
                      style: TextStyle(color: Colors.blueGrey),
                    ),
                  ],
                ),
              );
            },
          ),
        ),
      ),
    );
  }
}
```
---

## Тема 2. Векторная графика (SVG) и микро-анимации Lottie

Графический движок Flutter (Impeller / Skia) из соображений производительности не имеет встроенного парсера XML-структуры SVG. Для векторных изображений и сложных векторных анимаций используются специализированные библиотеки.

### Пакет flutter_svg (Векторные иконки и иллюстрации)

Векторная графика идеальна для иконок и логотипов, так как сохраняет идеальную резкость на любых экранах и весит в десятки раз меньше PNG.

```yaml
dependencies:
  flutter_svg: ^2.0.10+1
```

```dart
import 'package:flutter/material.dart';
import 'package:flutter_svg/flutter_svg.dart';

Widget buildLogo() {
  return SvgPicture.asset(
    'assets/icons/app_logo.svg',
    width: 64,
    height: 64,
    // Динамическая перекраска векторных слоев под цвет темы
    colorFilter: const ColorFilter.mode(Colors.deepPurple, BlendMode.srcIn),
    semanticsLabel: 'Фирменный логотип сервиса',
  );
}
```

### Пакет lottie (Интерактивные векторные анимации After Effects)

Анимации Lottie передаются дизайнерами в компактном формате JSON, экспортированном из Adobe After Effects.

```yaml
dependencies:
  lottie: ^3.1.0
```

```dart
import 'package:flutter/material.dart';
import 'package:lottie/lottie.dart';

class SuccessAnimationView extends StatefulWidget {
  const SuccessAnimationView({super.key});

  @override
  State<SuccessAnimationView> createState() => _SuccessAnimationViewState();
}

class _SuccessAnimationViewState extends State<SuccessAnimationView>
    with SingleTickerProviderStateMixin {
  late final AnimationController _controller;

  @override
  void initState() {
    super.initState();
    _controller = AnimationController(vsync: this);
  }

  @override
  void dispose() {
    _controller.dispose();
    super.dispose();
  }

  @override
  Widget build(BuildContext context) {
    return Lottie.asset(
      'assets/animations/order_success.json',
      controller: _controller,
      onLoaded: (composition) {
        // Установка длительности из файла анимации и запуск
        _controller
          ..duration = composition.duration
          ..forward();
      },
    );
  }
}
```

### Задания для закрепления

1. **Подключение SVG-иконки:** Подключите библиотеку `flutter_svg`, добавьте SVG-файл в `pubspec.yaml` и выведите его на экран.

```yaml
dependencies:
  flutter:
    sdk: flutter
  flutter_svg: ^2.0.9

flutter:
  assets:
    - assets/icons/
```

```dart
import 'package:flutter/material.dart';
import 'package:flutter_svg/flutter_svg.dart';

void main() => runApp(const MyApp());

class MyApp extends StatelessWidget {
  const MyApp({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      home: Scaffold(
        appBar: AppBar(title: const Text('SVG-иконка')),
        body: const Center(
          child: SvgPicture.asset(
            'assets/icons/star.svg',
            width: 100,
            height: 100,
          ),
        ),
      ),
    );
  }
}
```
2. **Адаптивная перекраска SVG:** Реализуйте переключение цвета SVG-иконки (белый в темной теме, черный в светлой) через `ColorFilter.mode`.

```dart
import 'package:flutter/material.dart';
import 'package:flutter_svg/flutter_svg.dart';

void main() => runApp(const MyApp());

class MyApp extends StatelessWidget {
  const MyApp({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      home: const SvgColorScreen(),
      theme: ThemeData.light(),
      darkTheme: ThemeData.dark(),
      themeMode: ThemeMode.system,
    );
  }
}

class SvgColorScreen extends StatelessWidget {
  const SvgColorScreen({super.key});

  @override
  Widget build(BuildContext context) {
    // Текущая яркость темы: тёмная или светлая
    final bool isDark = MediaQuery.platformBrightnessOf(context) == Brightness.dark;
    final Color iconColor = isDark ? Colors.white : Colors.black;

    return Scaffold(
      appBar: AppBar(title: const Text('Адаптивный SVG')),
      body: Center(
        child: Column(
          mainAxisAlignment: MainAxisAlignment.center,
          children: [
            Text('Тема: ${isDark ? "тёмная" : "светлая"}'),
            const SizedBox(height: 20),
            SvgPicture.asset(
              'assets/icons/star.svg',
              width: 100,
              height: 100,
              colorFilter: ColorFilter.mode(iconColor, BlendMode.srcIn),
            ),
          ],
        ),
      ),
    );
  }
}
```
3. **Зацикленная анимация загрузки:** Скачайте бесплатную Lottie-анимацию спиннера и настройте её бесконечное воспроизведение (`repeat: true`).

```yaml
dependencies:
  lottie: ^3.1.0

flutter:
  assets:
    - assets/animations/
```

```dart
import 'package:flutter/material.dart';
import 'package:lottie/lottie.dart';

void main() => runApp(const MyApp());

class MyApp extends StatelessWidget {
  const MyApp({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      home: Scaffold(
        appBar: AppBar(title: const Text('Lottie спиннер')),
        body: const Center(
          child: Lottie.asset(
            'assets/animations/spinner.json',
            width: 120,
            height: 120,
            repeat: true, // бесконечное воспроизведение
          ),
        ),
      ),
    );
  }
}
```
4. **Управление анимацией по кнопке:** Настройте запуск Lottie-анимации «Лайк» только при нажатии пользователем на карточку.

```dart
import 'package:flutter/material.dart';
import 'package:lottie/lottie.dart';

void main() => runApp(const MyApp());

class MyApp extends StatelessWidget {
  const MyApp({super.key});

  @override
  Widget build(BuildContext context) {
    return const MaterialApp(home: LikeCardScreen());
  }
}

class LikeCardScreen extends StatefulWidget {
  const LikeCardScreen({super.key});

  @override
  State<LikeCardScreen> createState() => _LikeCardScreenState();
}

class _LikeCardScreenState extends State<LikeCardScreen>
    with SingleTickerProviderStateMixin {
  late final AnimationController _controller;

  @override
  void initState() {
    super.initState();
    _controller = AnimationController(vsync: this);
  }

  @override
  void dispose() {
    _controller.dispose();
    super.dispose();
  }

  void _playLike() {
    // Сбрасываем и запускаем с начала
    _controller
      ..reset()
      ..forward();
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('Лайк по тапу')),
      body: Center(
        child: GestureDetector(
          onTap: _playLike,
          child: Card(
            margin: const EdgeInsets.all(24),
            child: Padding(
              padding: const EdgeInsets.all(16),
              child: Column(
                mainAxisSize: MainAxisSize.min,
                children: [
                  // Анимация не проигрывается автоматически:
                  // repeat: false и управляем контроллером вручную
                  Lottie.asset(
                    'assets/animations/like.json',
                    width: 100,
                    height: 100,
                    controller: _controller,
                    repeat: false,
                  ),
                  const Text('Нажми на карточку, чтобы лайкнуть'),
                ],
              ),
            ),
          ),
        ),
      ),
    );
  }
}
```
5. **Индикатор прогресса по тапу:** Свяжите контроллер Lottie с ползунком `Slider`, управляя прогрессом анимации вручную через `_controller.value`.

```dart
import 'package:flutter/material.dart';
import 'package:lottie/lottie.dart';

void main() => runApp(const MyApp());

class MyApp extends StatelessWidget {
  const MyApp({super.key});

  @override
  Widget build(BuildContext context) {
    return const MaterialApp(home: SliderLottieScreen());
  }
}

class SliderLottieScreen extends StatefulWidget {
  const SliderLottieScreen({super.key});

  @override
  State<SliderLottieScreen> createState() => _SliderLottieScreenState();
}

class _SliderLottieScreenState extends State<SliderLottieScreen>
    with SingleTickerProviderStateMixin {
  late final AnimationController _controller;

  @override
  void initState() {
    super.initState();
    _controller = AnimationController(vsync: this)
      ..value = 0.0; // стартовое положение — начало анимации
  }

  @override
  void dispose() {
    _controller.dispose();
    super.dispose();
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('Lottie + Slider')),
      body: Center(
        child: Column(
          mainAxisAlignment: MainAxisAlignment.center,
          children: [
            Lottie.asset(
              'assets/animations/progress.json',
              width: 150,
              height: 150,
              controller: _controller,
              repeat: false,
            ),
            // Ползунок двигает анимацию: контроллер слушает Slider
            Slider(
              value: _controller.value,
              onChanged: (double value) {
                setState(() {
                  _controller.value = value; // ручное управление прогрессом
                });
              },
            ),
            Text('Прогресс: ${(_controller.value * 100).round()}%'),
          ],
        ),
      ),
    );
  }
}
```
---

## Тема 3. Типографика: шрифты, начертания и кастомные иконки

Шрифты придают мобильному приложению индивидуальность и формируют визуальную иерархию бренда.

### Декларация шрифтов в pubspec.yaml

```yaml
flutter:
  fonts:
    - family: InterBrand
      fonts:
        - asset: assets/fonts/Inter-Regular.ttf
          weight: 400
        - asset: assets/fonts/Inter-SemiBold.ttf
          weight: 600
        - asset: assets/fonts/Inter-Bold.ttf
          weight: 700
        - asset: assets/fonts/Inter-Italic.ttf
          style: italic
```

### Применение шрифта в кодовой базе

```dart
// Способ 1: Локально в конкретном текстовом блоке
const textStyle = TextStyle(
  fontFamily: 'InterBrand',
  fontWeight: FontWeight.w600,
  fontSize: 18,
);

// Способ 2: Глобально для всего приложения через тему (Рекомендуется)
ThemeData buildAppTheme() {
  return ThemeData(
    useMaterial3: true,
    fontFamily: 'InterBrand', // Применяется ко всем Text() автоматически
    textTheme: const TextTheme(
      headlineLarge: TextStyle(fontWeight: FontWeight.w700, fontSize: 32),
      bodyMedium: TextStyle(fontWeight: FontWeight.w400, fontSize: 16),
    ),
  );
}
```

> [!WARNING]
> Использование пакета `google_fonts` без предварительной локальной упаковки шрифтов в продакшене приводит к риску: при запуске приложения без доступа в интернет шрифты не смогут скачаться, и система откатится к стандартному системному шрифту (шрифтовой скачок / FOIT).

### Задания для закрепления

1. **Подключение семейства шрифтов:** Зарегистрируйте в проекте локальный шрифт с тремя начертаниями (Light, Regular, Bold).

```yaml
flutter:
  fonts:
    - family: MyFont
      fonts:
        - asset: assets/fonts/MyFont-Light.ttf
          weight: 300
        - asset: assets/fonts/MyFont-Regular.ttf
          weight: 400
        - asset: assets/fonts/MyFont-Bold.ttf
          weight: 700
```

```dart
import 'package:flutter/material.dart';

void main() => runApp(const MyApp());

class MyApp extends StatelessWidget {
  const MyApp({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      home: Scaffold(
        appBar: AppBar(title: const Text('Начертания шрифта')),
        body: const Center(
          child: Column(
            mainAxisAlignment: MainAxisAlignment.center,
            children: [
              Text(
                'Light — вес 300',
                style: TextStyle(
                  fontFamily: 'MyFont',
                  fontSize: 24,
                  fontWeight: FontWeight.w300,
                ),
              ),
              Text(
                'Regular — вес 400',
                style: TextStyle(
                  fontFamily: 'MyFont',
                  fontSize: 24,
                  fontWeight: FontWeight.w400,
                ),
              ),
              Text(
                'Bold — вес 700',
                style: TextStyle(
                  fontFamily: 'MyFont',
                  fontSize: 24,
                  fontWeight: FontWeight.w700,
                ),
              ),
            ],
          ),
        ),
      ),
    );
  }
}
```
2. **Создание кастомного шрифта иконок (IconFont):** Сгенерируйте с помощью сервиса FlutterIcon шрифт из 5 своих SVG и выведите иконку через класс `Icon(IconData(0xe800, fontFamily: 'MyIcons'))`.

```yaml
flutter:
  fonts:
    - family: MyIcons
      fonts:
        - asset: assets/fonts/MyIcons.ttf
```

```dart
import 'package:flutter/material.dart';

void main() => runApp(const MyApp());

class MyApp extends StatelessWidget {
  const MyApp({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      home: Scaffold(
        appBar: AppBar(title: const Text('Кастомный IconFont')),
        body: Center(
          child: Row(
            mainAxisAlignment: MainAxisAlignment.center,
            children: const [
              // Коды 0xe800, 0xe801... берутся из скачанного my_icons.dart
              Icon(IconData(0xe800, fontFamily: 'MyIcons'), size: 48),
              SizedBox(width: 16),
              Icon(IconData(0xe801, fontFamily: 'MyIcons'), size: 48),
              SizedBox(width: 16),
              Icon(IconData(0xe802, fontFamily: 'MyIcons'), size: 48),
              SizedBox(width: 16),
              Icon(IconData(0xe803, fontFamily: 'MyIcons'), size: 48),
              SizedBox(width: 16),
              Icon(IconData(0xe804, fontFamily: 'MyIcons'), size: 48),
            ],
          ),
        ),
      ),
    );
  }
}
```
3. **Настройка резервного шрифта (Font Fallback):** Настройте в `TextStyle` параметр `fontFamilyFallback: ['Roboto', 'Arial']` на случай отсутствия редких символов.

```dart
import 'package:flutter/material.dart';

void main() => runApp(const MyApp());

class MyApp extends StatelessWidget {
  const MyApp({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      home: Scaffold(
        appBar: AppBar(title: const Text('Font Fallback')),
        body: const Center(
          child: Text(
            'Обычный текст 123 — редкие символы: ⚡ ☂ ♞ あ',
            style: TextStyle(
              fontFamily: 'MyFont',          // основной шрифт
              fontFamilyFallback: [          // резервные шрифты
                'Roboto',
                'Arial',
              ],
              fontSize: 20,
            ),
          ),
        ),
      ),
    );
  }
}
```
4. **Глобальная смена шрифта приложения:** Настройте переключение шрифта интерфейса во время работы приложения через провайдер состояния.

```yaml
dependencies:
  provider: ^6.1.2
```

```dart
import 'package:flutter/material.dart';
import 'package:provider/provider.dart';

// Состояние: какой шрифт сейчас выбран
class FontController extends ChangeNotifier {
  String _fontFamily = 'Roboto';
  String get fontFamily => _fontFamily;

  final List<String> availableFonts = ['Roboto', 'MyFont', 'Courier New'];

  void setFont(String family) {
    _fontFamily = family;
    notifyListeners(); // уведомляем всех слушателей
  }
}

void main() {
  runApp(
    ChangeNotifierProvider(
      create: (_) => FontController(),
      child: const MyApp(),
    ),
  );
}

class MyApp extends StatelessWidget {
  const MyApp({super.key});

  @override
  Widget build(BuildContext context) {
    // Читаем текущий шрифт из провайдера
    final font = context.watch<FontController>();

    return MaterialApp(
      // Тема пересобирается при каждом notifyListeners()
      theme: ThemeData(fontFamily: font.fontFamily),
      home: const FontSwitcherScreen(),
    );
  }
}

class FontSwitcherScreen extends StatelessWidget {
  const FontSwitcherScreen({super.key});

  @override
  Widget build(BuildContext context) {
    final controller = context.read<FontController>();

    return Scaffold(
      appBar: AppBar(title: const Text('Смена шрифта на лету')),
      body: Center(
        child: Column(
          mainAxisAlignment: MainAxisAlignment.center,
          children: [
            const Text('Весь текст приложения использует текущий шрифт'),
            const SizedBox(height: 24),
            ...controller.availableFonts.map(
              (f) => Padding(
                padding: const EdgeInsets.symmetric(vertical: 4),
                child: ElevatedButton(
                  onPressed: () => controller.setFont(f),
                  child: Text('Шрифт: $f'),
                ),
              ),
            ),
          ],
        ),
      ),
    );
  }
}
```
5. **Форматирование цифр фиксированной ширины:** Включите табличные цифры моноширинного отображения с помощью `fontFeatures: [FontFeature.tabularFigures()]` для экрана таймера.

```dart
import 'dart:async';
import 'package:flutter/material.dart';

void main() => runApp(const TimerApp());

class TimerApp extends StatelessWidget {
  const TimerApp({super.key});

  @override
  Widget build(BuildContext context) {
    return const MaterialApp(home: TimerScreen());
  }
}

class TimerScreen extends StatefulWidget {
  const TimerScreen({super.key});

  @override
  State<TimerScreen> createState() => _TimerScreenState();
}

class _TimerScreenState extends State<TimerScreen> {
  Timer? _timer;
  int _seconds = 0;

  void _toggle() {
    if (_timer == null) {
      _timer = Timer.periodic(const Duration(seconds: 1), (_) {
        setState(() => _seconds++);
      });
    } else {
      _timer?.cancel();
      _timer = null;
      setState(() {});
    }
  }

  String _format(int total) {
    final m = (total ~/ 60).toString().padLeft(2, '0');
    final s = (total % 60).toString().padLeft(2, '0');
    return '$m:$s';
  }

  @override
  void dispose() {
    _timer?.cancel();
    super.dispose();
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('Таймер с табличными цифрами')),
      body: Center(
        child: Column(
          mainAxisAlignment: MainAxisAlignment.center,
          children: [
            Text(
              _format(_seconds),
              style: const TextStyle(
                fontSize: 64,
                fontWeight: FontWeight.bold,
                fontFeatures: [
                  FontFeature.tabularFigures(), // моноширинные цифры
                ],
              ),
            ),
            const SizedBox(height: 24),
            FilledButton(
              onPressed: _toggle,
              child: Text(_timer == null ? 'Старт' : 'Пауза'),
            ),
          ],
        ),
      ),
    );
  }
}
```
---

## Тема 4. Текстовые и бинарные ресурсы: rootBundle и чтение файлов

Кроме визуальных ассетов, приложению требуются конфигурационные файлы, локальные географические справочники, списки городов и предобученные ML-модели.

### Способы чтения ассетов

| Метод чтения                     | Возвращаемый тип   | Назначение                                                            |
| :------------------------------- | :----------------- | :-------------------------------------------------------------------- |
| `rootBundle.loadString(path)`    | `Future<String>`   | Текстовые файлы: JSON, XML, CSV, TXT, конфиги                         |
| `rootBundle.load(path)`          | `Future<ByteData>` | Бинарные файлы: базы данных `.sqlite`, аудио `.mp3`, модели `.tflite` |
| `DefaultAssetBundle.of(context)` | `AssetBundle`      | Контекстно-зависимый бандл (позволяет подменять данные в Unit-тестах) |

### Пример кода (Чтение локального JSON и бинарной базы данных)

```dart
import 'dart:convert';
import 'package:flutter/services.dart';

class LocalAssetRepository {
  // 1. Чтение текстового JSON-файла
  Future<List<String>> loadCitiesList() async {
    try {
      final String jsonString = await rootBundle.loadString('assets/data/cities.json');
      final List<dynamic> decoded = jsonDecode(jsonString);
      return decoded.map((item) => item['name'] as String).toList();
    } catch (e) {
      print("Ошибка чтения файла ассетов: $e");
      return [];
    }
  }

  // 2. Чтение бинарного файла для копирования во внутреннюю память
  Future<Uint8List> loadPrepopulatedDatabase() async {
    final ByteData byteData = await rootBundle.load('assets/db/prepopulated.db');
    // Преобразование байтов для последующей записи в каталог getApplicationDocumentsDirectory()
    return byteData.buffer.asUint8List();
  }
}
```

### Задания для закрепления

1. **Чтение файла политики конфиденциальности:** Разместите в `assets/docs/privacy.txt` большой текст договора и отобразите его в прокручиваемом виджете `SingleChildScrollView`.

```dart

```
2. **Парсер списка регионов:** Создайте JSON со списком областей и городов. Распарсите его в строго типизированные модели при старте экрана.

```dart

```
3. **Копирование базы данных из ассетов:** Напишите метод, проверяющий наличие локального файла SQLite в памяти устройства и копирующий его из ассетов при первом запуске.

```dart

```
4. **Контекстный DefaultAssetBundle:** Замените `rootBundle` на `DefaultAssetBundle.of(context)` и объясните, почему это повышает тестируемость кода.

```dart

```
5. **Чтение бинарного аудиофайла:** Загрузите байты звукового эффекта из папки `assets/audio/click.mp3` и выведите его размер в килобайтах.

```dart

```
---

## Тема 5. Типобезопасность ассетов (FlutterGen) и предзагрузка (Precaching)

### Проблема хардкода строковых путей

Написание путей вручную `'assets/images/home_baner.png'` чревато ошибками: опечатка в одной букве не будет обнаружена компилятором и приведет к крашу интерфейса у конечного пользователя.

### Решение: Пакет FlutterGen (Кодогенерация ассетов)

Пакет сканирует папку `assets/` и автоматически генерирует типизированный класс Dart.

```yaml
dev_dependencies:
  build_runner: ^2.4.8
  flutter_gen_runner: ^5.4.0
```

Генерация запускается командой: `dart run build_runner build`

Использование сгенерированного кода:

```dart
// Вместо небезопасной строки: Image.asset('assets/images/user_avatar.png')
// Используется строго типизированный доступ компилятора:
Widget avatar = Assets.images.userAvatar.image(width: 48, height: 48);
SvgPicture logo = Assets.icons.brandLogo.svg();
```

### Устранение белого мигания через precacheImage

Когда экран с тяжелой картинкой открывается впервые, движку требуется несколько кадров на чтение файла с диска и декодирование. В этот момент пользователь видит белую вспышку или серый фон.

```dart
class SplashScreen extends StatefulWidget {
  const SplashScreen({super.key});

  @override
  State<SplashScreen> createState() => _SplashScreenState();
}

class _SplashScreenState extends State<SplashScreen> {
  @override
  void didChangeDependencies() {
    super.didChangeDependencies();

    // Предварительный прогрев кэша изображений в оперативной памяти:
    precacheImage(const AssetImage('assets/images/heavy_background.jpg'), context);
  }

  @override
  Widget build(BuildContext context) {
    return const Scaffold(body: Center(child: Text("Загрузка ресурсов...")));
  }
}
```

### Задания для закрепления

1. **Настройка FlutterGen:** Подключите `flutter_gen_runner` и сгенерируйте класс `Assets` для своего набора картинок.

```dart

```
2. **Эксперимент с белым миганием:** Смоделируйте медленный переход на экран с тяжелой фотографией и устраните задержку отрисовки через `precacheImage`.

```dart

```
3. **Предзагрузка векторного SVG:** Используйте метод `precachePicture` из пакета `flutter_svg` для предварительного прогрева векторного логотипа.

```dart

```
4. **Конфигурация flutter_gen.yaml:** Настройте интеграцию генератора со стилем интеграции виджетов в корневом конфигураторе `build.yaml`.

```dart

```
5. **Проверка несуществующего пути:** Убедитесь, что при удалении картинки из папки генератор немедленно выдает ошибку компиляции в местах её старого использования.

```dart

```
---

## 50 Смешанных заданий по работе с ресурсами

Задания разделены по реальным направлениям коммерческой мобильной разработки (E-Commerce, FinTech, Media, Games, Onboarding).

### Блок 1: Растровая графика, экраны и адаптивность (1–10)

1. **Адаптивный баннер акции:** Сверстайте рекламный баннер, корректно отображающий графику на экранах от `1.0x` (старые телефоны) до `3.0x` (флагманы).

```dart

```
2. **Ограничение декодирования памяти:** Загрузите 10 тяжелых фотографий галереи в сетку `GridView`, жестко ограничив размер декодирования параметром `cacheHeight: 150`.

```dart

```
3. **Плейсхолдер с размытием (BlurHash):** Реализуйте показ компактного размытого плейсхолдера во время декодирования полноразмерного ассета.

```dart

```
4. **Круглый аватар с границей:** Оформите изображение пользователя внутри `Container` с рамкой цвета темы и скруглением `BoxShape.circle`.

```dart

```
5. **Фоновый паттерн с повторением (Repeat):** Настройте бесшовное замощение фона экрана миниатюрным ассетом с помощью `ImageRepeat.repeat`.

```dart

```
6. **Конвертация изображений в WebP:** Переведите 5 растровых PNG-файлов в формат WebP сжатия без потерь и сравните уменьшение размера APK-бандла.

```dart

```
7. **Инверсия цветов темной темы:** Реализуйте смену логотипа компании на контрастную версию при переключении `ThemeMode.dark`.

```dart

```
8. **Эффект параллакса на ассете:** Сделайте смещение фонового изображения при прокрутке экрана `CustomScrollView`.

```dart

```
9. **Виджет сравнения "До/После":** Сверстайте интерактивный ползунок, открывающий две наложенные картинки из ассетов.

```dart

```
10. **Кэш-менеджер для ассетов:** Разработайте синглтон-сервис, проводящий пакетный `precacheImage` для 10 ключевых экранов при запуске приложения.

```dart

```
### Блок 2: Векторная графика (SVG) и Lottie (11–20)

11. **Интерактивная карта торгового зала (SVG):** Выведите SVG-схему этажа магазина с возможностью клика по отдельным отделам.

```dart

```
12. **Анимированный статус доставки (Lottie):** Сделайте переключение Lottie-анимаций в зависимости от статуса заказа: «Готовится», «Курьер в пути», «Доставлен».

```dart

```
13. **Таббар с анимированными иконками:** Сверстайте нижнюю панель навигации `BottomNavigationBar`, где иконки проигрывают короткую векторную микро-анимацию при выборе.

```dart

```
14. **Эффект конфетти при победе:** Запустите полноэкранную Lottie-анимацию салюта поверх экрана поздравления пользователя.

```dart

```
15. **Динамическая замена цвета в Lottie:** Измените цвет шарфа персонажа в Lottie-анимации через класс `ValueDelegate`.

```dart

```
16. **SVG-график аналитики:** Отобразите векторную инфографику с динамической подстановкой акцентного цвета бренда.

```dart

```
17. **Анимация перелистывания страниц (Onboarding):** Привяжите анимацию Lottie к горизонтальному свайпу контроллера `PageView`.

```dart

```
18. **SVG-бейджи наград:** Сверстайте сетку из 6 бейджей достижений, заблокированные награды отображайте полупрозрачным монохромным фильтром.

```dart

```
19. **Кнопка с индикатором загрузки внутри:** Сделайте кнопку подтверждения, в которой текст при клике сменяется маленькой Lottie-анимацией спиннера.

```dart

```
20. **Аудит производительности SVG:** Протестируйте частоту кадров (FPS) при рендеринге 100 сложных SVG-иконок в длинном списке `ListView`.

```dart

```
### Блок 3: Шрифты, глифы и типографика (21–30)

21. **Динамический размер шрифта для слабовидящих:** Настройте текстовые стили так, чтобы они масштабировались системным коэффициентом `MediaQuery.textScalerOf(context)`.

```dart

```
22. **Моноширинный таймер обратного отсчета:** Выведите таймер «00:59:01» шрифтом с табличными цифрами, исключив горизонтальное дрожание текста при смене секунд.

```dart

```
23. **Стилизованная буквица (Drop Cap):** Оформите первую букву статьи гигантским акцентным шрифтом с обтеканием остальным текстом.

```dart

```
24. **Собственный пак иконок компании:** Упакуйте 10 корпоративных символов в файл шрифта `.ttf` и напишите статический класс иконок `AppIcons.wallet`.

```dart

```
25. **Двуязычный шрифтовой набор:** Настройте семейство шрифтов с автоматическим откатом (Fallback) на китайские и арабские иероглифы.

```dart

```
26. **Кастомный градиент на тексте:** Реализуйте градиентную заливку заголовка с использованием шейдера `ShaderMask` поверх кастомного шрифта.

```dart

```
27. **Шрифтовой трекинг и кернинг:** Сверстайте заголовок премиум-карты с увеличенным межбуквенным интервалом `letterSpacing: 4.0`.

```dart

```
28. **Пакетное подключение локалей шрифтов:** Сконфигурируйте раздельные шрифты для русского (кириллица) и греческого алфавитов.

```dart

```
29. **Офлайн-упаковка Google Fonts:** Скачайте шрифт из репозитория Google и переведите его на локальное обслуживание без сетевых запросов.

```dart

```
30. **Интерактивный селектор шрифтов:** Сделайте экран настроек чтения в читалке книг с выбором из 4 предустановленных гарнитур (Serif, Sans, Mono, Rounded).

```dart

```
### Блок 4: Чтение JSON, файлов конфигурации и баз (31–40)

31. **Локальный каталог стран с телефонными кодами:** Загрузите JSON со 190 странами, флагами и кодами телефонов для экрана регистрации.

```dart

```
32. **Предзагруженная база городов России:** Распарсите локальный CSV-файл с 1100 городами и реализуйте быстрый поиск по первым буквам.

```dart

```
33. **Конфигурационный файл темы оформления:** Считайте палитру оформления интерфейса из внешнего файла `theme_config.json`.

```dart

```
34. **Экран "Часто задаваемые вопросы" (FAQ):** Сформируйте раскрывающийся список `ExpansionTile` на основе локального JSON-файла вопросов и ответов.

```dart

```
35. **Локальный справочник правил дорожного движения:** Реализуйте загрузку билетов ПДД с картинками и текстами вопросов из ассетов.

```dart

```
36. **Чтение файла Markdown:** Загрузите файл документации `changelog.md` из ассетов и отрендерите его через пакет `flutter_markdown`.

```dart

```
37. **Инициализация шифрованного хранилища дефолтными ключами:** Считайте сертификат открытого ключа из файла `assets/certs/public.pem`.

```dart

```
38. **Валидация целостности JSON при сборке:** Напишите Unit-тест, проверяющий корректность структуры и синтаксиса всех JSON-файлов в папке `assets/`.

```dart

```
39. **Эмулятор задержки локального API:** Создайте фейковый сервис, возвращающий данные из JSON-файлов с искусственной паузой `Future.delayed(500ms)`.

```dart

```
40. **Пакетная распаковка ZIP-архива ассетов:** Распакуйте архив со звуками птиц во внутреннее хранилище смартфона при первом запуске игры.

```dart

```
### Блок 5: Оптимизация памяти, предзагрузка и кодогенерация (41–50)

41. **Полная интеграция FlutterGen:** Переведите коммерческий проект со 100 строковыми путями на типобезопасные классы `Assets.images...`.

```dart

```
42. **Профилирование памяти утечек растра:** С помощью DevTools Memory профилировщика зафиксируйте объем, занимаемый декодированными изображениями.

```dart

```
43. **Очистка системного кэша картинок:** Реализуйте сброс кэша `imageCache.clear()` и `imageCache.clearLiveImages()` при нехватке памяти.

```dart

```
44. **Прогрессивный сплэш-скрин с предзагрузкой:** Запустите параллельный прогрев 15 ассетов во время показа стартового сплэш-экрана.

```dart

```
45. **Изоляция ассетов в модуле UI Kit:** Создайте независимый пакет `shared_ui`, упакуйте туда все шрифты и логотипы, и подключите его в основное приложение через параметр `package`.

```dart

```
46. **Контроль размера ассетов в CI:** Напишите скрипт проверки, блокирующий коммит картинок весом более 500 КБ без предварительной оптимизации.

```dart

```
47. **Адаптивный ресайз картинок под экран:** Настройте параметры `cacheWidth` пропорционально ширине экрана устройства через `MediaQuery.sizeOf(context)`.

```dart

```
48. **Политика кэширования для слабых устройств:** Проверяйте объем RAM смартфона и отключайте анимации Lottie на устройствах с памятью менее 3 ГБ.

```dart

```
49. **Пакетная конвертация векторных иконок в код:** Преобразуйте 20 SVG-иконок в чистые классы рисования через `CustomPainter` для мгновенного рендеринга.

```dart

```
50. **Итоговый аудит ресурсного контура приложения (Production Audit):**
    - Проверьте отсутствие дублирующихся файлов в папке `assets/`.
    - Подтвердите наличие разрешений `1.0x`, `2.0x`, `3.0x` для всей ключевой растровой графики.
    - Убедитесь в отсутствии белых миганий при переходах между первыми тремя экранами.
    - Проверьте полную работоспособность приложения в режиме «В самолете» (Airplane Mode).

```dart

```
---
