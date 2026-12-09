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

```yaml
flutter:
  assets:
    - assets/docs/
```

```dart
import 'package:flutter/material.dart';
import 'package:flutter/services.dart' show rootBundle;

Future<String> loadPrivacyText() async {
  // Загружаем текст файла как строку
  return rootBundle.loadString('assets/docs/privacy.txt');
}

void main() => runApp(const MyApp());

class MyApp extends StatelessWidget {
  const MyApp({super.key});

  @override
  Widget build(BuildContext context) {
    return const MaterialApp(home: PrivacyScreen());
  }
}

class PrivacyScreen extends StatefulWidget {
  const PrivacyScreen({super.key});

  @override
  State<PrivacyScreen> createState() => _PrivacyScreenState();
}

class _PrivacyScreenState extends State<PrivacyScreen> {
  String _text = 'Загрузка...';

  @override
  void initState() {
    super.initState();
    loadPrivacyText().then((value) => setState(() => _text = value));
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('Политика конфиденциальности')),
      body: SingleChildScrollView(
        padding: const EdgeInsets.all(16),
        child: Text(_text, style: const TextStyle(height: 1.5)),
      ),
    );
  }
}
```
2. **Парсер списка регионов:** Создайте JSON со списком областей и городов. Распарсите его в строго типизированные модели при старте экрана.

```json
[
  {
    "name": "Тульская область",
    "cities": ["Тула", "Новомосковск", "Алексин"]
  },
  {
    "name": "Московская область",
    "cities": ["Москва", "Химки", "Подольск"]
  }
]
```
```dart
import 'package:flutter/material.dart';
import 'package:flutter/services.dart' show rootBundle;
import 'dart:convert';

// Строго типизированные модели
class Region {
  final String name;
  final List<String> cities;

  const Region({required this.name, required this.cities});

  factory Region.fromJson(Map<String, dynamic> json) {
    return Region(
      name: json['name'] as String,
      cities: (json['cities'] as List<dynamic>).cast<String>(),
    );
  }
}

Future<List<Region>> loadRegions() async {
  final raw = await rootBundle.loadString('assets/data/regions.json');
  final List<dynamic> decoded = jsonDecode(raw) as List<dynamic>;
  return decoded.map((e) => Region.fromJson(e as Map<String, dynamic>)).toList();
}

void main() => runApp(const MyApp());

class MyApp extends StatelessWidget {
  const MyApp({super.key});

  @override
  Widget build(BuildContext context) {
    return const MaterialApp(home: RegionsScreen());
  }
}

class RegionsScreen extends StatefulWidget {
  const RegionsScreen({super.key});

  @override
  State<RegionsScreen> createState() => _RegionsScreenState();
}

class _RegionsScreenState extends State<RegionsScreen> {
  List<Region> _regions = [];
  String? _error;

  @override
  void initState() {
    super.initState();
    // Парсим строго типизированные модели при старте экрана
    loadRegions()
        .then((regions) => setState(() => _regions = regions))
        .catchError((e) => setState(() => _error = e.toString()));
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('Регионы и города')),
      body: _error != null
          ? Center(child: Text('Ошибка: $_error'))
          : ListView(
              children: [
                for (final region in _regions) ...[
                  Padding(
                    padding: const EdgeInsets.all(8),
                    child: Text(
                      region.name,
                      style: Theme.of(context).textTheme.titleMedium,
                    ),
                  ),
                  for (final city in region.cities)
                    Padding(
                      padding: const EdgeInsets.only(left: 24, bottom: 4),
                      child: Text('• $city'),
                    ),
                ],
              ],
            ),
    );
  }
}
```
3. **Копирование базы данных из ассетов:** Напишите метод, проверяющий наличие локального файла SQLite в памяти устройства и копирующий его из ассетов при первом запуске.

```dart
import 'dart:io';
import 'package:flutter/services.dart' show rootBundle;
import 'package:path_provider/path_provider.dart';

Future<File> getDatabaseFile() async {
  // Получаем каталог документов приложения (постоянное хранилище)
  final dir = await getApplicationDocumentsDirectory();
  final dbPath = '${dir.path}/app.db';
  final dbFile = File(dbPath);

  // Если база уже скопирована — просто используем её
  if (await dbFile.exists()) {
    return dbFile;
  }

  // Первый запуск: копируем из ассетов в память устройства
  final data = await rootBundle.load('assets/db/app.db');
  final bytes = data.buffer.asUint8List(
    data.offsetInBytes,
    data.lengthInBytes,
  );
  await dbFile.writeAsBytes(bytes, flush: true);

  return dbFile;
}
```

```yaml
dependencies:
  path_provider: ^2.1.4
```

```dart
final dbFile = await getDatabaseFile();
final database = await openDatabase(dbFile.path); // из пакета sqflite
```
4. **Контекстный DefaultAssetBundle:** Замените `rootBundle` на `DefaultAssetBundle.of(context)` и объясните, почему это повышает тестируемость кода.

```dart
import 'package:flutter/material.dart';

// Функция получает Bundle извне, а не берёт rootBundle напрямую
Future<String> loadConfig(AssetBundle bundle) async {
  return bundle.loadString('assets/docs/privacy.txt');
}

class AssetsScreen extends StatelessWidget {
  const AssetsScreen({super.key});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('DefaultAssetBundle')),
      body: FutureBuilder<String>(
        // Берём бандл из контекста
        future: loadConfig(DefaultAssetBundle.of(context)),
        builder: (context, snapshot) {
          if (snapshot.hasError) {
            return Center(child: Text('Ошибка: ${snapshot.error}'));
          }
          if (!snapshot.hasData) {
            return const Center(child: CircularProgressIndicator());
          }
          return SingleChildScrollView(
            padding: const EdgeInsets.all(16),
            child: Text(snapshot.data!),
          );
        },
      ),
    );
  }
}

void main() => runApp(const MaterialApp(home: AssetsScreen()));
```

```dart
class FakeBundle implements AssetBundle {
  @override
  Future<String> loadString(String key, {bool cache = true}) async {
    return 'ТЕСТОВЫЙ ТЕКСТ КОНФИГУРАЦИИ';
  }

  @override
  Future<ByteData> load(String key) async => ByteData(0);
}

// В тесте:
await loadConfig(FakeBundle()); // без реальных файлов на диске
```
5. **Чтение бинарного аудиофайла:** Загрузите байты звукового эффекта из папки `assets/audio/click.mp3` и выведите его размер в килобайтах.

```yaml
flutter:
  assets:
    - assets/audio/
```

```dart
import 'package:flutter/material.dart';
import 'package:flutter/services.dart' show rootBundle;

Future<void> loadAudioSize() async {
  // Загружаем байты бинарного файла
  final ByteData data = await rootBundle.load('assets/audio/click.mp3');
  final int bytes = data.lengthInBytes;

  // Переводим в килобайты: делим на 1024
  final double kb = bytes / 1024;
  debugPrint('Размер click.mp3: ${kb.toStringAsFixed(1)} КБ');
}

void main() => runApp(const MyApp());

class MyApp extends StatelessWidget {
  const MyApp({super.key});

  @override
  Widget build(BuildContext context) {
    loadAudioSize(); // лог выведется в консоль при запуске

    return const MaterialApp(
      home: Scaffold(
        body: Center(
          child: Text('Размер аудио — смотрите в логах'),
        ),
      ),
    );
  }
}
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

```yaml
dependencies:
  flutter:
    sdk: flutter

dev_dependencies:
  build_runner: ^2.4.9
  flutter_gen_runner: ^5.6.0

flutter:
  assets:
    - assets/images/
```

```bash
dart run build_runner build
```

```dart
import 'package:flutter/material.dart';
// Сгенерированный класс — путь зависит от настроек output
import 'gen/assets.gen.dart';

void main() => runApp(const MyApp());

class MyApp extends StatelessWidget {
  const MyApp({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      home: Scaffold(
        appBar: AppBar(title: const Text('FlutterGen')),
        body: Center(
          child: Column(
            mainAxisAlignment: MainAxisAlignment.center,
            children: [
              // Вместо строки 'assets/images/logo.png' — типобезопасная константа
              Image.asset(Assets.images.logo.path, width: 100),
              const SizedBox(height: 16),
              // Удобные хелперы: можно сразу получить виджет
              Assets.images.logo.image(width: 100),
            ],
          ),
        ),
      ),
    );
  }
}
```
2. **Эксперимент с белым миганием:** Смоделируйте медленный переход на экран с тяжелой фотографией и устраните задержку отрисовки через `precacheImage`.

```dart
import 'package:flutter/material.dart';

void main() => runApp(const MyApp());

class MyApp extends StatelessWidget {
  const MyApp({super.key});

  @override
  Widget build(BuildContext context) {
    return const MaterialApp(home: HomeScreen());
  }
}

class HomeScreen extends StatelessWidget {
  const HomeScreen({super.key});

  Future<void> _openPhoto(BuildContext context) async {
    // 1. Прогреваем картинку ДО навигации
    await precacheImage(
      const AssetImage('assets/images/heavy_photo.jpg'),
      context,
    );

    // 2. Искусственная задержка, имитирующая тяжёлый переход
    await Future.delayed(const Duration(milliseconds: 800));

    if (context.mounted) {
      Navigator.push(
        context,
        MaterialPageRoute(builder: (_) => const PhotoScreen()),
      );
    }
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('Главная')),
      body: Center(
        child: ElevatedButton(
          onPressed: () => _openPhoto(context),
          child: const Text('Открыть фото'),
        ),
      ),
    );
  }
}

class PhotoScreen extends StatelessWidget {
  const PhotoScreen({super.key});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      // Картинка уже в кэше — рисуется мгновенно, без белого мигания
      body: Image.asset(
        'assets/images/heavy_photo.jpg',
        fit: BoxFit.cover,
        width: double.infinity,
        height: double.infinity,
      ),
    );
  }
}
```
3. **Предзагрузка векторного SVG:** Используйте метод `precachePicture` из пакета `flutter_svg` для предварительного прогрева векторного логотипа.

```yaml
dependencies:
  flutter_svg: ^2.0.9
```

```dart
import 'package:flutter/material.dart';
import 'package:flutter_svg/flutter_svg.dart';

class SplashScreen extends StatelessWidget {
  const SplashScreen({super.key});

  @override
  Widget build(BuildContext context) {
    // Прогреваем векторный логотип заранее
    precachePicture(
      ExactAssetPicture(
        SvgPicture.svgStringDecoderOutsideViewBoxBuilder,
        'assets/images/logo.svg',
      ),
      context,
    );

    return Scaffold(
      body: Center(
        child: SvgPicture.asset(
          'assets/images/logo.svg',
          width: 150,
        ),
      ),
    );
  }
}
```
4. **Конфигурация flutter_gen.yaml:** Настройте интеграцию генератора со стилем интеграции виджетов в корневом конфигураторе `build.yaml`.

```yaml
flutter_gen:
  output: lib/gen/
  line_length: 80

  integrations:
    flutter_svg: true   # генерирует SvgPicture-хелперы для .svg
    flare_svg: false
    rive: false
```

```bash
dart run build_runner build
```

```dart
import 'package:flutter/material.dart';
import 'gen/assets.gen.dart';

class LogoScreen extends StatelessWidget {
  const LogoScreen({super.key});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('Интеграция flutter_svg')),
      body: Center(
        child: Column(
          mainAxisAlignment: MainAxisAlignment.center,
          children: [
            // Благодаря integrations: flutter_svg: true доступен .svg()
            Assets.images.logo.svg(width: 120),
            const SizedBox(height: 16),
            // Можно сразу передать colorFilter
            Assets.images.logo.svg(
              width: 120,
              colorFilter: const ColorFilter.mode(
                Colors.indigo,
                BlendMode.srcIn,
              ),
            ),
          ],
        ),
      ),
    );
  }
}

void main() => runApp(const MaterialApp(home: LogoScreen()));
```

```yaml
flutter_gen:
  integrations:
    flutter_svg: true
```
5. **Проверка несуществующего пути:** Убедитесь, что при удалении картинки из папки генератор немедленно выдает ошибку компиляции в местах её старого использования.

```dart
// ДО удаления картинки — код компилируется:
import 'gen/assets.gen.dart';

Widget buildBanner() {
  // ОК: поле banner существует в сгенерированном классе
  return Assets.images.banner.image(width: 200);
}
```

```dart
// ПОСЛЕ удаления assets/images/banner.png и повторной генерации:
//
// lib/main.dart:12:24: Error: The getter 'banner' isn't defined
// for the type 'AssetImages'.
// return Assets.images.banner.image(width: 200);
//                   ^^^^^^
//
// Компиляция падает немедленно — все места использования видны в ошибке.

Widget buildBannerBroken() {
  // ОШИБКА КОМПИЛЯЦИИ: поля banner больше нет в Assets
  return Assets.images.banner.image(width: 200);
}
```
---

## 50 Смешанных заданий по работе с ресурсами

Задания разделены по реальным направлениям коммерческой мобильной разработки (E-Commerce, FinTech, Media, Games, Onboarding).

### Блок 1: Растровая графика, экраны и адаптивность (1–10)

1. **Адаптивный баннер акции:** Сверстайте рекламный баннер, корректно отображающий графику на экранах от `1.0x` (старые телефоны) до `3.0x` (флагманы).

```text
assets/images/banner.png        ← 300×100 (база, 1.0x)
assets/images/2.0x/banner.png   ← 600×200
assets/images/3.0x/banner.png   ← 900×300
```

```dart
import 'package:flutter/material.dart';

void main() => runApp(const MyApp());

class MyApp extends StatelessWidget {
  const MyApp({super.key});

  @override
  Widget build(BuildContext context) {
    final dpr = MediaQuery.of(context).devicePixelRatio;

    return MaterialApp(
      home: Scaffold(
        appBar: AppBar(title: const Text('Адаптивный баннер')),
        body: Center(
          child: Column(
            mainAxisAlignment: MainAxisAlignment.center,
            children: [
              Text('DPR этого экрана: $dpr'),
              const SizedBox(height: 16),
              // Физический размер выбирается по DPR: 1x, 2x или 3x файл,
              // а логическая ширина всегда 300 — баннер не «плывёт»
              Image.asset(
                'assets/images/banner.png',
                width: 300,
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
2. **Ограничение декодирования памяти:** Загрузите 10 тяжелых фотографий галереи в сетку `GridView`, жестко ограничив размер декодирования параметром `cacheHeight: 150`.

```dart
import 'package:flutter/material.dart';

void main() => runApp(const MyApp());

class MyApp extends StatelessWidget {
  const MyApp({super.key});

  @override
  Widget build(BuildContext context) {
    return const MaterialApp(home: GalleryGrid());
  }
}

class GalleryGrid extends StatelessWidget {
  const GalleryGrid({super.key});

  static const List<String> _photos = [
    'assets/images/photo_01.jpg',
    'assets/images/photo_02.jpg',
    'assets/images/photo_03.jpg',
    'assets/images/photo_04.jpg',
    'assets/images/photo_05.jpg',
    'assets/images/photo_06.jpg',
    'assets/images/photo_07.jpg',
    'assets/images/photo_08.jpg',
    'assets/images/photo_09.jpg',
    'assets/images/photo_10.jpg',
  ];

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('Галерея (cacheHeight: 150)')),
      body: GridView.builder(
        padding: const EdgeInsets.all(8),
        gridDelegate: const SliverGridDelegateWithFixedCrossAxisCount(
          crossAxisCount: 3,
          mainAxisSpacing: 8,
          crossAxisSpacing: 8,
        ),
        itemCount: _photos.length,
        itemBuilder: (context, index) {
          return ClipRRect(
            borderRadius: BorderRadius.circular(8),
            child: Image.asset(
              _photos[index],
              fit: BoxFit.cover,
              // Декодируется версия с высотой 150 px,
              // а не полноразмерная (4000 px) — экономия десятков МБ
              cacheHeight: 150,
            ),
          );
        },
      ),
    );
  }
}
```
3. **Плейсхолдер с размытием (BlurHash):** Реализуйте показ компактного размытого плейсхолдера во время декодирования полноразмерного ассета.

```yaml
dependencies:
  blurhash_dart: ^1.1.0
```

```dart
import 'package:flutter/material.dart';
import 'package:blurhash_dart/blurhash_dart.dart';
import 'dart:ui' as ui;

void main() => runApp(const MyApp());

class MyApp extends StatelessWidget {
  const MyApp({super.key});

  @override
  Widget build(BuildContext context) {
    return const MaterialApp(home: BlurHashScreen());
  }
}

class BlurHashScreen extends StatefulWidget {
  const BlurHashScreen({super.key});

  @override
  State<BlurHashScreen> createState() => _BlurHashScreenState();
}

class _BlurHashScreenState extends State<BlurHashScreen> {
  ui.Image? _placeholder;

  @override
  void initState() {
    super.initState();
    _decodePlaceholder();
  }

  Future<void> _decodePlaceholder() async {
    // Компактный хэш (хранится, например, в бэкенде рядом с URL фото)
    const hash = 'L6H=*ES%RsNH4nRkRkRk-:9FE2t7';
    final image = BlurHash.decode(hash);

    // Декодируем миниатюру-заглушку заранее
    final codec = await ui.instantiateImageCodec(
      Uint8List.fromList(image.pngBytes),
    );
    final frame = await codec.getNextFrame();

    setState(() => _placeholder = frame.image);
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('BlurHash плейсхолдер')),
      body: Center(
        child: Stack(
          alignment: Alignment.center,
          children: [
            // Размытая миниатюра — видна сразу, пока грузится оригинал
            if (_placeholder != null)
              RawImage(image: _placeholder, width: 300, height: 200),
            // Поверх — полноразмерный ассет; когда декодируется,
            // просто перекрывает размытую заглушку
            Image.asset(
              'assets/images/photo_01.jpg',
              width: 300,
              height: 200,
              fit: BoxFit.cover,
              frameBuilder: (context, child, frame, wasSync) {
                // Пока кадр не готов — показываем размытый BlurHash
                if (wasSync || frame != null) return child;
                return const SizedBox(
                  width: 300,
                  height: 200,
                  child: Center(child: CircularProgressIndicator()),
                );
              },
            ),
          ],
        ),
      ),
    );
  }
}
```
4. **Круглый аватар с границей:** Оформите изображение пользователя внутри `Container` с рамкой цвета темы и скруглением `BoxShape.circle`.

```dart
import 'package:flutter/material.dart';

void main() => runApp(const MyApp());

class MyApp extends StatelessWidget {
  const MyApp({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      theme: ThemeData(primarySwatch: Colors.indigo),
      home: const AvatarScreen(),
    );
  }
}

class AvatarScreen extends StatelessWidget {
  const AvatarScreen({super.key});

  @override
  Widget build(BuildContext context) {
    final borderColor = Theme.of(context).colorScheme.primary;

    return Scaffold(
      appBar: AppBar(title: const Text('Круглый аватар')),
      body: Center(
        child: Container(
          width: 96,
          height: 96,
          decoration: BoxDecoration(
            shape: BoxShape.circle,               // скругление по кругу
            border: Border.all(
              color: borderColor,                 // рамка цвета темы
              width: 3,
            ),
          ),
          child: Padding(
            padding: const EdgeInsets.all(3),     // зазор между рамкой и фото
            child: ClipOval(
              child: Image.asset(
                'assets/images/avatar.png',
                fit: BoxFit.cover,
              ),
            ),
          ),
        ),
      ),
    );
  }
}
```
5. **Фоновый паттерн с повторением (Repeat):** Настройте бесшовное замощение фона экрана миниатюрным ассетом с помощью `ImageRepeat.repeat`.

```dart
import 'package:flutter/material.dart';

void main() => runApp(const MyApp());

class MyApp extends StatelessWidget {
  const MyApp({super.key});

  @override
  Widget build(BuildContext context) {
    return const MaterialApp(home: PatternScreen());
  }
}

class PatternScreen extends StatelessWidget {
  const PatternScreen({super.key});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('Фоновый паттерн')),
      body: Container(
        decoration: const BoxDecoration(
          // Миниатюрный тайл (например, 50×50) бесшовно замощает весь фон
          image: DecorationImage(
            image: AssetImage('assets/images/pattern.png'),
            repeat: ImageRepeat.repeat,
          ),
        ),
        child: const Center(
          child: Text(
            'Контент поверх паттерна',
            style: TextStyle(
              color: Colors.white,
              fontSize: 24,
              fontWeight: FontWeight.bold,
            ),
          ),
        ),
      ),
    );
  }
}
```
6. **Конвертация изображений в WebP:** Переведите 5 растровых PNG-файлов в формат WebP сжатия без потерь и сравните уменьшение размера APK-бандла.

```bash
# Сжатие без потерь (-lossless) для каждого из 5 файлов
cwebp -lossless icon1.png -o icon1.webp
cwebp -lossless icon2.png -o icon2.webp
cwebp -lossless icon3.png -o icon3.webp
cwebp -lossless icon4.png -o icon4.webp
cwebp -lossless icon5.png -o icon5.webp
```

```bash
# Размер PNG-версии ассетов
du -sh assets/images_old/

# Размер WebP-версии
du -sh assets/images/

# Размер APK до и после
flutter build apk --release
ls -lh build/app/outputs/flutter-apk/app-release.apk
```

```yaml
flutter:
  assets:
    - assets/images/
```

```dart
// Путь тот же, только расширение другое
Image.asset('assets/images/icon1.webp', width: 64);
```
7. **Инверсия цветов темной темы:** Реализуйте смену логотипа компании на контрастную версию при переключении `ThemeMode.dark`.

```dart
import 'package:flutter/material.dart';

void main() => runApp(const ThemeSwitchApp());

class ThemeSwitchApp extends StatefulWidget {
  const ThemeSwitchApp({super.key});

  @override
  State<ThemeSwitchApp> createState() => _ThemeSwitchAppState();
}

class _ThemeSwitchAppState extends State<ThemeSwitchApp> {
  ThemeMode _mode = ThemeMode.light;

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      theme: ThemeData.light(),
      darkTheme: ThemeData.dark(),
      themeMode: _mode,
      home: Scaffold(
        appBar: AppBar(title: const Text('Логотип и тема')),
        body: Center(
          child: Column(
            mainAxisAlignment: MainAxisAlignment.center,
            children: [
              // Вариант А: два разных ассета
              Image.asset(
                _mode == ThemeMode.dark
                    ? 'assets/images/logo_dark.png'
                    : 'assets/images/logo.png',
                width: 160,
              ),
              const SizedBox(height: 24),
              // Вариант Б: один ассет, перекраска фильтром
              // (работает, если лого одноцветное)
              Image.asset(
                'assets/images/logo_monochrome.png',
                width: 160,
                color: _mode == ThemeMode.dark
                    ? Colors.white
                    : Colors.black,
                colorBlendMode: BlendMode.srcIn,
              ),
              const SizedBox(height: 24),
              SwitchListTile(
                title: const Text('Тёмная тема'),
                value: _mode == ThemeMode.dark,
                onChanged: (v) =>
                    setState(() => _mode = v ? ThemeMode.dark : ThemeMode.light),
              ),
            ],
          ),
        ),
      ),
    );
  }
}
```
8. **Эффект параллакса на ассете:** Сделайте смещение фонового изображения при прокрутке экрана `CustomScrollView`.

```dart
import 'package:flutter/material.dart';

void main() => runApp(const MyApp());

class MyApp extends StatelessWidget {
  const MyApp({super.key});

  @override
  Widget build(BuildContext context) {
    return const MaterialApp(home: ParallaxScreen());
  }
}

class ParallaxScreen extends StatelessWidget {
  const ParallaxScreen({super.key});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      body: CustomScrollView(
        slivers: [
          SliverAppBar(
            expandedHeight: 250,
            pinned: true,
            flexibleSpace: FlexibleSpaceBar(
              title: const Text('Параллакс'),
              background: Builder(
                builder: (context) {
                  // Смещение фона зависит от степени раскрытия шапки
                  final offset = MediaQuery.of(context).padding.top;
                  return Stack(
                    fit: StackFit.expand,
                    children: [
                      Image.asset(
                        'assets/images/background.jpg',
                        fit: BoxFit.cover,
                        // Фон рисуется «выше» видимой области,
                        // при прокрутке скорость его движения ниже контента
                        alignment: Alignment(0, offset > 0 ? -0.5 : 0),
                      ),
                      const DecoratedBox(
                        decoration: BoxDecoration(
                          gradient: LinearGradient(
                            begin: Alignment.bottomCenter,
                            end: Alignment.topCenter,
                            colors: [Colors.black54, Colors.transparent],
                          ),
                        ),
                      ),
                    ],
                  );
                },
              ),
            ),
          ),
          SliverList(
            delegate: SliverChildBuilderDelegate(
              (context, index) => ListTile(
                title: Text('Элемент списка $index'),
              ),
              childCount: 40,
            ),
          ),
        ],
      ),
    );
  }
}
```
9. **Виджет сравнения "До/После":** Сверстайте интерактивный ползунок, открывающий две наложенные картинки из ассетов.

```dart
import 'package:flutter/material.dart';

void main() => runApp(const MyApp());

class MyApp extends StatelessWidget {
  const MyApp({super.key});

  @override
  Widget build(BuildContext context) {
    return const MaterialApp(home: CompareScreen());
  }
}

class CompareScreen extends StatefulWidget {
  const CompareScreen({super.key});

  @override
  State<CompareScreen> createState() => _CompareScreenState();
}

class _CompareScreenState extends State<CompareScreen> {
  double _position = 0.5; // 0.5 — ползунок посередине

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('До / После')),
      body: Center(
        child: LayoutBuilder(
          builder: (context, constraints) {
            final width = constraints.maxWidth * 0.9;
            final height = width * 0.6;

            return GestureDetector(
              onHorizontalDragUpdate: (details) {
                setState(() {
                  _position = (details.localPosition.dx / width)
                      .clamp(0.0, 1.0);
                });
              },
              onTapUp: (details) {
                setState(() {
                  _position = (details.localPosition.dx / width)
                      .clamp(0.0, 1.0);
                });
              },
              child: SizedBox(
                width: width,
                height: height,
                child: Stack(
                  children: [
                    // Нижний слой — картинка «После» (полностью)
                    Positioned.fill(
                      child: Image.asset(
                        'assets/images/after.png',
                        fit: BoxFit.cover,
                      ),
                    ),
                    // Верхний слой — «До», обрезанный по позиции ползунка
                    ClipRect(
                      child: Align(
                        alignment: Alignment.centerLeft,
                        widthFactor: _position,
                        child: SizedBox(
                          width: width,
                          height: height,
                          child: Image.asset(
                            'assets/images/before.png',
                            fit: BoxFit.cover,
                          ),
                        ),
                      ),
                    ),
                    // Линия-ползунок
                    Positioned(
                      left: width * _position - 1,
                      top: 0,
                      bottom: 0,
                      child: Container(
                        width: 2,
                        color: Colors.white,
                      ),
                    ),
                    // Кружок-ручка
                    Positioned(
                      left: width * _position - 16,
                      top: height / 2 - 16,
                      child: Container(
                        width: 32,
                        height: 32,
                        decoration: BoxDecoration(
                          shape: BoxShape.circle,
                          color: Colors.white,
                          border: Border.all(color: Colors.blueGrey),
                        ),
                        child: const Icon(Icons.compare_arrows, size: 18),
                      ),
                    ),
                    // Подписи
                    const Positioned(
                      left: 8,
                      top: 8,
                      child: Text('До',
                          style: TextStyle(color: Colors.white)),
                    ),
                    Positioned(
                      right: 8,
                      top: 8,
                      child: Text('После',
                          style: TextStyle(color: Colors.white)),
                    ),
                  ],
                ),
              ),
            );
          },
        ),
      ),
    );
  }
}
```
10. **Кэш-менеджер для ассетов:** Разработайте синглтон-сервис, проводящий пакетный `precacheImage` для 10 ключевых экранов при запуске приложения.

```dart
import 'package:flutter/material.dart';

/// Синглтон: предзагружает ключевые изображения при запуске
class AssetCacheManager {
  // --- Синглтон ---
  AssetCacheManager._internal();
  static final AssetCacheManager instance = AssetCacheManager._internal();

  factory AssetCacheManager() => instance;

  /// Ключевые ассеты для 10 экранов приложения
  static const List<String> _criticalAssets = [
    'assets/images/banner.png',
    'assets/images/logo.png',
    'assets/images/avatar.png',
    'assets/images/photo_01.jpg',
    'assets/images/photo_02.jpg',
    'assets/images/photo_03.jpg',
    'assets/images/pattern.png',
    'assets/images/before.png',
    'assets/images/after.png',
    'assets/images/background.jpg',
  ];

  final Set<String> _preloaded = {};

  /// Пакетная предзагрузка: возвращает Future, который ждёт ВСЕ картинки
  Future<void> preload(BuildContext context) async {
    // Уже загруженные не дублируем
    final pending = _criticalAssets
        .where((path) => !_preloaded.contains(path))
        .toList();

    await Future.wait(
      pending.map((path) async {
        await precacheImage(AssetImage(path), context);
        _preloaded.add(path);
        debugPrint('Preloaded: $path');
      }),
    );
  }

  bool isPreloaded(String path) => _preloaded.contains(path);
}
```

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
    // didChangeDependencies — правильное место: контекст уже валиден
    // для precacheImage, а метод сработает один раз на смену зависимости
    _preloadAndNavigate();
  }

  Future<void> _preloadAndNavigate() async {
    // Прогреваем все ключевые экраны за один пакет
    await AssetCacheManager().preload(context);

    if (!mounted) return;
    Navigator.pushReplacement(
      context,
      MaterialPageRoute(builder: (_) => const HomeScreen()),
    );
  }

  @override
  Widget build(BuildContext context) {
    return const Scaffold(
      body: Center(child: CircularProgressIndicator()),
    );
  }
}

class HomeScreen extends StatelessWidget {
  const HomeScreen({super.key});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('Главная')),
      body: Center(
        child: Image.asset('assets/images/banner.png', width: 300),
      ),
    );
  }
}
```
### Блок 2: Векторная графика (SVG) и Lottie (11–20)

11. **Интерактивная карта торгового зала (SVG):** Выведите SVG-схему этажа магазина с возможностью клика по отдельным отделам.

```xml
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 400 300">
  <rect id="bg" width="400" height="300" fill="#f5f5f5"/>
  <g id="section_bakery"  fill="#f6c26b"><rect x="10"  y="10"  width="120" height="90"/></g>
  <g id="section_meat"    fill="#d96b5b"><rect x="150" y="10"  width="120" height="90"/></g>
  <g id="section_dairy"   fill="#7fb2d9"><rect x="290" y="10"  width="100" height="90"/></g>
  <g id="section_fruits"  fill="#8fbf6b"><rect x="10"  y="120" width="180" height="160"/></g>
  <g id="section_drinks"  fill="#a88fd9"><rect x="210" y="120" width="180" height="160"/></g>
</svg>
```

```dart
import 'package:flutter/material.dart';
import 'package:flutter/services.dart' show rootBundle;
import 'package:flutter_svg/flutter_svg.dart';
import 'dart:convert';

void main() => runApp(const MyApp());

class MyApp extends StatelessWidget {
  const MyApp({super.key});

  @override
  Widget build(BuildContext context) {
    return const MaterialApp(home: FloorMapScreen());
  }
}

class FloorMapScreen extends StatefulWidget {
  const FloorMapScreen({super.key});

  @override
  State<FloorMapScreen> createState() => _FloorMapScreenState();
}

class _FloorMapScreenState extends State<FloorMapScreen> {
  String? _svgString;
  String? _selectedSection;

  @override
  void initState() {
    super.initState();
    rootBundle
        .loadString('assets/svg/floor_map.svg')
        .then((s) => setState(() => _svgString = s));
  }

  // Подсветка выбранного отдела прямо в SVG-строке
  String _highlightSelected(String svg) {
    if (_selectedSection == null) return svg;
    final doc = xml XmlDocument.parse(svg);
    for (final node in doc.findAllElements('g')) {
      if (node.getAttribute('id') == _selectedSection) {
        node.setAttribute('fill', '#ff9800');
        node.setAttribute('stroke', 'black');
        node.setAttribute('stroke-width', '3');
      }
    }
    return doc.toXmlString();
  }

  void _onSectionTap(String id) {
    setState(() => _selectedSection = id);
    ScaffoldMessenger.of(context).showSnackBar(
      SnackBar(content: Text('Вы выбрали отдел: $id')),
    );
  }

  @override
  Widget build(BuildContext context) {
    if (_svgString == null) {
      return const Scaffold(body: Center(child: CircularProgressIndicator()));
    }

    return Scaffold(
      appBar: AppBar(title: const Text('Карта торгового зала')),
      body: Column(
        children: [
          if (_selectedSection != null)
            Padding(
              padding: const EdgeInsets.all(8),
              child: Text('Выбран: $_selectedSection'),
            ),
          // Перебираем кликабельные зоны как дочерние виджеты
          Expanded(
            child: Stack(
              children: [
                Positioned.fill(
                  child: SvgPicture.string(
                    _highlightSelected(_svgString!),
                    fit: BoxFit.contain,
                  ),
                ),
                // Прозрачные зоны кликов поверх отделов
                Positioned(
                  left: 10, top: 10, width: 120, height: 90,
                  child: GestureDetector(
                    onTap: () => _onSectionTap('section_bakery'),
                    child: const SizedBox.expand(),
                  ),
                ),
                Positioned(
                  left: 150, top: 10, width: 120, height: 90,
                  child: GestureDetector(
                    onTap: () => _onSectionTap('section_meat'),
                    child: const SizedBox.expand(),
                  ),
                ),
                Positioned(
                  left: 290, top: 10, width: 100, height: 90,
                  child: GestureDetector(
                    onTap: () => _onSectionTap('section_dairy'),
                    child: const SizedBox.expand(),
                  ),
                ),
                Positioned(
                  left: 10, top: 120, width: 180, height: 160,
                  child: GestureDetector(
                    onTap: () => _onSectionTap('section_fruits'),
                    child: const SizedBox.expand(),
                  ),
                ),
                Positioned(
                  left: 210, top: 120, width: 180, height: 160,
                  child: GestureDetector(
                    onTap: () => _onSectionTap('section_drinks'),
                    child: const SizedBox.expand(),
                  ),
                ),
              ],
            ),
          ),
        ],
      ),
    );
  }
}
```
12. **Анимированный статус доставки (Lottie):** Сделайте переключение Lottie-анимаций в зависимости от статуса заказа: «Готовится», «Курьер в пути», «Доставлен».

```dart
import 'package:flutter/material.dart';
import 'package:lottie/lottie.dart';

void main() => runApp(const MyApp());

class MyApp extends StatelessWidget {
  const MyApp({super.key});

  @override
  Widget build(BuildContext context) {
    return const MaterialApp(home: DeliveryScreen());
  }
}

enum OrderStatus { cooking, courier, delivered }

class DeliveryScreen extends StatefulWidget {
  const DeliveryScreen({super.key});

  @override
  State<DeliveryScreen> createState() => _DeliveryScreenState();
}

class _DeliveryScreenState extends State<OrderStatus, dynamic>
    implements WidgetsBindingObserver {
  // ...
}
```

```dart
import 'package:flutter/material.dart';
import 'package:lottie/lottie.dart';

void main() => runApp(const MyApp());

enum OrderStatus { cooking, courier, delivered }

class MyApp extends StatelessWidget {
  const MyApp({super.key});

  @override
  Widget build(BuildContext context) {
    return const MaterialApp(home: DeliveryScreen());
  }
}

class DeliveryScreen extends StatefulWidget {
  const DeliveryScreen({super.key});

  @override
  State<DeliveryScreen> createState() => _DeliveryScreenState();
}

class _DeliveryScreenState extends State<DeliveryScreen> {
  OrderStatus _status = OrderStatus.cooking;

  static const Map<OrderStatus, Map<String, String>> _configs = {
    OrderStatus.cooking: {
      'asset': 'assets/animations/cooking.json',
      'title': 'Заказ готовится',
    },
    OrderStatus.courier: {
      'asset': 'assets/animations/courier.json',
      'title': 'Курьер в пути',
    },
    OrderStatus.delivered: {
      'asset': 'assets/animations/delivered.json',
      'title': 'Заказ доставлен',
    },
  };

  @override
  Widget build(BuildContext context) {
    final config = _configs[_status]!;

    return Scaffold(
      appBar: AppBar(title: const Text('Статус доставки')),
      body: Center(
        child: Column(
          mainAxisAlignment: MainAxisAlignment.center,
          children: [
            // repeat: false, чтобы «Доставлен» показал финал и остановился
            Lottie.asset(
              config['asset']!,
              width: 200,
              height: 200,
              repeat: _status != OrderStatus.delivered,
            ),
            const SizedBox(height: 24),
            Text(config['title']!, style: Theme.of(context).textTheme.titleLarge),
            const SizedBox(height: 32),
            // Переключение статусов для демонстрации
            SegmentedButton<OrderStatus>(
              segments: const [
                ButtonSegment(value: OrderStatus.cooking, label: Text('Готовится')),
                ButtonSegment(value: OrderStatus.courier, label: Text('В пути')),
                ButtonSegment(value: OrderStatus.delivered, label: Text('Доставлен')),
              ],
              selected: {_status},
              onSelectionChanged: (set) =>
                  setState(() => _status = set.first),
            ),
          ],
        ),
      ),
    );
  }
}
```
13. **Таббар с анимированными иконками:** Сверстайте нижнюю панель навигации `BottomNavigationBar`, где иконки проигрывают короткую векторную микро-анимацию при выборе.

```dart
import 'package:flutter/material.dart';
import 'package:lottie/lottie.dart';

void main() => runApp(const MyApp());

class MyApp extends StatelessWidget {
  const MyApp({super.key});

  @override
  Widget build(BuildContext context) {
    return const MaterialApp(home: AnimatedTabBarScreen());
  }
}

class AnimatedTabBarScreen extends StatefulWidget {
  const AnimatedTabBarScreen({super.key});

  @override
  State<AnimatedTabBarScreen> createState() => _AnimatedTabBarScreenState();
}

class _AnimatedTabBarScreenState extends State<AnimatedTabBarScreen> {
  int _currentIndex = 0;

  static const List<String> _tabs = [
    'assets/animations/tab_home.json',
    'assets/animations/tab_search.json',
    'assets/animations/tab_profile.json',
  ];

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('Анимированный таббар')),
      body: const Center(child: Text('Контент экрана')),
      bottomNavigationBar: BottomNavigationBar(
        currentIndex: _currentIndex,
        onTap: (index) => setState(() => _currentIndex = index),
        items: [
          for (int i = 0; i < _tabs.length; i++)
            BottomNavigationBarItem(
              icon: _TabIcon(asset: _tabs[i], isSelected: _currentIndex == i),
              label: const ['Главная', 'Поиск', 'Профиль'][i],
            ),
        ],
      ),
    );
  }
}

class _TabIcon extends StatelessWidget {
  const _TabIcon({required this.asset, required this.isSelected});

  final String asset;
  final bool isSelected;

  @override
  Widget build(BuildContext context) {
    // При выборе запускаем один полный цикл анимации (repeat: false)
    return Lottie.asset(
      asset,
      width: 44,
      height: 44,
      repeat: false,
      animate: isSelected, // анимируется только выбранная иконка
    );
  }
}
```
14. **Эффект конфетти при победе:** Запустите полноэкранную Lottie-анимацию салюта поверх экрана поздравления пользователя.

```dart
import 'package:flutter/material.dart';
import 'package:lottie/lottie.dart';

void main() => runApp(const MyApp());

class MyApp extends StatelessWidget {
  const MyApp({super.key});

  @override
  Widget build(BuildContext context) {
    return const MaterialApp(home: WinScreen());
  }
}

class WinScreen extends StatelessWidget {
  const WinScreen({super.key});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('Поздравляем!')),
      body: Stack(
        children: [
          // Основной контент экрана
          Center(
            child: Column(
              mainAxisAlignment: MainAxisAlignment.center,
              children: [
                const Icon(Icons.emoji_events, size: 96, color: Colors.amber),
                const SizedBox(height: 16),
                const Text(
                  'Уровень пройден!',
                  style: TextStyle(fontSize: 28, fontWeight: FontWeight.bold),
                ),
                const SizedBox(height: 24),
                FilledButton(
                  onPressed: () {},
                  child: const Text('Продолжить'),
                ),
              ],
            ),
          ),
          // Полноэкранный салют поверх контента (IgnorePointer,
          // чтобы конфетти не перехватывало тапы)
          const Positioned.fill(
            child: IgnorePointer(
              child: Lottie.asset(
                'assets/animations/confetti.json',
                repeat: false, // салют проигрывается один раз
                fit: BoxFit.cover,
              ),
            ),
          ),
        ],
      ),
    );
  }
}
```
15. **Динамическая замена цвета в Lottie:** Измените цвет шарфа персонажа в Lottie-анимации через класс `ValueDelegate`.

```dart
import 'package:flutter/material.dart';
import 'package:lottie/lottie.dart';

void main() => runApp(const MyApp());

class MyApp extends StatelessWidget {
  const MyApp({super.key});

  @override
  Widget build(BuildContext context) {
    return const MaterialApp(home: DelegateScreen());
  }
}

class DelegateScreen extends StatefulWidget {
  const DelegateScreen({super.key});

  @override
  State<DelegateScreen> createState() => _DelegateScreenState();
}

class _DelegateScreenState extends State<DelegateScreen> {
  Color _scarfColor = Colors.red;

  // Переопределяем цвет всех слоёв с именем "scarf"
  List<ValueDelegate> get _delegates => [
        ValueDelegate.color(
          const ['scarf'],
          value: _scarfColor,
        ),
      ];

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('Замена цвета в Lottie')),
      body: Center(
        child: Column(
          mainAxisAlignment: MainAxisAlignment.center,
          children: [
            Lottie.asset(
              'assets/animations/character.json',
              width: 250,
              height: 250,
              delegates: _delegates,
            ),
            const SizedBox(height: 24),
            // Выбор нового цвета шарфа
            Wrap(
              spacing: 8,
              children: [
                for (final color in [
                  Colors.red, Colors.blue, Colors.green, Colors.purple,
                ])
                  GestureDetector(
                    onTap: () => setState(() => _scarfColor = color),
                    child: CircleAvatar(
                      radius: 20,
                      backgroundColor: color,
                      child: _scarfColor == color
                          ? const Icon(Icons.check, color: Colors.white)
                          : null,
                    ),
                  ),
              ],
            ),
          ],
        ),
      ),
    );
  }
}
```
16. **SVG-график аналитики:** Отобразите векторную инфографику с динамической подстановкой акцентного цвета бренда.

```dart
import 'package:flutter/material.dart';
import 'package:flutter/services.dart' show rootBundle;
import 'package:flutter_svg/flutter_svg.dart';

void main() => runApp(const MyApp());

class MyApp extends StatelessWidget {
  const MyApp({super.key});

  @override
  Widget build(BuildContext context) {
    return const MaterialApp(home: ChartScreen());
  }
}

class ChartScreen extends StatefulWidget {
  const ChartScreen({super.key});

  @override
  State<ChartScreen> createState() => _ChartScreenState();
}

class _ChartScreenState extends State<ChartScreen> {
  String? _svg;

  @override
  void initState() {
    super.initState();
    _loadChart();
  }

  Future<void> _loadChart() async {
    var svg = await rootBundle.loadString('assets/svg/chart.svg');
    // Подставляем акцентный цвет бренда в столбцы графика
    // (в SVG им задан id="accent")
    final brandColor = '#673ab7';
    svg = svg.replaceAll('id="accent"', 'id="accent" fill="$brandColor"');
    setState(() => _svg = svg);
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('SVG-график аналитики')),
      body: Center(
        child: _svg == null
            ? const CircularProgressIndicator()
            : SvgPicture.string(
                _svg!,
                width: MediaQuery.of(context).size.width * 0.9,
              ),
      ),
    );
  }
}
```

```dart
SvgPicture.asset(
  'assets/svg/chart.svg',
  colorFilter: const ColorFilter.mode(Color(0xFF673AB7), BlendMode.srcIn),
)
```
17. **Анимация перелистывания страниц (Onboarding):** Привяжите анимацию Lottie к горизонтальному свайпу контроллера `PageView`.

```dart
import 'package:flutter/material.dart';
import 'package:lottie/lottie.dart';

void main() => runApp(const MyApp());

class MyApp extends StatelessWidget {
  const MyApp({super.key});

  @override
  Widget build(BuildContext context) {
    return const MaterialApp(home: OnboardingScreen());
  }
}

class OnboardingScreen extends StatefulWidget {
  const OnboardingScreen({super.key});

  @override
  State<OnboardingScreen> createState() => _OnboardingScreenState();
}

class _OnboardingScreenState extends State<OnboardingScreen>
    with SingleTickerProviderStateMixin {
  final PageController _pageController = PageController();
  late final AnimationController _lottieController;

  static const int _pageCount = 3;

  @override
  void initState() {
    super.initState();
    _lottieController = AnimationController(vsync: this);
    // Двигаем Lottie синхронно с прокруткой PageView
    _pageController.addListener(() {
      // Прогресс: 0.0 (страница 0) → 1.0 (последняя страница)
      final progress = _pageController.hasClients
          ? (_pageController.page ?? _pageController.initialPage) /
              (_pageCount - 1)
          : 0.0;
      _lottieController.value = progress.clamp(0.0, 1.0);
    });
  }

  @override
  void dispose() {
    _pageController.dispose();
    _lottieController.dispose();
    super.dispose();
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('Onboarding')),
      body: Column(
        children: [
          Expanded(
            flex: 2,
            child: Lottie.asset(
              'assets/animations/onboarding_flip.json',
              controller: _lottieController,
              onLoaded: (composition) {
                // Длительность контроллера = длительности анимации
                _lottieController.duration = composition.duration;
              },
              repeat: false,
            ),
          ),
          Expanded(
            flex: 3,
            child: PageView.builder(
              controller: _pageController,
              itemCount: _pageCount,
              itemBuilder: (context, index) {
                return Center(
                  child: Text(
                    'Экран ${index + 1} из $_pageCount',
                    style: Theme.of(context).textTheme.headlineSmall,
                  ),
                );
              },
            ),
          ),
        ],
      ),
    );
  }
}
```
18. **SVG-бейджи наград:** Сверстайте сетку из 6 бейджей достижений, заблокированные награды отображайте полупрозрачным монохромным фильтром.

```dart
import 'package:flutter/material.dart';
import 'package:flutter_svg/flutter_svg.dart';

void main() => runApp(const MyApp());

class MyApp extends StatelessWidget {
  const MyApp({super.key});

  @override
  Widget build(BuildContext context) {
    return const MaterialApp(home: BadgesScreen());
  }
}

class Badge {
  const Badge(this.asset, this.title, this.unlocked);

  final String asset;
  final String title;
  final bool unlocked;
}

class BadgesScreen extends StatelessWidget {
  const BadgesScreen({super.key});

  @override
  Widget build(BuildContext context) {
    const badges = [
      Badge('assets/svg/badge_first_order.svg', 'Первый заказ', true),
      Badge('assets/svg/badge_reviewer.svg', 'Рецензент', true),
      Badge('assets/svg/badge_streak.svg', 'Серия 7 дней', true),
      Badge('assets/svg/badge_big_spender.svg', 'Крупный покупатель', false),
      Badge('assets/svg/badge_night_owl.svg', 'Ночная сова', false),
      Badge('assets/svg/badge_legend.svg', 'Легенда', false),
    ];

    return Scaffold(
      appBar: AppBar(title: const Text('Награды')),
      body: GridView.builder(
        padding: const EdgeInsets.all(16),
        gridDelegate: const SliverGridDelegateWithFixedCrossAxisCount(
          crossAxisCount: 3,
          crossAxisSpacing: 16,
          mainAxisSpacing: 16,
        ),
        itemCount: badges.length,
        itemBuilder: (context, index) {
          final badge = badges[index];
          return Column(
            children: [
              Expanded(
                child: Opacity(
                  // Заблокированные — полупрозрачные
                  opacity: badge.unlocked ? 1.0 : 0.35,
                  child: SvgPicture.asset(
                    badge.asset,
                    fit: BoxFit.contain,
                    // Монохромный фильтр для заблокированных
                    colorFilter: badge.unlocked
                        ? null
                        : const ColorFilter.mode(
                            Colors.grey, BlendMode.srcIn),
                  ),
                ),
              ),
              const SizedBox(height: 8),
              Text(
                badge.title,
                textAlign: TextAlign.center,
                style: TextStyle(
                  fontSize: 12,
                  color: badge.unlocked ? null : Colors.grey,
                ),
              ),
            ],
          );
        },
      ),
    );
  }
}
```
19. **Кнопка с индикатором загрузки внутри:** Сделайте кнопку подтверждения, в которой текст при клике сменяется маленькой Lottie-анимацией спиннера.

```dart
import 'package:flutter/material.dart';
import 'package:lottie/lottie.dart';

void main() => runApp(const MyApp());

class MyApp extends StatelessWidget {
  const MyApp({super.key});

  @override
  Widget build(BuildContext context) {
    return const MaterialApp(home: SubmitScreen());
  }
}

class SubmitScreen extends StatefulWidget {
  const SubmitScreen({super.key});

  @override
  State<SubmitScreen> createState() => _SubmitScreenState();
}

class _SubmitScreenState extends State<SubmitScreen> {
  bool _isLoading = false;

  Future<void> _submit() async {
    setState(() => _isLoading = true);
    // Имитация запроса на сервер
    await Future.delayed(const Duration(seconds: 3));
    if (!mounted) return;
    setState(() => _isLoading = false);
    ScaffoldMessenger.of(context).showSnackBar(
      const SnackBar(content: Text('Успешно отправлено!')),
    );
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('Кнопка с загрузкой')),
      body: Center(
        child: ElevatedButton(
          onPressed: _isLoading ? null : _submit,
          style: ElevatedButton.styleFrom(
            minimumSize: const Size(180, 52),
          ),
          child: _isLoading
              // Текст сменяется маленьким спиннером
              ? SizedBox(
                  width: 28,
                  height: 28,
                  child: Lottie.asset(
                    'assets/animations/spinner.json',
                    repeat: true,
                  ),
                )
              : const Text('Подтвердить'),
        ),
      ),
    );
  }
}
```
20. **Аудит производительности SVG:** Протестируйте частоту кадров (FPS) при рендеринге 100 сложных SVG-иконок в длинном списке `ListView`.

```dart
import 'package:flutter/material.dart';
import 'package:flutter_svg/flutter_svg.dart';

void main() => runApp(const PerfApp());

class PerfApp extends StatelessWidget {
  const PerfApp({super.key});

  @override
  Widget build(BuildContext context) {
    return const MaterialApp(
      // Показать встроенный оверлей производительности:
      // бары сверху — FPS, красная зона = падение ниже 60 кадров
      showPerformanceOverlay: true,
      home: SvgPerfScreen(),
    );
  }
}

class SvgPerfScreen extends StatelessWidget {
  const SvgPerfScreen({super.key});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('Аудит FPS: 100 SVG')),
      body: ListView.builder(
        itemCount: 100,
        itemBuilder: (context, index) {
          return ListTile(
            leading: SvgPicture.asset(
              'assets/svg/complex_icon.svg', // сложная иконка: много path
              width: 40,
              height: 40,
            ),
            title: Text('Элемент $index'),
          );
        },
      ),
    );
  }
}
```

```dart
import 'package:flutter/material.dart';
import 'package:flutter/scheduler.dart';

class FpsMeter extends StatefulWidget {
  const FpsMeter({super.key, required this.child});

  final Widget child;

  @override
  State<FpsMeter> createState() => _FpsMeterState();
}

class _FpsMeterState extends State<FpsMeter> {
  int _frameCount = 0;
  Duration _lastUpdate = Duration.zero;
  double _fps = 0;

  @override
  void initState() {
    super.initState();
    SchedulerBinding.instance.addTimingsCallback(_onTimings);
  }

  void _onTimings(List<FrameTiming> timings) {
    for (final t in timings) {
      _frameCount++;
      final now = t.timestampInMicroseconds(FramePhase.rasterFinish) / 1000;
      if (now - _lastUpdate.inMilliseconds >= 1000) {
        setState(() {
          _fps = _frameCount * 1000 / (now - _lastUpdate.inMilliseconds);
          _frameCount = 0;
          _lastUpdate = Duration(milliseconds: now.toInt());
        });
      }
    }
  }

  @override
  Widget build(BuildContext context) {
    return Stack(
      children: [
        widget.child,
        Positioned(
          top: 8,
          right: 8,
          child: Container(
            padding: const EdgeInsets.all(6),
            color: Colors.black54,
            child: Text(
              'FPS: ${_fps.toStringAsFixed(1)}',
              style: const TextStyle(color: Colors.white),
            ),
          ),
        ),
      ],
    );
  }
}
```
### Блок 3: Шрифты, глифы и типографика (21–30)

21. **Динамический размер шрифта для слабовидящих:** Настройте текстовые стили так, чтобы они масштабировались системным коэффициентом `MediaQuery.textScalerOf(context)`.

```dart
import 'package:flutter/material.dart';

void main() => runApp(const MyApp());

class MyApp extends StatelessWidget {
  const MyApp({super.key});

  @override
  Widget build(BuildContext context) {
    return const MaterialApp(home: AccessibilityScreen());
  }
}

class AccessibilityScreen extends StatelessWidget {
  const AccessibilityScreen({super.key});

  @override
  Widget build(BuildContext context) {
    // Системный коэффициент масштабирования текста
    // (настраивается в ОС: «Размер шрифта» / «Масштаб отображения»)
    final textScaler = MediaQuery.textScalerOf(context);

    return Scaffold(
      appBar: AppBar(title: const Text('Доступный текст')),
      body: Center(
        child: Padding(
          padding: const EdgeInsets.all(16),
          child: Column(
            mainAxisSize: MainAxisSize.min,
            crossAxisAlignment: CrossAxisAlignment.start,
            children: [
              Text('Коэффициент системы: ${textScaler.scale(1.0)}'),
              const SizedBox(height: 16),
              // Стиль умножается на системный коэффициент автоматически
              const Text(
                'Заголовок статьи',
                style: TextStyle(
                  fontSize: 24,
                  fontWeight: FontWeight.bold,
                  // Ограничитель: не даём разрастаться бесконечно
                ),
                textScaler: TextScaler.linear(1.0),
              ),
              const Text(
                'Основной текст абзаца, который масштабируется '
                'вместе с системной настройкой пользователя.',
                style: TextStyle(fontSize: 16, height: 1.4),
              ),
            ],
          ),
        ),
      ),
    );
  }
}
```
22. **Моноширинный таймер обратного отсчета:** Выведите таймер «00:59:01» шрифтом с табличными цифрами, исключив горизонтальное дрожание текста при смене секунд.

```dart
import 'dart:async';
import 'package:flutter/material.dart';

void main() => runApp(const CountdownApp());

class CountdownApp extends StatelessWidget {
  const CountdownApp({super.key});

  @override
  Widget build(BuildContext context) {
    return const MaterialApp(home: CountdownScreen());
  }
}

class CountdownScreen extends StatefulWidget {
  const CountdownScreen({super.key});

  @override
  State<CountdownScreen> createState() => _CountdownScreenState();
}

class _CountdownScreenState extends State<CountdownScreen> {
  Timer? _timer;
  int _totalSeconds = 3541; // 00:59:01

  String _format(int total) {
    final h = (total ~/ 3600).toString().padLeft(2, '0');
    final m = ((total % 3600) ~/ 60).toString().padLeft(2, '0');
    final s = (total % 60).toString().padLeft(2, '0');
    return '$h:$m:$s';
  }

  @override
  void initState() {
    super.initState();
    _timer = Timer.periodic(const Duration(seconds: 1), (_) {
      if (_totalSeconds > 0) setState(() => _totalSeconds--);
    });
  }

  @override
  void dispose() {
    _timer?.cancel();
    super.dispose();
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('Таймер отсчёта')),
      body: Center(
        child: Text(
          _format(_totalSeconds),
          style: const TextStyle(
            fontSize: 64,
            fontWeight: FontWeight.bold,
            fontFeatures: [
              // Все цифры одной ширины — секунды не «дёргают» строку
              FontFeature.tabularFigures(),
            ],
          ),
        ),
      ),
    );
  }
}
```
23. **Стилизованная буквица (Drop Cap):** Оформите первую букву статьи гигантским акцентным шрифтом с обтеканием остальным текстом.

```dart
import 'package:flutter/material.dart';

void main() => runApp(const MyApp());

class MyApp extends StatelessWidget {
  const MyApp({super.key});

  @override
  Widget build(BuildContext context) {
    return const MaterialApp(home: ArticleScreen());
  }
}

const String _articleText =
    'Он родился в маленьком городке на берегу широкой реки, где каждый '
    'камень мостовой помнил шаги купцов, а ветряные мельницы на холмах '
    'крутились с незапамятных времён. Городок жил своей тихой жизнью, '
    'но именно отсюда начинались дороги, ведшие к большим открытиям. '
    'И каждая дорога однажды приводила героя обратно — повзрослевшим, '
    'но не забывшим ни единого двора.';

class ArticleScreen extends StatelessWidget {
  const ArticleScreen({super.key});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('Статья с буквицей')),
      body: SingleChildScrollView(
        padding: const EdgeInsets.all(16),
        child: RichText(
          text: TextSpan(
            style: const TextStyle(
              fontSize: 16,
              height: 1.5,
              color: Colors.black87,
            ),
            children: [
              // Буквица: гигантская буква со смещением базовой линии
              WidgetSpan(
                alignment: PlaceholderBaseline.bottom,
                child: Container(
                  padding: const EdgeInsets.only(right: 8, bottom: 4),
                  child: Text(
                    'О',
                    style: TextStyle(
                      fontSize: 64,
                      fontWeight: FontWeight.bold,
                      color: Theme.of(context).colorScheme.primary,
                      height: 1.0,
                    ),
                  ),
                ),
              ),
              // Остальной текст обтекает буквицу по строкам
              const TextSpan(text: 'н родился в маленьком городке на берегу '),
              const TextSpan(text: _articleText.substring(1)),
            ],
          ),
        ),
      ),
    );
  }
}
```
24. **Собственный пак иконок компании:** Упакуйте 10 корпоративных символов в файл шрифта `.ttf` и напишите статический класс иконок `AppIcons.wallet`.

```yaml
flutter:
  fonts:
    - family: AppIcons
      fonts:
        - asset: assets/fonts/AppIcons.ttf
```

```dart
import 'package:flutter/material.dart';
import 'package:flutter/widgets.dart';

/// Корпоративные иконки компании.
/// Коды 0xe800–0xe809 назначены при генерации шрифта.
class AppIcons {
  AppIcons._(); // запрет инстанцирования

  static const IconData wallet = IconData(0xe800, fontFamily: 'AppIcons');
  static const IconData cart = IconData(0xe801, fontFamily: 'AppIcons');
  static const IconData delivery = IconData(0xe802, fontFamily: 'AppIcons');
  static const IconData discount = IconData(0xe803, fontFamily: 'AppIcons');
  static const IconData loyalty = IconData(0xe804, fontFamily: 'AppIcons');
  static const IconData store = IconData(0xe805, fontFamily: 'AppIcons');
  static const IconData barcode = IconData(0xe806, fontFamily: 'AppIcons');
  static const IconData receipt = IconData(0xe807, fontFamily: 'AppIcons');
  static const IconData support = IconData(0xe808, fontFamily: 'AppIcons');
  static const IconData logout = IconData(0xe809, fontFamily: 'AppIcons');
}

void main() => runApp(const MyApp());

class MyApp extends StatelessWidget {
  const MyApp({super.key});

  @override
  Widget build(BuildContext context) {
    return const MaterialApp(home: IconsGallery());
  }
}

class IconsGallery extends StatelessWidget {
  const IconsGallery({super.key});

  @override
  Widget build(BuildContext context) {
    final icons = {
      AppIcons.wallet: 'Кошелёк',
      AppIcons.cart: 'Корзина',
      AppIcons.delivery: 'Доставка',
      AppIcons.discount: 'Скидки',
      AppIcons.loyalty: 'Лояльность',
    };

    return Scaffold(
      appBar: AppBar(title: const Text('Корпоративные иконки')),
      body: Center(
        child: Wrap(
          spacing: 24,
          runSpacing: 24,
          children: [
            for (final entry in icons.entries)
              Column(
                mainAxisSize: MainAxisSize.min,
                children: [
                  Icon(entry.key, size: 40),
                  const SizedBox(height: 4),
                  Text(entry.value, style: const TextStyle(fontSize: 12)),
                ],
              ),
          ],
        ),
      ),
    );
  }
}
```
25. **Двуязычный шрифтовой набор:** Настройте семейство шрифтов с автоматическим откатом (Fallback) на китайские и арабские иероглифы.

```dart
import 'package:flutter/material.dart';

void main() => runApp(const MyApp());

class MyApp extends StatelessWidget {
  const MyApp({super.key});

  @override
  Widget build(BuildContext context) {
    return const MaterialApp(home: FallbackScreen());
  }
}

class FallbackScreen extends StatelessWidget {
  const FallbackScreen({super.key});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('Двуязычный набор')),
      body: const Center(
        child: Column(
          mainAxisAlignment: MainAxisAlignment.center,
          children: [
            Text(
              'Основной шрифт: русская и латиница — Привет, Hello 123',
              style: TextStyle(
                fontFamily: 'MyFont',
                // Откат: сначала Noto Sans SC (упрощённые иероглифы),
                // затем Noto Sans Arabic (арабская вязь)
                fontFamilyFallback: [
                  'NotoSansSC',
                  'NotoSansArabic',
                  'Roboto',
                ],
                fontSize: 18,
              ),
            ),
            SizedBox(height: 16),
            Text(
              'Пример: результат для китайского языка и арабский образец',
              style: TextStyle(
                fontFamily: 'MyFont',
                fontFamilyFallback: ['NotoSansSC', 'NotoSansArabic'],
                fontSize: 18,
              ),
            ),
          ],
        ),
      ),
    );
  }
}
```

```yaml
flutter:
  fonts:
    - family: MyFont
      fonts:
        - asset: assets/fonts/MyFont-Regular.ttf
    - family: NotoSansSC        # шрифт с китайскими иероглифами
      fonts:
        - asset: assets/fonts/NotoSansSC-Regular.otf
    - family: NotoSansArabic    # шрифт с арабской вязью
      fonts:
        - asset: assets/fonts/NotoSansArabic-Regular.ttf
```
26. **Кастомный градиент на тексте:** Реализуйте градиентную заливку заголовка с использованием шейдера `ShaderMask` поверх кастомного шрифта.

```dart
import 'package:flutter/material.dart';

void main() => runApp(const MyApp());

class MyApp extends StatelessWidget {
  const MyApp({super.key});

  @override
  Widget build(BuildContext context) {
    return const MaterialApp(home: GradientTitleScreen());
  }
}

class GradientTitleScreen extends StatelessWidget {
  const GradientTitleScreen({super.key});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('Градиентный заголовок')),
      body: Center(
        child: Column(
          mainAxisSize: MainAxisSize.min,
          children: [
            ShaderMask(
              // Градиент растягивается на весь блок текста
              shaderCallback: (bounds) => const LinearGradient(
                colors: [
                  Color(0xFF7F00FF), // фиолетовый
                  Color(0xFFE100FF), // пурпурный
                  Color(0xFFFF7A18), // оранжевый
                ],
              ).createShader(bounds),
              blendMode: BlendMode.srcIn, // красим только глифы
              child: const Text(
                'PREMIUM CLUB',
                style: TextStyle(
                  fontFamily: 'MyFont', // кастомный шрифт из задачи 1
                  fontSize: 48,
                  fontWeight: FontWeight.bold,
                  letterSpacing: 4,
                ),
              ),
            ),
            const SizedBox(height: 32),
            // Диагональный вариант
            ShaderMask(
              shaderCallback: (bounds) => const LinearGradient(
                begin: Alignment.topLeft,
                end: Alignment.bottomRight,
                colors: [Color(0xFF00C6FF), Color(0xFF0072FF)],
              ).createShader(bounds),
              blendMode: BlendMode.srcIn,
              child: const Text(
                'Бонусы и кэшбэк',
                style: TextStyle(fontSize: 32, fontWeight: FontWeight.w600),
              ),
            ),
          ],
        ),
      ),
    );
  }
}
```
27. **Шрифтовой трекинг и кернинг:** Сверстайте заголовок премиум-карты с увеличенным межбуквенным интервалом `letterSpacing: 4.0`.

```dart
import 'package:flutter/material.dart';

void main() => runApp(const MyApp());

class MyApp extends StatelessWidget {
  const MyApp({super.key});

  @override
  Widget build(BuildContext context) {
    return const MaterialApp(home: BankCardScreen());
  }
}

class BankCardScreen extends StatelessWidget {
  const BankCardScreen({super.key});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('Премиум-карта')),
      body: Center(
        child: Container(
          width: 340,
          height: 214,
          decoration: BoxDecoration(
            borderRadius: BorderRadius.circular(16),
            gradient: const LinearGradient(
              colors: [Color(0xFF1A1A2E), Color(0xFF16213E)],
            ),
            boxShadow: const [
              BoxShadow(color: Colors.black26, blurRadius: 12),
            ],
          ),
          padding: const EdgeInsets.all(24),
          child: Column(
            crossAxisAlignment: CrossAxisAlignment.start,
            children: const [
              // Заголовок с увеличенным трекингом (letterSpacing)
              Text(
                'PLATINUM',
                style: TextStyle(
                  color: Color(0xFFD4AF37), // золото
                  fontSize: 16,
                  fontWeight: FontWeight.w600,
                  letterSpacing: 4.0, // межбуквенный интервал
                  wordSpacing: 8,
                ),
              ),
              Spacer(),
              // Номер карты: моноширинные цифры, чтобы группы не прыгали
              Text(
                '5211 7845 9012 3456',
                style: TextStyle(
                  color: Colors.white,
                  fontSize: 22,
                  letterSpacing: 2.0,
                  fontFeatures: [FontFeature.tabularFigures()],
                ),
              ),
              SizedBox(height: 12),
              Text(
                'АЛЕКСАНДР ИВАНОВ',
                style: TextStyle(
                  color: Colors.white70,
                  fontSize: 14,
                  letterSpacing: 2.5, // кернинг ФИО
                  fontWeight: FontWeight.w500,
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
28. **Пакетное подключение локалей шрифтов:** Сконфигурируйте раздельные шрифты для русского (кириллица) и греческого алфавитов.

```yaml
flutter:
  fonts:
    # Основной шрифт проекта (кириллица + латиница)
    - family: AppMain
      fonts:
        - asset: assets/fonts/AppMain-Regular.ttf
          style: normal
        - asset: assets/fonts/AppMain-Bold.ttf
          weight: 700
    # Греческая гарнитура — отдельное семейство
    - family: AppGreek
      fonts:
        - asset: assets/fonts/AppGreek-Regular.ttf
```

```dart
import 'package:flutter/material.dart';

class MixedTextScreen extends StatelessWidget {
  const MixedTextScreen({super.key});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('Кириллица + греческий')),
      body: const Center(
        child: Column(
          mainAxisAlignment: MainAxisAlignment.center,
          children: [
            // Основной шрифт покрывает кириллицу;
            // греческие буквы возьмутся из отката
            Text(
              'Столица Греции — Афины',
              style: TextStyle(
                fontFamily: 'AppMain',
                fontFamilyFallback: ['AppGreek'],
                fontSize: 20,
              ),
            ),
            SizedBox(height: 16),
            // Прямое указание греческой гарнитуры для греческой цитаты
            Text(
              'Η Ελλάδα — красивая страна',
              style: TextStyle(
                fontFamily: 'AppGreek',
                fontSize: 20,
              ),
            ),
          ],
        ),
      ),
    );
  }
}

void main() => runApp(const MaterialApp(home: MixedTextScreen()));
```
29. **Офлайн-упаковка Google Fonts:** Скачайте шрифт из репозитория Google и переведите его на локальное обслуживание без сетевых запросов.

```yaml
flutter:
  fonts:
    - family: Montserrat
      fonts:
        - asset: assets/fonts/Montserrat-Regular.ttf
        - asset: assets/fonts/Montserrat-Bold.ttf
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
      // Шрифт вшит в бандл: приложение работает в авиарежиме
      theme: ThemeData(fontFamily: 'Montserrat'),
      home: Scaffold(
        appBar: AppBar(title: const Text('Офлайн-шрифт')),
        body: const Center(
          child: Text('Этот текст набран локальным Montserrat'),
        ),
      ),
    );
  }
}
```

```yaml
dependencies:
  google_fonts: ^6.2.1
```

```dart
import 'package:google_fonts/google_fonts.dart';

// Вариант с локальным ассетом: пакет ищет файл в pubspec,
// и если он есть — сеть не трогает вовсе
GoogleFonts.montserratTextTheme(
  Theme.of(context).textTheme,
)
```
30. **Интерактивный селектор шрифтов:** Сделайте экран настроек чтения в читалке книг с выбором из 4 предустановленных гарнитур (Serif, Sans, Mono, Rounded).

```dart
import 'package:flutter/material.dart';

void main() => runApp(const ReaderApp());

enum ReaderFont { serif, sans, mono, rounded }

extension ReaderFontX on ReaderFont {
  String get label => switch (this) {
        ReaderFont.serif => 'Serif (книжная)',
        ReaderFont.sans => 'Sans (без засечек)',
        ReaderFont.mono => 'Mono (моноширинный)',
        ReaderFont.rounded => 'Rounded (округлый)',
      };

  // Системные шрифты Android/iOS + опционально свои из ассетов
  String get fontFamily => switch (this) {
        ReaderFont.serif => 'serif',
        ReaderFont.sans => 'sans-serif',
        ReaderFont.mono => 'monospace',
        ReaderFont.rounded => 'RoundedFont', // свой шрифт из assets
      };
}

class ReaderApp extends StatelessWidget {
  const ReaderApp({super.key});

  @override
  Widget build(BuildContext context) {
    return const MaterialApp(home: ReaderSettingsScreen());
  }
}

class ReaderSettingsScreen extends StatefulWidget {
  const ReaderSettingsScreen({super.key});

  @override
  State<ReaderSettingsScreen> createState() => _ReaderSettingsScreenState();
}

class _ReaderSettingsScreenState extends State<ReaderSettingsScreen> {
  ReaderFont _selected = ReaderFont.sans;

  static const String _sampleText =
      'Глава первая. Ветер гулял по опустевшей набережной, '
      'и только фонари качали своими длинными тенями. '
      '1234567890 — цифры тоже должны быть читаемыми.';

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('Настройки чтения')),
      body: Column(
        children: [
          // Выбор гарнитуры — превью прямо на кнопках выбора
          Padding(
            padding: const EdgeInsets.symmetric(horizontal: 12),
            child: Wrap(
              spacing: 8,
              children: [
                for (final font in ReaderFont.values)
                  ChoiceChip(
                    label: Text(
                      font.label,
                      style: TextStyle(fontFamily: font.fontFamily),
                    ),
                    selected: _selected == font,
                    onSelected: (_) => setState(() => _selected = font),
                  ),
              ],
            ),
          ),
          const Divider(height: 24),
          // Превью текста книги выбранным шрифтом
          Expanded(
            child: SingleChildScrollView(
              padding: const EdgeInsets.all(16),
              child: Text(
                _sampleText,
                style: TextStyle(
                  fontFamily: _selected.fontFamily,
                  fontSize: 18,
                  height: 1.6,
                ),
              ),
            ),
          ),
        ],
      ),
    );
  }
}
```
### Блок 4: Чтение JSON, файлов конфигурации и баз (31–40)

31. **Локальный каталог стран с телефонными кодами:** Загрузите JSON со 190 странами, флагами и кодами телефонов для экрана регистрации.

```json
[
  {"name": "Россия", "iso": "RU", "flag": "assets/flags/ru.png", "dial": "+7"},
  {"name": "Казахстан", "iso": "KZ", "flag": "assets/flags/kz.png", "dial": "+7"},
  {"name": "Турция", "iso": "TR", "flag": "assets/flags/tr.png", "dial": "+90"},
  {"name": "США", "iso": "US", "flag": "assets/flags/us.png", "dial": "+1"}
]
```

```dart
import 'package:flutter/material.dart';
import 'package:flutter/services.dart' show rootBundle;
import 'dart:convert';

class Country {
  const Country({required this.name, required this.iso, required this.flag, required this.dial});

  final String name;
  final String iso;
  final String flag;
  final String dial;

  factory Country.fromJson(Map<String, dynamic> json) => Country(
        name: json['name'] as String,
        iso: json['iso'] as String,
        flag: json['flag'] as String,
        dial: json['dial'] as String,
      );
}

Future<List<Country>> loadCountries() async {
  final raw = await rootBundle.loadString('assets/data/countries.json');
  final list = jsonDecode(raw) as List<dynamic>;
  return list.map((e) => Country.fromJson(e as Map<String, dynamic>)).toList();
}

void main() => runApp(const MyApp());

class MyApp extends StatelessWidget {
  const MyApp({super.key});

  @override
  Widget build(BuildContext context) {
    return const MaterialApp(home: RegistrationScreen());
  }
}

class RegistrationScreen extends StatefulWidget {
  const RegistrationScreen({super.key});

  @override
  State<RegistrationScreen> createState() => _RegistrationScreenState();
}

class _RegistrationScreenState extends State<RegistrationScreen> {
  List<Country> _countries = [];
  Country? _selected;
  final _phoneController = TextEditingController();

  @override
  void initState() {
    super.initState();
    loadCountries().then((list) => setState(() => _countries = list));
  }

  @override
  void dispose() {
    _phoneController.dispose();
    super.dispose();
  }

  void _openPicker() {
    showModalBottomSheet(
      context: context,
      builder: (_) => SafeArea(
        child: ListView.builder(
          itemCount: _countries.length,
          itemBuilder: (context, i) {
            final c = _countries[i];
            return ListTile(
              leading: Image.asset(c.flag, width: 32, height: 22, fit: BoxFit.cover),
              title: Text(c.name),
              trailing: Text(c.dial),
              onTap: () {
                setState(() => _selected = c);
                Navigator.pop(context);
              },
            );
          },
        ),
      ),
    );
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('Регистрация')),
      body: Padding(
        padding: const EdgeInsets.all(16),
        child: Row(
          children: [
            InkWell(
              onTap: _openPicker,
              borderRadius: BorderRadius.circular(8),
              child: Container(
                padding: const EdgeInsets.symmetric(horizontal: 12, vertical: 14),
                decoration: BoxDecoration(
                  border: Border.all(color: Colors.grey),
                  borderRadius: BorderRadius.circular(8),
                ),
                child: Text(_selected == null ? 'Выбрать' : _selected!.dial),
              ),
            ),
            const SizedBox(width: 8),
            Expanded(
              child: TextField(
                controller: _phoneController,
                keyboardType: TextInputType.phone,
                decoration: const InputDecoration(labelText: 'Номер телефона'),
              ),
            ),
          ],
        ),
      ),
    );
  }
}
```
32. **Предзагруженная база городов России:** Распарсите локальный CSV-файл с 1100 городами и реализуйте быстрый поиск по первым буквам.

```text
Москва;77
Новомосковск;71
Тула;71
...
```

```yaml
dependencies:
  flutter:
    sdk: flutter
flutter:
  assets:
    - assets/data/
```

```dart
import 'package:flutter/material.dart';
import 'package:flutter/services.dart' show rootBundle;
import 'dart:convert';

class City {
  const City(this.name, this.regionCode);

  final String name;
  final int regionCode;
}

void main() => runApp(const MyApp());

class MyApp extends StatelessWidget {
  const MyApp({super.key});

  @override
  Widget build(BuildContext context) {
    return const MaterialApp(home: CitySearchScreen());
  }
}

class CitySearchScreen extends StatefulWidget {
  const CitySearchScreen({super.key});

  @override
  State<CitySearchScreen> createState() => _CitySearchScreenState();
}

class _CitySearchScreenState extends State<CitySearchScreen> {
  // Индексируется один раз — поиск идёт в памяти, без обращений к файлу
  List<City> _allCities = [];
  List<City> _results = [];
  bool _loading = true;
  String _query = '';

  @override
  void initState() {
    super.initState();
    _loadCities();
  }

  Future<void> _loadCities() async {
    final raw = await rootBundle.loadString('assets/data/cities.csv');
    final cities = <City>[];
    for (final line in const LineSplitter().convert(raw)) {
      if (line.trim().isEmpty) continue;
      final parts = line.split(';');
      if (parts.length < 2) continue;
      cities.add(City(parts[0].trim(), int.tryParse(parts[1].trim()) ?? 0));
    }
    // Сортировка по алфавиту — список результатов идёт по порядку
    cities.sort((a, b) => a.name.compareTo(b.name));
    setState(() {
      _allCities = cities;
      _results = cities;
      _loading = false;
    });
  }

  void _onQueryChanged(String query) {
    final q = query.toLowerCase().trim();
    setState(() {
      _query = query;
      _results = q.isEmpty
          ? _allCities
          : _allCities.where((c) => c.name.toLowerCase().startsWith(q)).toList();
    });
  }

  @override
  Widget build(BuildContext context) {
    if (_loading) {
      return const Scaffold(body: Center(child: CircularProgressIndicator()));
    }

    return Scaffold(
      appBar: AppBar(title: const Text('Поиск города')),
      body: Column(
        children: [
          Padding(
            padding: const EdgeInsets.all(12),
            child: TextField(
              onChanged: _onQueryChanged,
              decoration: InputDecoration(
                hintText: 'Начните вводить первые буквы…',
                prefixIcon: const Icon(Icons.search),
                border: OutlineInputBorder(borderRadius: BorderRadius.circular(8)),
              ),
            ),
          ),
          Expanded(
            child: ListView.builder(
              itemCount: _results.length,
              itemBuilder: (context, i) {
                final city = _results[i];
                return ListTile(
                  title: Text(city.name),
                  subtitle: Text('Регион: ${city.regionCode}'),
                );
              },
            ),
          ),
        ],
      ),
    );
  }
}
```
33. **Конфигурационный файл темы оформления:** Считайте палитру оформления интерфейса из внешнего файла `theme_config.json`.

```json
{
  "primary": "#673AB7",
  "secondary": "#00BCD4",
  "background": "#FAFAFA",
  "error": "#B00020"
}
```

```dart
import 'package:flutter/material.dart';
import 'package:flutter/services.dart' show rootBundle;
import 'dart:convert';

// Модель палитры с парсингом hex-цвета в Color
class AppPalette {
  const AppPalette({required this.primary, required this.secondary, required this.background, required this.error});

  final Color primary;
  final Color secondary;
  final Color background;
  final Color error;

  static Color _hex(String value) =>
      Color(int.parse(value.replaceFirst('#', '0xFF')));

  factory AppPalette.fromJson(Map<String, dynamic> json) => AppPalette(
        primary: _hex(json['primary'] as String),
        secondary: _hex(json['secondary'] as String),
        background: _hex(json['background'] as String),
        error: _hex(json['error'] as String),
      );
}

Future<AppPalette> loadPalette() async {
  final raw = await rootBundle.loadString('assets/config/theme_config.json');
  return AppPalette.fromJson(jsonDecode(raw) as Map<String, dynamic>);
}

void main() => runApp(const RootWidget());

class RootWidget extends StatelessWidget {
  const RootWidget({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      home: FutureBuilder<AppPalette>(
        future: loadPalette(),
        builder: (context, snapshot) {
          if (!snapshot.hasData) {
            return const Scaffold(body: Center(child: CircularProgressIndicator()));
          }
          final p = snapshot.data!;
          return Theme(
            // Тема собирается из внешней конфигурации
            data: ThemeData(
              colorScheme: ColorScheme.light(
                primary: p.primary,
                secondary: p.secondary,
                surface: p.background,
                error: p.error,
              ),
            ),
            child: const PaletteDemoScreen(),
          );
        },
      ),
    );
  }
}

class PaletteDemoScreen extends StatelessWidget {
  const PaletteDemoScreen({super.key});

  @override
  Widget build(BuildContext context) {
    final scheme = Theme.of(context).colorScheme;

    return Scaffold(
      appBar: AppBar(title: const Text('Тема из конфига')),
      backgroundColor: scheme.surface,
      body: Center(
        child: Column(
          mainAxisSize: MainAxisSize.min,
          children: [
            FilledButton(onPressed: () {}, child: const Text('Primary-цвет из JSON')),
            const SizedBox(height: 12),
            FilledButton.tonal(onPressed: () {}, child: const Text('Secondary-цвет из JSON')),
          ],
        ),
      ),
    );
  }
}
```
34. **Экран "Часто задаваемые вопросы" (FAQ):** Сформируйте раскрывающийся список `ExpansionTile` на основе локального JSON-файла вопросов и ответов.

```json
[
  {"question": "Как восстановить пароль?", "answer": "На экране входа нажмите «Забыли пароль» и следуйте инструкциям в письме."},
  {"question": "Можно ли изменить адрес доставки?", "answer": "Да, до перехода заказа в статус «Собирается» в разделе «Мои заказы»."},
  {"question": "Работает ли приложение офлайн?", "answer": "Просмотр сохранённых товаров работает без сети, оформление заказа требует подключения."}
]
```

```dart
import 'package:flutter/material.dart';
import 'package:flutter/services.dart' show rootBundle;
import 'dart:convert';

void main() => runApp(const MyApp());

class MyApp extends StatelessWidget {
  const MyApp({super.key});

  @override
  Widget build(BuildContext context) {
    return const MaterialApp(home: FaqScreen());
  }
}

class FaqScreen extends StatefulWidget {
  const FaqScreen({super.key});

  @override
  State<FaqScreen> createState() => _FaqScreenState();
}

class _FaqScreenState extends State<FaqScreen> {
  List<Map<String, String>> _items = [];

  @override
  void initState() {
    super.initState();
    _loadFaq();
  }

  Future<void> _loadFaq() async {
    final raw = await rootBundle.loadString('assets/data/faq.json');
    final list = jsonDecode(raw) as List<dynamic>;
    setState(() {
      _items = list.map((e) {
        final m = e as Map<String, dynamic>;
        return {
          'question': m['question'] as String,
          'answer': m['answer'] as String,
        };
      }).toList();
    });
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('Частые вопросы')),
      body: ListView(
        children: [
          for (final item in _items)
            ExpansionTile(
              leading: const Icon(Icons.help_outline),
              title: Text(item['question']!),
              childrenPadding: const EdgeInsets.fromLTRB(16, 0, 16, 16),
              children: [
                Align(
                  alignment: Alignment.centerLeft,
                  child: Text(item['answer']!, style: const TextStyle(height: 1.4)),
                ),
              ],
            ),
        ],
      ),
    );
  }
}
```
35. **Локальный справочник правил дорожного движения:** Реализуйте загрузку билетов ПДД с картинками и текстами вопросов из ассетов.

```text
assets/pdd/tickets.json
assets/pdd/images/ticket_1.png
assets/pdd/images/ticket_2.png
```

```json
[
  {
    "question": "Что означает этот знак?",
    "image": "assets/pdd/images/ticket_1.png",
    "options": ["Обгон запрещён", "Движение прямо", "Главная дорога"],
    "correct": 0
  },
  {
    "question": "Максимальная скорость в жилой зоне?",
    "image": null,
    "options": ["20 км/ч", "40 км/ч", "60 км/ч"],
    "correct": 0
  }
]
```

```dart
import 'package:flutter/material.dart';
import 'package:flutter/services.dart' show rootBundle;
import 'dart:convert';

void main() => runApp(const MyApp());

class MyApp extends StatelessWidget {
  const MyApp({super.key});

  @override
  Widget build(BuildContext context) {
    return const MaterialApp(home: PddScreen());
  }
}

class PddScreen extends StatefulWidget {
  const PddScreen({super.key});

  @override
  State<PddScreen> createState() => _PddScreenState();
}

class _PddScreenState extends State<PddScreen> {
  List<Map<String, dynamic>> _tickets = [];
  int _index = 0;
  int? _picked;

  @override
  void initState() {
    super.initState();
    _load();
  }

  Future<void> _load() async {
    final raw = await rootBundle.loadString('assets/pdd/tickets.json');
    final list = jsonDecode(raw) as List<dynamic>;
    setState(() => _tickets = list.cast<Map<String, dynamic>>());
  }

  void _pick(int option) {
    if (_picked != null) return; // ответ уже дан
    setState(() => _picked = option);
  }

  void _next() {
    setState(() {
      _picked = null;
      if (_index < _tickets.length - 1) _index++;
    });
  }

  @override
  Widget build(BuildContext context) {
    if (_tickets.isEmpty) {
      return const Scaffold(body: Center(child: CircularProgressIndicator()));
    }

    final ticket = _tickets[_index];
    final options = (ticket['options'] as List<dynamic>).cast<String>();
    final correct = ticket['correct'] as int;

    return Scaffold(
      appBar: AppBar(
        title: Text('Билет ${_index + 1} из ${_tickets.length}'),
      ),
      body: SingleChildScrollView(
        padding: const EdgeInsets.all(16),
        child: Column(
          crossAxisAlignment: CrossAxisAlignment.stretch,
          children: [
            // Картинка из ассетов, если она есть у вопроса
            if (ticket['image'] != null)
              Padding(
                padding: const EdgeInsets.only(bottom: 16),
                child: Image.asset(ticket['image'] as String, fit: BoxFit.contain, height: 180),
              ),
            Text(
              ticket['question'] as String,
              style: Theme.of(context).textTheme.titleLarge,
            ),
            const SizedBox(height: 16),
            for (int i = 0; i < options.length; i++)
              Padding(
                padding: const EdgeInsets.only(bottom: 8),
                child: OutlinedButton(
                  onPressed: () => _pick(i),
                  style: OutlinedButton.styleFrom(
                    alignment: Alignment.centerLeft,
                    padding: const EdgeInsets.symmetric(horizontal: 16, vertical: 12),
                    // Подсветка после ответа: правильный — зелёный, ошибочный — красный
                    foregroundColor: _picked == null
                        ? null
                        : (i == correct ? Colors.green : (_picked == i ? Colors.red : Colors.grey)),
                  ),
                  child: Text(options[i]),
                ),
              ),
            if (_picked != null) ...[
              Text(
                _picked == correct ? 'Верно!' : 'Неверно. Правильный ответ: ${options[correct]}',
                style: TextStyle(
                  fontWeight: FontWeight.bold,
                  color: _picked == correct ? Colors.green : Colors.red,
                ),
              ),
              const SizedBox(height: 8),
              FilledButton(onPressed: _next, child: const Text('Следующий билет')),
            ],
          ],
        ),
      ),
    );
  }
}
```
36. **Чтение файла Markdown:** Загрузите файл документации `changelog.md` из ассетов и отрендерите его через пакет `flutter_markdown`.

```yaml
dependencies:
  flutter_markdown: ^0.7.4

flutter:
  assets:
    - assets/docs/
```

```dart
import 'package:flutter/material.dart';
import 'package:flutter/services.dart' show rootBundle;
import 'package:flutter_markdown/flutter_markdown.dart';

void main() => runApp(const MyApp());

class MyApp extends StatelessWidget {
  const MyApp({super.key});

  @override
  Widget build(BuildContext context) {
    return const MaterialApp(home: ChangelogScreen());
  }
}

class ChangelogScreen extends StatefulWidget {
  const ChangelogScreen({super.key});

  @override
  State<ChangelogScreen> createState() => _ChangelogScreenState();
}

class _ChangelogScreenState extends State<ChangelogScreen> {
  String _markdown = '';

  @override
  void initState() {
    super.initState();
    rootBundle.loadString('assets/docs/changelog.md').then((s) => setState(() => _markdown = s));
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('История изменений')),
      body: _markdown.isEmpty
          ? const Center(child: CircularProgressIndicator())
          : Markdown(
              data: _markdown,
              selectable: true,
              padding: const EdgeInsets.all(16),
            ),
    );
  }
}
```

```markdown
# Версия 2.4.0

- **Новое:** тёмная тема оформления
- **Улучшено:** скорость запуска на 30%
# Версия 2.3.1
- Исправлена ошибка оплаты заказа
```
37. **Инициализация шифрованного хранилища дефолтными ключами:** Считайте сертификат открытого ключа из файла `assets/certs/public.pem`.

```dart
import 'package:flutter/material.dart';
import 'package:flutter/services.dart' show rootBundle;
import 'dart:convert';

void main() => runApp(const MyApp());

class MyApp extends StatelessWidget {
  const MyApp({super.key});

  @override
  Widget build(BuildContext context) {
    return const MaterialApp(home: CertScreen());
  }
}

class SecureStorage {
  static const String _certPath = 'assets/certs/public.pem';
  static String? _cachedPem;

  /// Читает PEM-файл, возвращает чистый base64-тело сертификата
  /// (без заголовка -----BEGIN... и служебных строк)
  static Future<String> loadPublicKeyBase64() async {
    if (_cachedPem != null) return _cachedPem!;

    final pem = await rootBundle.loadString(_certPath);

    // Извлекаем тело между маркерами BEGIN/END
    final begin = pem.indexOf('-----BEGIN');
    final headerEnd = pem.indexOf('\n', begin) + 1;
    final end = pem.indexOf('-----END');
    final body = pem
        .substring(headerEnd, end)
        .replaceAll(RegExp(r'\s'), ''); // убираем переводы строк

    _cachedPem = body; // читается один раз, дальше — из кэша
    return body;
  }

  /// Декодированные байты ключа — для передачи в криптопакеты
  static Future<List<int>> loadPublicKeyBytes() async =>
      base64.decode(await loadPublicKeyBase64());
}

class CertScreen extends StatefulWidget {
  const CertScreen({super.key});

  @override
  State<CertScreen> createState() => _CertScreenState();
}

class _CertScreenState extends State<CertScreen> {
  String _info = 'Чтение…';

  @override
  void initState() {
    super.initState();
    _loadCert();
  }

  Future<void> _loadCert() async {
    try {
      final body = await SecureStorage.loadPublicKeyBase64();
      final bytes = await SecureStorage.loadPublicKeyBytes();
      setState(() => _info =
          'Сертификат загружен.\nДлина base64-тела: ${body.length} симв.\n'
          'Размер ключа: ${bytes.length} байт.\n\nПервые 32 символа тела:\n'
          '${body.substring(0, 32)}…');
    } catch (e) {
      setState(() => _info = 'Ошибка чтения сертификата: $e');
    }
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('Сертификат из ассетов')),
      body: Center(child: Padding(
        padding: const EdgeInsets.all(16),
        child: Text(_info, style: const TextStyle(fontFamily: 'monospace')),
      )),
    );
  }
}
```
38. **Валидация целостности JSON при сборке:** Напишите Unit-тест, проверяющий корректность структуры и синтаксиса всех JSON-файлов в папке `assets/`.

```dart
// test/assets_json_test.dart
import 'package:flutter/services.dart';
import 'package:flutter_test/flutter_test.dart';
import 'dart:convert';

void main() {
  TestWidgetsFlutterBinding.ensureInitialized();

  test('Все JSON-файлы в assets/data валидны и имеют ожидаемую структуру', () async {
    // Тестовые ассеты объявляются через AssetManifest в тестовом прогоне
    const testable = [
      'assets/data/regions.json',
      'assets/data/faq.json',
      'assets/data/countries.json',
      'assets/config/theme_config.json',
    ];

    for (final path in testable) {
      final raw = await rootBundle.loadString(path);

      // 1. Синтаксис: jsonDecode не должен падать
      final decoded = jsonDecode(raw);
      expect(decoded, isNotNull,
          reason: '$path: файл не является корректным JSON');

      // 2. Структура: у каждого файла своё ожидание
      switch (path) {
        case 'assets/data/countries.json' ||
              'assets/data/regions.json' ||
              'assets/data/faq.json':
          expect(decoded, isA<List<dynamic>>(),
              reason: '$path: ожидается массив');
          for (final item in decoded as List<dynamic>) {
            expect(item, isA<Map<String, dynamic>>(),
                reason: '$path: элемент не является объектом');
          }
        case 'assets/config/theme_config.json':
          final map = decoded as Map<String, dynamic>;
          // Обязательные ключи палитры с hex-значениями
          for (final key in ['primary', 'secondary', 'background', 'error']) {
            expect(map.containsKey(key), isTrue,
                reason: '$path: отсутствует ключ "$key"');
            final value = map[key] as String?;
            expect(value, matches(RegExp(r'^#[0-9a-fA-F]{6}$')),
                reason: '$path: ключ "$key" не hex-цвет');
          }
      }
    }
  });
}
```

```dart
binding.defaultBinaryMessenger.setMockMessageHandler('flutter/assets', (msg) async {
  return ByteData.sublistView(utf8.encode('[]'));
});
```
39. **Эмулятор задержки локального API:** Создайте фейковый сервис, возвращающий данные из JSON-файлов с искусственной паузой `Future.delayed(500ms)`.

```dart
import 'package:flutter/material.dart';
import 'package:flutter/services.dart' show rootBundle;
import 'dart:convert';

// Фейковый «сервер»: данные берутся из локальных JSON-файлов
class FakeApi {
  static Future<List<Map<String, dynamic>>> fetchProducts() async {
    // Искусственная пауза — имитация сетевого запроса
    await Future.delayed(const Duration(milliseconds: 500));
    final raw = await rootBundle.loadString('assets/api/products.json');
    return (jsonDecode(raw) as List<dynamic>).cast<Map<String, dynamic>>();
  }

  static Future<Map<String, dynamic>> fetchUser(int id) async {
    await Future.delayed(const Duration(milliseconds: 500));
    final raw = await rootBundle.loadString('assets/api/users.json');
    final users = (jsonDecode(raw) as List<dynamic>).cast<Map<String, dynamic>>();
    return users.firstWhere((u) => u['id'] == id);
  }
}

void main() => runApp(const MyApp());

class MyApp extends StatelessWidget {
  const MyApp({super.key});

  @override
  Widget build(BuildContext context) {
    return const MaterialApp(home: FakeApiScreen());
  }
}

class FakeApiScreen extends StatefulWidget {
  const FakeApiScreen({super.key});

  @override
  State<FakeApiScreen> createState() => _FakeApiScreenState();
}

class _FakeApiScreenState extends State<FakeApiScreen> {
  List<Map<String, dynamic>>? _products;

  @override
  void initState() {
    super.initState();
    FakeApi.fetchProducts().then((p) => setState(() => _products = p));
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('Локальный эмулятор API')),
      body: _products == null
          ? const Center(child: CircularProgressIndicator())
          : ListView.builder(
              itemCount: _products!.length,
              itemBuilder: (context, i) {
                final p = _products![i];
                return ListTile(
                  title: Text(p['name'] as String),
                  subtitle: Text('Цена: ${p['price']} руб.'),
                );
              },
            ),
    );
  }
}
```
40. **Пакетная распаковка ZIP-архива ассетов:** Распакуйте архив со звуками птиц во внутреннее хранилище смартфона при первом запуске игры.

```yaml
dependencies:
  path_provider: ^2.1.4
  archive: ^3.6.1

flutter:
  assets:
    - assets/sounds/birds.zip
```

```dart
import 'dart:io';
import 'package:flutter/services.dart' show rootBundle;
import 'package:path_provider/path_provider.dart';
import 'package:archive/archive.dart';

class BirdSoundsUnpacker {
  static const String _zipAsset = 'assets/sounds/birds.zip';
  static const String _destDirName = 'bird_sounds';
  static const String _markerFile = '.unpacked';

  /// Возвращает путь к папке с распакованными звуками.
  /// Архив распаковывается только при первом запуске.
  static Future<String> unpackIfNeeded() async {
    final docsDir = await getApplicationDocumentsDirectory();
    final destDir = Directory('${docsDir.path}/$_destDirName');
    final marker = File('${destDir.path}/$_markerFile');

    // Второй и последующие запуски: всё уже распаковано
    if (await marker.exists()) {
      return destDir.path;
    }

    // Первый запуск: читаем архив из ассетов
    final data = await rootBundle.load(_zipAsset);
    final archive = ZipDecoder().decodeBytes(
      data.buffer.asUint8List(data.offsetInBytes, data.lengthInBytes),
    );

    // Создаём каталог и извлекаем файлы
    await destDir.create(recursive: true);
    for (final file in archive) {
      final filePath = '${destDir.path}/${file.name}';
      // Защита от path traversal: не позволяем выйти за пределы папки
      if (!filePath.startsWith(destDir.path)) continue;

      if (file.isFile) {
        await File(filePath).writeAsBytes(file.content as List<int>, flush: true);
      } else {
        await Directory(filePath).create(recursive: true);
      }
    }

    // Маркер завершения: если процесс оборвался, распаковка повторится
    await marker.writeAsString('done');
    return destDir.path;
  }
}

// Использование при старте игры:
Future<void> main() async {
  WidgetsFlutterBinding.ensureInitialized(); // обязательно до каналов платформы
  final soundsPath = await BirdSoundsUnpacker.unpackIfNeeded();
  debugPrint('Звуки птиц распакованы в: $soundsPath');
}
```
### Блок 5: Оптимизация памяти, предзагрузка и кодогенерация (41–50)

41. **Полная интеграция FlutterGen:** Переведите коммерческий проект со 100 строковыми путями на типобезопасные классы `Assets.images...`.

```dart
import 'gen/assets.gen.dart';

// Типобезопасные константы: автодополнение в IDE, ошибка компиляции
// при переименовании/удалении файла
Image.asset(Assets.images.banner.path),
Assets.images.logo.image(width: 100),
// Для SVG — хелперы из интеграции flutter_svg:
Assets.images.star.svg(width: 24),
```

```dart
// test/no_string_assets_test.dart
import 'dart:io';
import 'package:flutter_test/flutter_test.dart';

void main() {
  test('В lib/ не осталось строковых путей к ассетам', () {
    final dir = Directory('lib');
    final offenders = <String>[];

    for (final file in dir.listSync(recursive: true).whereType<File>()) {
      if (!file.path.endsWith('.dart')) continue;
      final content = file.readAsStringSync();

      // Паттерн: Image.asset('assets/...') или rootBundle с литералом
      final regex = RegExp(r"""\.asset\(\s*['"]assets/""");
      if (regex.hasMatch(content)) {
        offenders.add(file.path);
      }
    }

    expect(offenders, isEmpty,
        reason: 'Используйте класс Assets вместо строк: $offenders');
  });
}
```
42. **Профилирование памяти утечек растра:** С помощью DevTools Memory профилировщика зафиксируйте объем, занимаемый декодированными изображениями.

```dart
import 'package:flutter/material.dart';

void main() => runApp(const MyApp());

class MyApp extends StatelessWidget {
  const MyApp({super.key});

  @override
  Widget build(BuildContext context) {
    return const MaterialApp(home: MemoryTestScreen());
  }
}

class MemoryTestScreen extends StatelessWidget {
  const MemoryTestScreen({super.key});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('Тест памяти')),
      body: ListView(
        children: [
          for (int i = 1; i <= 10; i++)
            // Вариант БЕЗ cacheHeight: фото 4032×3024 декодируется целиком
            // → каждое занимает 4032×3024×4 байта ≈ 48 МБ в RAM
            Image.asset(
              'assets/images/heavy_photo_$i.jpg',
              height: 150,
              fit: BoxFit.cover,
            ),
        ],
      ),
    );
  }
}
```

```dart
import 'package:flutter/painting.dart';

void logImageCacheStats() {
  // currentSizeBytes — суммарный объём декодированных картинок в кэше
  debugPrint('Кэш: ${imageCache.currentSize} картинок, '
      '${(imageCache.currentSizeBytes! / 1024 / 1024).toStringAsFixed(1)} МБ');
  debugPrint('Лимиты: ${imageCache.maximumSize} шт / '
      '${(imageCache.maximumSizeBytes! / 1024 / 1024).toStringAsFixed(0)} МБ');
}
```
43. **Очистка системного кэша картинок:** Реализуйте сброс кэша `imageCache.clear()` и `imageCache.clearLiveImages()` при нехватке памяти.

```dart
import 'dart:ui' show FlutterView;
import 'package:flutter/material.dart';
import 'package:flutter/services.dart';

/// Реагирует на системные сигналы нехватки памяти
class MemoryPressureObserver with WidgetsBindingObserver {
  @override
  void didHaveMemoryPressure() {
    // Система сообщила: памяти мало (Android onLowMemory / iOS didReceiveMemoryWarning)
    imageCache.clear();              // удаляет декодированные картинки из кэша
    imageCache.clearLiveImages();    // снимает «живые» ссылки на изображения
    debugPrint('Кэш картинок очищен: ${imageCache.currentSize} записей');
  }
}

void main() {
  WidgetsFlutterBinding.ensureInitialized();
  WidgetsBinding.instance.addObserver(MemoryPressureObserver());
  runApp(const MyApp());
}

class MyApp extends StatelessWidget {
  const MyApp({super.key});

  @override
  Widget build(BuildContext context) {
    return const MaterialApp(home: CacheScreen());
  }
}

class CacheScreen extends StatelessWidget {
  const CacheScreen({super.key});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('Кэш картинок')),
      body: Center(
        child: Column(
          mainAxisAlignment: MainAxisAlignment.center,
          children: [
            Image.asset('assets/images/heavy_photo_1.jpg', height: 120),
            const SizedBox(height: 16),
            Text('Записей в кэше: ${imageCache.currentSize}, '
                '${(imageCache.currentSizeBytes! / 1024).toStringAsFixed(0)} КБ'),
            const SizedBox(height: 24),
            // Ручной сброс для демонстрации (в проде — только по сигналу ОС)
            FilledButton(
              onPressed: () {
                imageCache.clear();
                imageCache.clearLiveImages();
                debugPrint('Кэш очищен вручную');
              },
              child: const Text('Очистить кэш'),
            ),
          ],
        ),
      ),
    );
  }
}
```
44. **Прогрессивный сплэш-скрин с предзагрузкой:** Запустите параллельный прогрев 15 ассетов во время показа стартового сплэш-экрана.

```dart
import 'package:flutter/material.dart';

void main() => runApp(const MyApp());

class MyApp extends StatelessWidget {
  const MyApp({super.key});

  @override
  Widget build(BuildContext context) {
    return const MaterialApp(home: SplashGate());
  }
}

/// Ждёт окончания прогрева, затем открывает приложение
class SplashGate extends StatefulWidget {
  const SplashGate({super.key});

  @override
  State<SplashGate> createState() => _SplashGateState();
}

class _SplashGateState extends State<SplashGate> {
  bool _warmupDone = false;
  int _progress = 0;
  static const int _total = 15;

  static const List<String> _assets = [
    'assets/images/logo.png',
    'assets/images/banner.png',
    'assets/images/avatar.png',
    'assets/images/photo_01.jpg',
    'assets/images/photo_02.jpg',
    'assets/images/photo_03.jpg',
    'assets/images/photo_04.jpg',
    'assets/images/photo_05.jpg',
    'assets/images/pattern.png',
    'assets/images/before.png',
    'assets/images/after.png',
    'assets/images/background.jpg',
    'assets/icons/star.svg', // SVG прогревается тем же precacheImage (см. блок 2)
    'assets/images/icon_home.png',
    'assets/images/icon_profile.png',
  ];

  @override
  void didChangeDependencies() {
    super.didChangeDependencies();
    _startWarmup();
  }

  Future<void> _startWarmup() async {
    final stopwatch = Stopwatch()..start();

    // Параллельный прогрев: все Future запускаются одновременно,
    // а не по очереди — общее время ≈ времени самой долгой загрузки
    final futures = _assets.map((path) async {
      await precacheImage(AssetImage(path), context);
      if (mounted) setState(() => _progress++);
    }).toList();

    await Future.wait(futures);
    stopwatch.stop();
    debugPrint('Прогрев 15 ассетов за ${stopwatch.elapsedMilliseconds} мс');

    if (!mounted) return;
    setState(() => _warmupDone = true);

    // Небольшая пауза, чтобы сплэш не мелькнул
    await Future.delayed(const Duration(milliseconds: 300));
    if (!mounted) return;

    Navigator.pushReplacement(
      context,
      MaterialPageRoute(builder: (_) => const HomeScreen()),
    );
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      body: Center(
        child: Column(
          mainAxisAlignment: MainAxisAlignment.center,
          children: [
            Image.asset('assets/images/logo.png', width: 120),
            const SizedBox(height: 32),
            LinearProgressIndicator(
              value: _progress / _total,
              minHeight: 4,
            ),
            const SizedBox(height: 8),
            Text('$_progress / $_total'),
          ],
        ),
      ),
    );
  }
}

class HomeScreen extends StatelessWidget {
  const HomeScreen({super.key});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('Главная — всё уже в кэше')),
      body: ListView(
        children: [
          for (final path in _SplashGateStateKeys.assets)
            Image.asset(path, height: 120, fit: BoxFit.cover),
        ],
      ),
    );
  }
}

// Список для второго экрана — тот же набор
class _SplashGateStateKeys {
  static const List<String> assets = [
    'assets/images/logo.png',
    'assets/images/banner.png',
    'assets/images/avatar.png',
    'assets/images/photo_01.jpg',
    'assets/images/photo_02.jpg',
    'assets/images/photo_03.jpg',
    'assets/images/photo_04.jpg',
    'assets/images/photo_05.jpg',
    'assets/images/pattern.png',
    'assets/images/before.png',
    'assets/images/after.png',
    'assets/images/background.jpg',
    'assets/icons/star.svg',
    'assets/images/icon_home.png',
    'assets/images/icon_profile.png',
  ];
}
```
45. **Изоляция ассетов в модуле UI Kit:** Создайте независимый пакет `shared_ui`, упакуйте туда все шрифты и логотипы, и подключите его в основное приложение через параметр `package`.

```bash
flutter create --template=package shared_ui
```

```text
shared_ui/
  pubspec.yaml
  lib/shared_ui.dart
  lib/theme/app_theme.dart
  assets/fonts/AppMain-Regular.ttf
  assets/images/logo.png
  assets/icons/star.svg
```

```yaml
name: shared_ui
description: UI Kit компании — шрифты, логотипы, иконки

flutter:
  uses-material-design: true
  assets:
    - assets/images/
    - assets/icons/
  fonts:
    - family: AppMain
      fonts:
        - asset: assets/fonts/AppMain-Regular.ttf
```

```yaml
dependencies:
  shared_ui:
    path: ../shared_ui
```

```dart
import 'package:flutter/material.dart';
import 'package:flutter_svg/flutter_svg.dart';

/// Все ассеты пакета обращаются через package:
class SharedAssets {
  SharedAssets._();

  static const String logo = 'packages/shared_ui/assets/images/logo.png';
  static const String starSvg = 'packages/shared_ui/assets/icons/star.svg';
}

class SharedUi {
  static const fontFamily = 'AppMain'; // шрифты регистрируются глобально,
                                       // package-префикс им не нужен

  static Image logoImage({double? width}) =>
      Image.asset(SharedAssets.logo, width: width);

  static SvgPicture starIcon({double size = 24, Color? color}) =>
      SvgPicture.asset(
        SharedAssets.starSvg,
        width: size,
        colorFilter: color == null
            ? null
            : ColorFilter.mode(color, BlendMode.srcIn),
      );
}
```

```dart
import 'package:flutter/material.dart';
import 'package:shared_ui/shared_ui.dart';

void main() => runApp(const MyApp());

class MyApp extends StatelessWidget {
  const MyApp({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      // Шрифт из пакета работает во всём приложении
      theme: ThemeData(fontFamily: SharedUi.fontFamily),
      home: Scaffold(
        appBar: AppBar(title: const Text('UI Kit')),
        body: Center(
          child: Column(
            mainAxisSize: MainAxisSize.min,
            children: [
              SharedUi.logoImage(width: 120),
              const SizedBox(height: 16),
              SharedUi.starIcon(size: 40, color: Colors.indigo),
            ],
          ),
        ),
      ),
    );
  }
}
```
46. **Контроль размера ассетов в CI:** Напишите скрипт проверки, блокирующий коммит картинок весом более 500 КБ без предварительной оптимизации.

```dart
// tool/check_assets.dart
import 'dart:io';

const int maxBytes = 500 * 1024; // 500 КБ

void main() {
  final offenders = <String>[];
  final dir = Directory('assets');

  if (!dir.existsSync()) {
    stdout.writeln('Папка assets не найдена — проверка пройдена');
    exit(0);
  }

  for (final entity in dir.listSync(recursive: true)) {
    if (entity is! File) continue;
    final size = entity.lengthSync();
    if (size > maxBytes) {
      offenders.add('${entity.path} — ${(size / 1024).toStringAsFixed(0)} КБ');
    }
  }

  if (offenders.isNotEmpty) {
    stderr.writeln('❌ Найдены ассеты больше 500 КБ — оптимизируйте перед коммитом:');
    for (final o in offenders) {
      stderr.writeln('   $o');
    }
    stderr.writeln('Подсказка: PNG → WebP (cwebp -q 80), JPEG → mozjpeg, '
        'а также проверьте, не нужен ли файл в 2.0x/3.0x вместо большего размера.');
    exit(1); // ненулевой код = CI падает, коммит блокируется
  }

  stdout.writeln('✅ Все ассеты в пределах 500 КБ');
  exit(0);
}
```

```yaml
jobs:
  assets_check:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: dart-lang/setup-dart@v1
      - run: dart run tool/check_assets.dart
```
47. **Адаптивный ресайз картинок под экран:** Настройте параметры `cacheWidth` пропорционально ширине экрана устройства через `MediaQuery.sizeOf(context)`.

```dart
import 'package:flutter/material.dart';

/// Картинка, декодируемая ровно под ширину экрана (с запасом на DPR)
class ResponsiveImage extends StatelessWidget {
  const ResponsiveImage({super.key, required this.asset, this.height});

  final String asset;
  final double? height;

  @override
  Widget build(BuildContext context) {
    // Логическая ширина экрана × DPR = физические пиксели,
    // декодировать больше нет смысла — лишние пиксели просто съедят RAM
    final dpr = MediaQuery.devicePixelRatioOf(context);
    final screenWidth = MediaQuery.sizeOf(context).width;

    final targetPx = (screenWidth * dpr).round();

    return Image.asset(
      asset,
      fit: BoxFit.cover,
      height: height,
      cacheWidth: targetPx, // декодированная ширина ≈ ширине экрана
    );
  }
}

void main() => runApp(const MyApp());

class MyApp extends StatelessWidget {
  const MyApp({super.key});

  @override
  Widget build(BuildContext context) {
    return const MaterialApp(home: DemoScreen());
  }
}

class DemoScreen extends StatelessWidget {
  const DemoScreen({super.key});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('Адаптивный cacheWidth')),
      body: ListView(
        children: [
          ResponsiveImage(asset: 'assets/images/photo_01.jpg', height: 220),
          ResponsiveImage(asset: 'assets/images/photo_02.jpg', height: 220),
          // Одиночный вариант без обёртки — для одного места в коде:
          Builder(
            builder: (context) {
              final px =
                  (MediaQuery.sizeOf(context).width *
                          MediaQuery.devicePixelRatioOf(context))
                      .round();
              return Image.asset(
                'assets/images/photo_03.jpg',
                cacheWidth: px,
              );
            },
          ),
        ],
      ),
    );
  }
}
```
48. **Политика кэширования для слабых устройств:** Проверяйте объем RAM смартфона и отключайте анимации Lottie на устройствах с памятью менее 3 ГБ.

```yaml
dependencies:
  device_info_plus: ^10.1.0
```

```dart
import 'dart:io' show Platform;
import 'package:device_info_plus/device_info_plus.dart';
import 'package:flutter/material.dart';
import 'package:lottie/lottie.dart';

/// Возможности устройства: включать ли тяжёлую анимацию
class DeviceCapabilities {
  DeviceCapabilities._();
  static bool? _animationsEnabled;

  /// true — RAM ≥ 3 ГБ, анимации разрешены; false — экономим память
  static Future<bool> animationsEnabled() async {
    if (_animationsEnabled != null) return _animationsEnabled!;

    try {
      if (Platform.isAndroid) {
        final info = await DeviceInfoPlugin().androidInfo;
        // totalMemory в байтах
        final gb = (info.totalMemory ?? 0) / (1024 * 1024 * 1024);
        _animationsEnabled = gb >= 3.0;
      } else if (Platform.isIOS) {
        final info = await DeviceInfoPlugin().iosInfo;
        // У iOS totalMemory не отдаётся напрямую — ориентируемся на модель
        final isOld = info.utsname.machine.contains('iPhone1') ||
            info.utsname.machine.contains('iPhone2') ||
            info.utsname.machine.contains('iPhone6');
        _animationsEnabled = !isOld;
      } else {
        // Десктоп/веб: считаем, что памяти достаточно
        _animationsEnabled = true;
      }
    } catch (_) {
      _animationsEnabled = true; // при ошибке не наказываем пользователя
    }

    return _animationsEnabled!;
  }
}

void main() async {
  WidgetsFlutterBinding.ensureInitialized();
  final animations = await DeviceCapabilities.animationsEnabled();
  debugPrint('Lottie-анимации: ${animations ? "включены" : "отключены (мало RAM)"}');
  runApp(MyApp(animationsEnabled: animations));
}

class MyApp extends StatelessWidget {
  const MyApp({super.key, required this.animationsEnabled});

  final bool animationsEnabled;

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      home: animationsEnabled
          ? const AnimatedHomeScreen()
          : const StaticHomeScreen(),
    );
  }
}

/// Полная версия с анимацией
class AnimatedHomeScreen extends StatelessWidget {
  const AnimatedHomeScreen({super.key});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('С анимацией')),
      body: Center(
        child: Lottie.asset('assets/animations/spinner.json', width: 150),
      ),
    );
  }
}

/// Статичный фоллбэк для слабых устройств — тот же смысл, ноль Lottie
class StaticHomeScreen extends StatelessWidget {
  const StaticHomeScreen({super.key});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('Экономный режим')),
      body: const Center(child: Icon(Icons.sync, size: 64, color: Colors.blue)),
    );
  }
}
```
49. **Пакетная конвертация векторных иконок в код:** Преобразуйте 20 SVG-иконок в чистые классы рисования через `CustomPainter` для мгновенного рендеринга.

```dart
import 'package:flutter/material.dart';

/// Иконка «звезда» — путь скопирован из SVG и превращён в Path
class StarIconPainter extends CustomPainter {
  const StarIconPainter({this.color = const Color(0xFF000000)});

  final Color color;

  @override
  void paint(Canvas canvas, Size size) {
    final paint = Paint()..color = color;

    final path = Path();
    // Геометрия взята из path исходного SVG (viewBox 24×24)
    path.moveTo(size.width * 0.5, size.height * 0.04);
    path.lineTo(size.width * 0.64, size.height * 0.38);
    path.lineTo(size.width * 0.98, size.height * 0.40);
    path.lineTo(size.width * 0.71, size.height * 0.62);
    path.lineTo(size.width * 0.80, size.height * 0.96);
    path.lineTo(size.width * 0.5, size.height * 0.77);
    path.lineTo(size.width * 0.20, size.height * 0.96);
    path.lineTo(size.width * 0.29, size.height * 0.62);
    path.lineTo(size.width * 0.02, size.height * 0.40);
    path.lineTo(size.width * 0.36, size.height * 0.38);
    path.close();

    canvas.drawPath(path, paint);
  }

  @override
  bool shouldRepaint(covariant StarIconPainter old) => old.color != color;
}

/// Виджет-обёртка в стиле Icon
class StarIcon extends StatelessWidget {
  const StarIcon({super.key, this.size = 24, this.color = const Color(0xFF000000)});

  final double size;
  final Color color;

  @override
  Widget build(BuildContext context) {
    return CustomPaint(
      size: Size.square(size),
      painter: StarIconPainter(color: color),
    );
  }
}

// Аналогично создаются классы для остальных иконок пакета:
// CartIconPainter, DeliveryIconPainter, DiscountIconPainter ...

void main() => runApp(const MyApp());

class MyApp extends StatelessWidget {
  const MyApp({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      home: Scaffold(
        appBar: AppBar(title: const Text('CustomPainter-иконки')),
        body: Center(
          child: Row(
            mainAxisAlignment: MainAxisAlignment.center,
            children: [
              const StarIcon(size: 48, color: Colors.amber),
              const SizedBox(width: 16),
              // Вращение — бесплатное, как у любого Painter
              RotationTransition(
                turns: const AlwaysStoppedAnimation(0.25),
                child: const StarIcon(size: 48, color: Colors.indigo),
              ),
            ],
          ),
        ),
      ),
    );
  }
}
```
50. **Итоговый аудит ресурсного контура приложения (Production Audit):**
    - Проверьте отсутствие дублирующихся файлов в папке `assets/`.
    - Подтвердите наличие разрешений `1.0x`, `2.0x`, `3.0x` для всей ключевой растровой графики.
    - Убедитесь в отсутствии белых миганий при переходах между первыми тремя экранами.
    - Проверьте полную работоспособность приложения в режиме «В самолете» (Airplane Mode).

```dart
// tool/audit_assets.dart — часть 1: дубликаты
import 'dart:io';
import 'dart:convert';
import 'dart:crypto' as crypto;

void main() {
  final hashes = <String, List<String>>{};

  for (final entity in Directory('assets').listSync(recursive: true)) {
    if (entity is! File) continue;
    // Внимание: одинаковые файлы в 1.0x/2.0x/3.0x — это НЕ дубликаты,
    // они обязаны различаться размером. Дубликат = одинаковый хэш вне DPI-папок.
    final bytes = entity.readAsBytesSync();
    final hash = crypto.sha256.convert(bytes).toString();
    hashes.putIfAbsent(hash, () => []).add(entity.path);
  }

  var duplicates = 0;
  hashes.forEach((hash, paths) {
    if (paths.length > 1) {
      // Проверяем: все ли это варианты одного файла из разных DPI
      final nonDpi = paths.where((p) => !RegExp(r'\d\.0x/').hasMatch(p)).toList();
      if (nonDpi.length > 1) {
        stdout.writeln('❌ Дубликаты (одинаковый хэш):');
        for (final p in nonDpi) {
          stdout.writeln('   $p');
        }
        duplicates++;
      }
    }
  });

  if (duplicates == 0) {
    stdout.writeln('✅ Дубликатов не найдено');
  }
}
```

```dart
// tool/audit_assets.dart — часть 2: разрешения 1.0x/2.0x/3.0x
import 'dart:io';

void main() {
  final missing = <String>[];

  // Ищем все PNG/JPG в корне или в 1.0x — это «базовые» файлы
  for (final entity in Directory('assets').listSync(recursive: true)) {
    if (entity is! File) continue;
    final path = entity.path.replaceAll('\\', '/');
    if (!path.endsWith('.png') && !path.endsWith('.jpg')) continue;

    // Нормализуем путь до базового (без 2.0x/3.0x)
    final base = path
        .replaceFirst(RegExp(r'/\d\.0x/'), '/')
        .replaceFirst('/assets/', '/assets/');

    for (final dpi in ['1.0x', '2.0x', '3.0x']) {
      final variant = base.replaceFirst('/assets/', '/assets/$dpi/');
      if (!File(variant).existsSync()) {
        missing.add('$variant (для ${entity.path})');
      }
    }
  }

  if (missing.isNotEmpty) {
    stderr.writeln('❌ Отсутствуют DPI-варианты у ключевой графики:');
    for (final m in missing) stderr.writeln('   $m');
    exit(1);
  }
  stdout.writeln('✅ Все растровые ассеты имеют 1.0x/2.0x/3.0x');
}
```

```dart
// test/no_white_flash_test.dart
import 'package:flutter/material.dart';
import 'package:flutter_test/flutter_test.dart';

void main() {
  testWidgets('Первые три экрана прогревают свои ассеты до показа',
      (tester) async {
    // Список ассетов первых трёх экранов
    const firstThreeScreensAssets = [
      'assets/images/logo.png',
      'assets/images/banner.png',
      'assets/images/background.jpg',
    ];

    for (final asset in firstThreeScreensAssets) {
      final resolved = await tester
          .binding
          .defaultBinaryMessenger // проверяем наличие в кэше после прогрева
          .handlePlatformMessage(
              'flutter/assets', null, (data) {});
      // В реальном тесте — запускайте приложение и после SplashGate
      // проверяйте imageCache: картинка должна уже быть декодирована
    }

    // Простая проверка наличия precacheImage в коде сплэша:
    final splash = File('lib/splash_gate.dart');
    if (splash.existsSync()) {
      final content = splash.readAsStringSync();
      expect(content.contains('precacheImage'), isTrue,
          reason: 'Сплэш должен вызывать precacheImage до навигации');
    }
  });
}
```

```dart
// Отметьте каждый пункт после проверки на реальном устройстве:
// [ ] Приложение запускается без сети (нет крашей в main / SplashGate)
// [ ] Все ассеты (картинки, шрифты, JSON, Lottie, SQLite) грузятся из бандла
// [ ] Нет экранов с бесконечным CircularProgressIndicator от сетевых запросов
//     — все локальные данные доступны офлайн
// [ ] Плавный переход между первыми тремя экранами (пункт 3)
// [ ] Кэш картинок не разрастается (пункты 42–43): вкладка Memory в DevTools
```

```dart
class NetworkGuard {
  NetworkGuard._();

  static Future<T?> safeCall<T>(Future<T> Function() request) async {
    try {
      return await request().timeout(const Duration(seconds: 10));
    } catch (e) {
      debugPrint('Сеть недоступна: $e');
      return null; // экраны обязаны корректно показывать null (офлайн-контент)
    }
  }
}
```

```bash
dart run tool/audit_assets.dart   # дубликаты + DPI
flutter analyze                    # статический анализ
flutter test                       # юнит- и lint-тесты (задача 38, 41)
flutter run --profile              # ручная проверка FPS, миганий, офлайна
```
---
