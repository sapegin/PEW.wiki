## ExportScript

Script runner. Should be used to wrap your own code. Creates a temporarily document duplicate, runs your script and closes duplicate.

### Usage

```javascript
ExportScript(function() { /* your code */ });
```


## smartSharpen

Sharpens image using Smart Sharpen filter.

### Usage

```javascript
smartSharpen(radius, amount, shadowAmount, highlightAmount, showDialogs)
```

### Parameters

* `radius`

  Smart Sharpen Radius (0—64)

* `amount`

  Smart Sharpen Amount (1—500)

* `shadowAmount`

  Smart Sharpen Shadow Fade Amount фильтра (0—100)

* `highlightAmount`

  Smart Sharpen Highlight Fade Amount фильтра (0—100)

* `showDialogs` (_optional_, `true` by default)

  Display Smart Sharpen window? (`true` or `false`)


## sharpenLab

Sharpens image in lighthess chanel (LAB) using Unsharp Mask filter.

### Usage

```javascript
sharpenLab(amount)
```

### Parameters


* `amount`

  Unsharp Mask Amount (1—500)


## resizeImage

Resizes image. Fills it into rectangle of specified size.

### Usage

```javascript
resizeImage(maxWidth, maxHeight, squareSize)
```

### Parameters

* `maxWidth`

  Maximum image width.

* `maxHeight`

  Maximum image height.

* `squareSize`

  Maximum square length.


## saveAsJpeg

Saves image as JPEG (preserves EXIF).


### Usage

```javascript
saveAsJpeg(fileName, quality)
```

### Parameters

* `fileName`

  File name

* `quality`

  Quality (1—12, 1 — worst, 12 — best).


### Example

```javascript
// Save file as <outDir>/Web/<filename>_web.jpg with quality of 10.
saveAsJpeg(getFilePath("Web", "web"), 10);
```


## saveForWeb

Saves image as JPEG (removes EXIF).


### Usage

```javascript
saveForWeb(fileName, quality, dialogs)
```

### Parameters

* `fileName`

  File name.

* `quality`

  Quality (1—12, 1 — worst, 12 — best).

* `dialogs`

  Display Save for Web window? (`true` or `false`).


## saveAsTiff

Saves image as TIFF.

### Usage

```javascript
saveAsTiff(fileName)
```

### Parameters

* `fileName`

  File name.


## setResolution

Sets file resolution (in dpi).

### Usage

```javascript
setResolution(resolution)
```

### Parameters

* `resolution`

  Resolution (dpi).
	

## setScreenResolution	

Sets file resolution to 72 dpi.

### Usage

```javascript
setScreenResolution()
```


## setPrintResolution

Sets file resolution to 300 dpi.
	
### Usage

```javascript
setPrintResolution()
```


## convertProfile

Converts file to specified color profile.

### Usage

```javascript
convertProfile(profileId)
```

### Parameters

* `profileId` (_optional_, `"srgb"` by default)

  Profile (`"adobe"` — Adobe RGB (1998), `"srgb"` — sRGB IEC61966-2.1)

### Examples

```javascript
// Convert to AdobeRGB
convertProfile("adobe")
```

```javascript
// Convert to sRGB
convertProfile()
```


## addFrame

Adds frame.

### Usage

```javascript
addFrame()
```	

### Used config file parameters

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

![](http://sapegin.me/images/projects/pew/pew_full_frame.jpg)

### Результат (fake)

![](http://sapegin.me/images/projects/pew/pew_fake_frame.jpg)


## addFrameSignature

Adds signature to frame.

### Usage

```javascript
addFrameSignature()
```

### Used config file parameters

```javascript
// Padding from frame top
frameSignaturePaddingTop = 1;

// Font
frameSignatureFont = "Verdana";

// Font size (pt)
frameSignatureFontSize = 11.0;

// Anti-aliasing (AntiAlias.CRISP, AntiAlias.NONE, AntiAlias.SHARP, AntiAlias.SMOOTH, AntiAlias.STRONG)
frameSignatureAA = AntiAlias.SHARP;

// Bold? (true|false)
frameSignatureBold = false;

// Color (HEX value)
frameSignatureColor = "999999";
```

### Result

![addFrameSignature Example](http://sapegin.me/images/projects/pew/pew_frame_signature.jpg)


## addThinFrame

Adds thin frame.

### Usage

```javascript
addThinFrame()
```	

### Used config file parameters

```javascript
// Frame size (px)
innerBorderThickness = 0;

// Frame color (HEX value)
innerBorderColor = "000000";
```	

### Result

![addThinFrame Example](http://sapegin.me/images/projects/pew/pew_thin_frame.jpg)


## addInSignature

Adds signature to image. Requires `Include/selectSignatureParams.jsx` file (see example below).

You can choose position and brightness of the signature.

![addInSignature Window](http://sapegin.ru/images/projects/pew/pew_in_signature_dialog.png)

### Usage

```javascript
#include "Include/selectSignatureParams.jsx"
// ...
addInSignature()
```

### Used config file parameters

```javascript
// Font
inSignatureFont = "Verdana";

// Font size (pt)
inSignatureFontSize = 11.0;

// Anti-aliasing (AntiAlias.CRISP, AntiAlias.NONE, AntiAlias.SHARP, AntiAlias.SMOOTH, AntiAlias.STRONG)
inSignatureAA = AntiAlias.SHARP;

// Bold? (true|false)
inSignatureBold = false;

// Color (HEX value)
inSignatureColor = "999999";
```	

### Result

![addInSignature Example](http://sapegin.me/images/projects/pew/pew_in_signature.jpg)


## getFilePath

Generates path to saved image.

### Usage

```javascript
getFilePath(dir, suffix, inSessionDir)
```

### Parameters

* `dir`

  Path.

* `suffix` (_optional_, none by default)

  Suffix (e. g. `filename_<suffix>.jpg`).

* `inSessionDir` (_optional_, `false` by default)

  Save file in session directory (`<outDir>/Web/<session>/<filename>.jpg`)? Session folder has the same name as folder with original file.


## getXmpField

Returns XMP field value.

### Usage

```javascript
getXmpField(tag)
```

### Parameters

* `tag`
  Tag name.

### Example

```javascript
// Returns IPTC/Location value
getXmpField("Iptc4xmpCore:Location")
```