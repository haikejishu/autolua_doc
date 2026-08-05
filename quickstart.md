# AutoLua 快速入门

[← 返回 README](README.md)

一句话：**在 Lua 里直接调用 Java 和 Android API，不用写 Java、不用编译 APK。**

## 核心思路：桥接，不封装

别的工具给你封装什么你才能用什么；AutoLua 把完整 Lua 运行时搬上 Android，再把全部 Android API 桥接给你。

> 你能用 Java 做什么，就能用 Lua 做什么。

## 一、自动化

模拟点击、找图找色、截图、管理应用。走 **Root 模式**

启动时引入 ScriptApi，把函数注入全局命名空间：

```lua
require("ScriptApi").Install2Global()
```

### 触控

```lua
Tap(540, 2200)                    -- 单击
Swipe(100, 800, 100, 400, 500)    -- 滑动：起点 → 终点，时长 ms
Touch(540, 2200, 2000)            -- 长按 2 秒

-- 多点触控
TouchDown(540, 2200, 0)           -- 触点 0 按下
TouchMove(600, 2300, 0, 100)      -- 触点 0 移动
TouchUp(0)                        -- 触点 0 抬起

KeyPress("BACK")                  -- 按键
InputText("Hello AutoLua")        -- 输入文字
```

### 图色

```lua
-- 单点比色
if CmpColor(540, 2200, "FF0000", 0.95) then
    Tap(540, 2200)
end

-- 区域找色，返回匹配坐标
local ret, x, y = FindColor(0, 0, 1080, 2400, "FF0000", 0, 0.95)
if ret >= 0 then Tap(x, y) end

-- 多点找色（主色 + 偏移点数组）
local x, y = FindMultiColor(0, 0, 1080, 2400, "FF0000",
    "10|20|00FF00,-5|30|0000FF", 0, 0.9)
```

### 截图 & 应用管理

```lua
SnapShot("/sdcard/screen.png")                  -- 全屏截图
Capture(100, 100, 500, 500, "/sdcard/crop.png") -- 区域截图

RunApp("com.android.settings")  -- 启动应用（以系统设置为例）
KillApp("com.android.settings") -- 强制停止
```

屏幕缩放一行 `SetScreenScale` 搞定，横屏自动转换坐标；`KeepCapture` 缓存截图避免重复开销。

## 二、Android 应用开发

不写 Java、不拖控件，直接用 Lua 构建界面、调用系统能力。

### 直接调 Java API

```lua
Intent   = luajava.bindClass("android.content.Intent")     -- 系统分享、跳转
File     = luajava.bindClass("java.io.File")               -- 文件操作
Bitmap   = luajava.bindClass("android.graphics.Bitmap")    -- 图片处理
Settings = luajava.bindClass("android.provider.Settings")  -- 系统设置
```

完整的 Lua 特性——闭包、协程、元表、多返回值——全部可用。需要什么，直接 import 什么。

### HTML UI（原生 + WebView 混合开发）

界面直接用 HTML/CSS/JS 写，Lua 与网页双向调用。**简单工具 UI 直接 HTML 更省事。**

```lua
-- Lua 侧：加载本地网页
activity.loadWebView("ui.html")

-- 网页里的 JS 可以调用这个 Lua 函数
function login(jsonStr)
    local data = cjson.decode(jsonStr)
    -- 处理登录...
    return cjson.encode({ success = true })
end
```

```html
<!-- 网页侧：调用 Lua 函数 -->
<script>
  var ret = autolua.callLuaFunction('login', JSON.stringify({ username: 'admin', password: '123456' }));
  autolua.log(ret);
</script>
```

### 代码画 UI

```lua
layout = luajava.newInstance("android.widget.LinearLayout", activity)
layout.setOrientation(1)          -- 1 = VERTICAL

btn = luajava.newInstance("android.widget.Button", activity)
btn.setText("点击我")

listener = luajava.createProxy("android.view.View$OnClickListener", {
    onClick = function(v)
        Toast.makeText(activity, "Hello", 0).show()
    end
})
btn.setOnClickListener(listener)

layout.addView(btn)
activity.setContentView(layout)
```

不是拖控件、不是选模板，代码写什么就是什么。需要原生控件或对性能敏感时再用。

**工程支持**：`.alp` 压缩工程（创建 / 导入 / 导出 / 分享）。

## 开始

1. 下载 APK：[https://www.autolua.top/](https://www.autolua.top/)
2. 新建工程 → 写脚本 → 跑
