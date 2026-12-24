HSV Color Picker
======================

[![openupm](https://img.shields.io/npm/v/com.judahperez.hsvcolorpicker?label=openupm&registry_uri=https://package.openupm.com)](https://openupm.com/packages/com.judahperez.hsvcolorpicker/)

HSV color picker using Unity UI. [Unity Forum Thread](https://forum.unity.com/threads/color-picker.267043/)

## Versions
Unity 2020.3 LTS

## Install

### UPM

Follow the instructions on OpenUpm
https://openupm.com/packages/com.judahperez.hsvcolorpicker/
```json
{
    "scopedRegistries": [
        {
            "name": "package.openupm.com",
            "url": "https://package.openupm.com",
            "scopes": [
                "com.judahperez"
            ]
        }
    ],
    "dependencies": {
        "com.judahperez.hsvcolorpicker": "3.3.0"
    }
}
```

### Unity Package

<https://github.com/judah4/HSV-Color-Picker-Unity/releases>

![alt tag](https://i.imgur.com/Fn2T6Nu.png)
Should be really easy to use. Just add the prefab to the canvas, hook up an event, and it's good to go.
```csharp

using HSVPicker;
using UnityEngine;

public class SomeClass : MonoBehavior
{

	public Renderer renderer;
	public ColorPicker picker;
     
	// Use this for initialization
	void Start ()
	{
		picker.onValueChanged.AddListener(color =>
		{
			renderer.material.color = color;
		});
		renderer.material.color = picker.CurrentColor;
	}
 
	// Update is called once per frame
	void Update () {
 
	}
	...


  ```

if you want to assign your own color first, just do this call and it sets the slider and picker to the proper selection.

```csharp
    Color color = Color.green;
    picker.CurrentColor = color;
```

![resizable panels](https://raw.githubusercontent.com/judah4/HSV-Color-Picker-Unity/master/Docs/MoreFeatures.PNG)

Can be toggled and sized as needed in settings.

# Setup Settings

![settings inspector](https://raw.githubusercontent.com/judah4/HSV-Color-Picker-Unity/master/Docs/SetupSettings.PNG)

On the color picker setup section.

Show Rgb: Show RGB sliders.

Show Hsv: Show HSV sliders.

Show Alpha: Show the alpha slider.

Show Color Box: Show the larger color selection box and color column.

Show Color Slider Toggle: Show the button to toggle the HSV and RGB sliders.

Show Header: Options to show the top header with color preview and hex code.
* Hide: Hide the top header.  
* Show Color: Show only the color preview in the header.  
* Show Color Code: Show only the color code in the header.  
* Show All: Show the entire top header.  

## Color Presets
The prefabs starts with 4 colors in the color presets. This can be updated in the Setup section of the picker prefab.  
Set the Preset Colors Id for different shared list between color pickers.


## Fork 版本更新记录

### 2026-12-24

- 更新前 [`ff03c104d56b617a3d120f91e5fcbbf258989588`](https://github.com/judah4/HSV-Color-Picker-Unity/commit/ff03c104d56b617a3d120f91e5fcbbf258989588)
- 验证节点 [`e71f3837ea4ead26bce4a88ad4d703593a9027d0`](https://github.com/judah4/HSV-Color-Picker-Unity/commit/e71f3837ea4ead26bce4a88ad4d703593a9027d0)
- 上游 `master` [`ff03c104d56b617a3d120f91e5fcbbf258989588`](https://github.com/judah4/HSV-Color-Picker-Unity/commit/ff03c104d56b617a3d120f91e5fcbbf258989588)

使用官方 `upm` 分支，包名为 `com.judahperez.hsvcolorpicker`，版本 3.2.1。旧包名为 `judah4.hsvcolorpickerunity`。请先安装 TextMeshPro，包清单未声明此依赖。使用 Unity 2022.3 和 TextMeshPro 3.0.7 编译了运行时代码，未进行编辑器交互测试。

安装地址为 `https://github.com/AboutUnityUI/HSV-Color-Picker-Unity.git#upm`。
