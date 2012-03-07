# Описание функций Photoshop Export Workflow

## ExportScript

Оболочка сценария экспорта. Каждый сценарий должен передаваться в эту функцию. Настраивает среду и создаёт копию текущего документа. После выполнения необходимых действий закрывает временный документ и восстанавливает среду.

### Вызов

```javascript
ExportScript(function() { /* необходимые операции */ });
```


## smartSharpen

Повышение резкости с помощью фильтра Smart Sharpen.

### Вызов

```javascript
smartSharpen(radius, amount, shadowAmount, highlightAmount, showDialogs)
```

### Параметры	

* `radius`

  Значение параметра Radius фильтра Smart Sharpen (0—64)

* `amount`

  Значение параметра Amount фильтра Smart Sharpen (1—500)

* `shadowAmount`

  Значение параметра Shadow -> Fade Amount фильтра Smart Sharpen (0—100)

* `highlightAmount`

  Значение параметра Highlight -> Fade Amount фильтра Smart Sharpen (0—100)

* `showDialogs=true` (_не обязательный_)

  Показывать ли диалог Smart Sharpen (`true`, `false`)


## sharpenLab

Повышение резкости в канале яркости (цветовая модель LAB).

### Вызов

```javascript
sharpenLab(amount)
```

### Параметры


* `amount`

  Значение параметра Amount фильтра Unsharp Mask (1—500)


## resizeImage

Изменяет размер изображения, вписывая его в заданный прямоугольник или квадрат. Вызывает внутри себя `setScreenResolution`.

### Вызов

```javascript
resizeImage(maxWidth, maxHeight, squareSize)
```

### Параметры	

* `maxWidth`

  Максимальная ширина изображения после изменения размеров.

* `maxHeight`

  Максимальная высота изображения после изменения размеров.

* `squareSize`

  Размер квадрата для квадратных изображений.


## saveAsJpeg

Сохранение изображения в формате JPEG (с сохранением EXIF). Папка для сохраняемого изображения будет создана автоматические, если её нет.

### Вызов

```javascript
saveAsJpeg(fileName, quality)
```

### Параметры	

* `fileName`

  Имя файла.

* `quality`

  Качество (1—12, 1 — наихудшее, 12 — наилучшее).


### Пример

```javascript
// Сохраняем файл в JPEG в папку Web и суффиксом (слово добавляемое в конец имени файла,
// чтобы можно было сохранить в одну папку несколько версий одной фотографии) web. Качество -- 10.
saveAsJpeg(getFilePath("Web", "web"), 10);
```


## saveForWeb

Сохранение изображения в формате JPEG (без сохранения EXIF и прочих метаданных). Папка для сохраняемого изображения будет создана автоматические, если её нет.

### Вызов

```javascript
saveForWeb(fileName, quality, dialogs)
```

### Параметры	

* `fileName`

  Имя файла.

* `quality`

  Качество (1—12, 1 — наихудшее, 12 — наилучшее).

* `dialogs`

  Показывать ли диалог Save for Web (`true`, `false`).


## saveAsTiff

Сохранение изображения в формате TIFF. Папка для сохраняемого изображения будет создана автоматические, если её нет.

### Вызов

```javascript
saveAsTiff(fileName)
```

### Параметры	

* `fileName`

  Имя файла.


## setResolution

Устанавливает разрешение файла.

### Вызов

```javascript
setResolution(resolution)
```

### Параметры	

* `resolution`

  Разрешение (в dpi).
	

## setScreenResolution	

Устанавливает разрешение файла в 72 dpi.

### Вызов

```javascript
setScreenResolution()
```


## setPrintResolution

Устанавливает разрешение файла в 300 dpi.
	
### Вызов

```javascript
setPrintResolution()
```


## convertProfile

Конвертирует документ в заданный цветовой профиль.

### Вызов

```javascript
convertProfile(profileId)
```

### Параметры	

* `profileId="srgb"` (_не обязательный_)

  Профиль (`"adobe"` — Adobe RGB (1998), `"srgb"` — sRGB IEC61966-2.1)

### Примеры

```javascript
// Конвертирование в AdobeRGB
convertProfile("adobe")
```

```javascript
// Конвертирование в sRGB
convertProfile()
```


## addFrame

Вставка рамки.

### Вызов

```javascript
addFrame()
```	

### Параметры конфигурационного файла

```javascript
// Толщина рамки (в пикселях)
outerBorderThickness = 18;

// Цвет рамки (значение HEX)
outerBorderColor = "FFFFFF"

// Тип рамки (full - полная, fake - только снизу)
outerBorderType = "full"

// Толщина тонкой рамки (в пикселях)
innerBorderThickness = 0;

// Цвет тонкой рамки (значение HEX)
innerBorderColor = "000000";
```	

### Результат (full)

![Пример addFrame full](http://sapegin.me/images/projects/pew/pew_full_frame.jpg)

### Результат (fake)

![Пример addFrame fake](http://sapegin.me/images/projects/pew/pew_fake_frame.jpg)


## addFrameSignature

Вставка подписи на толстую рамку.

### Вызов

```javascript
addFrameSignature()
```

### Параметры конфигурационного файла

```javascript
// Отступ сверху от края рамки
frameSignaturePaddingTop = 1;

// Шрифт
frameSignatureFont = "Verdana";

// Размер шрифта (в пунктах)
frameSignatureFontSize = 11.0;

// Сглаживание (AntiAlias.CRISP, AntiAlias.NONE, AntiAlias.SHARP, AntiAlias.SMOOTH, AntiAlias.STRONG)
frameSignatureAA = AntiAlias.SHARP;

// Жирность (true, false)
frameSignatureBold = false;

// Цвет текста (значение HEX)
frameSignatureColor = "999999";
```

### Результат

![Пример addFrameSignature](http://sapegin.me/images/projects/pew/pew_frame_signature.jpg)


## addThinFrame

Вставка тонкой рамки вокруг изображения.

### Вызов

```javascript
addThinFrame()
```	

### Параметры конфигурационного файла

```javascript
// Толщина рамки (в пикселях)
innerBorderThickness = 0;

// Цвет рамки (значение HEX)
innerBorderColor = "000000";
```	

### Результат

![Пример addThinFrame](http://sapegin.me/images/projects/pew/pew_thin_frame.jpg)


## addInSignature

Вставка подписи внутрь изображения. Требует подключения файла `Include/selectSignatureParams.jsx`.

Положение (один из четырёх углов), яркость и прозрачность подписи выбираются через окно параметров:

![Диалог addInSignature](http://sapegin.me/images/projects/pew/pew_in_signature_dialog.jpg)

### Вызов

```javascript
#include "Include/selectSignatureParams.jsx"
// ...
addInSignature()
```

### Параметры конфигурационного файла

```javascript
// Шрифт
inSignatureFont = "Verdana";

// Размер шрифта (в пунктах)
inSignatureFontSize = 11.0;

// Сглаживание (AntiAlias.CRISP, AntiAlias.NONE, AntiAlias.SHARP, AntiAlias.SMOOTH, AntiAlias.STRONG)
inSignatureAA = AntiAlias.SHARP;

// Жирность (true, false)
inSignatureBold = false;

// Цвет текста (значение HEX)
inSignatureColor = "999999";
```	

### Результат

![Пример addInSignature](http://sapegin.me/images/projects/pew/pew_in_signature.jpg)


## getFilePath

Вспомогательная функция. Генерация пути и имени сохраняемого документа.

### Вызов

```javascript
getFilePath(dir, suffix, inSessionDir)
```

### Параметры	

* `dir`

  Путь.

* `suffix=""` (_не обязательный_)

  Суффикс (слово добавляемое в конец имени файла, чтобы отличать одну версию файла от другой).

* `inSessionDir=false` (_не обязательный_)

  Сохранять ли файлы в подпапку папки dir с именем сессии (имя папки, в которой находится исходная фотография) (`true`, `false`)


## getXmpField

Возвращает значение поля XMP.

### Вызов

```javascript
getXmpField(tag)
```

### Параметры	

* `tag`
  Имя тега.

### Пример

```javascript
// Получение поля IPTC/Location, которое почему-то нельзя получить стандартными средствами
getXmpField("Iptc4xmpCore:Location")
```
