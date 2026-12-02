---
title: "试用 JpLens -学习日语的免费App（from Github）"
date: 2026-12-01
categories: [Japanese]
tags: [JpLens, Python, 背单词]
---

## 📌 环境准备

### 1. Github Jplens v0.5.0 仓库地址

```
https://github.com/charlie-1206/jplens/releases
```
- 直接使用桌面版可执行文件，可以下载：[Google Drive：jplens 下載資料夾]({https://drive.google.com/drive/folders/1jgPH6PXwAONz-EZF_ROnKzYLi_-DjPYu?usp=sharing})

- 想要修改 Source 下载地址：[Source code v0.5.0 (zip)]({https://github.com/charlie-1206/jplens/archive/refs/tags/v0.5.0.zip})

- 想在手机上使用，可直接下载 APK ，但是新增单词的功能不如桌面版好用。[charlie-learning-V.apk]({https://github.com/charlie-1206/jplens/releases/download/v0.5.0/charlie-learning-V.apk})

### 2. 构建Conda的单独环境

- 在 VSCode 中打开解压后的 Source 文件夹，在 Terminal 中使用 conda 命令新建 jplens 环境，并加载安装相关包。因为没有GPU，还需要安装pytorch的cpy版。另外，日文竖版文字的识别要用到manga-ocr，也需要安装。
    ```
    conda create -n jplens python=3.11 -y
    conda activate jplens
    pip install -r requirements.txt
    pip install torch --index-url https://download.pytorch.org/whl/cpu
    pip install manga-ocr
    ```

- 打包生成可执行程序
    ```
    ① 先安装： pip install pyinstaller
    ② 再下载模型和日语词典（从桌面版执行程序的解压包里复制 data/model 、 data/dict.sqlite ）
    ③ Terminal中执行 python packaging/build.py --no-cuda
    等待执行完打包后，在 dist\jplens 文件夹下生成了 jplens.exe 。
    ```
    ![alt text](/assets/images/JplensAppTrail/image.png)

### 3. 修改测验UI
- 测验的日文题干单词没有显示假名，所以修改quiz_ui.py 的 _build_question 和 show_question 。
  ![alt text](/assets/images/JplensAppTrail/image-2.png)
  ![alt text](/assets/images/JplensAppTrail/image-3.png)


### 4. 增加简体中文的界面语言选项
- 语言设置是在 jplens/i18n.py 和 jplens/i18n_en.json 里面写了代码，再写一个临时的python代码(make_zh_cn.py)，由程序仿写一个 i18n_zh_cn.json 。
  ```python
    import json
    from pathlib import Path

    jplens_dir = Path("jplens")
    en_data = json.loads((jplens_dir / "i18n_en.json").read_text(encoding="utf-8"))

    # 若当前环境安装了 opencc 或 zhconv，优先用它们做繁转简；否则走内置映射
    zh_cn_map = {}
    try:
        import opencc

        converter = opencc.OpenCC("t2s")
        for k in en_data:
            zh_cn_map[k] = converter.convert(k)
    except ImportError:
        try:
            import zhconv

            for k in en_data:
                zh_cn_map[k] = zhconv.convert(k, "zh-cn")
        except ImportError:
            # 兜底：若两者都没装，先原样填入，之后再用编辑器/脚本替换
            for k in en_data:
                zh_cn_map[k] = k

    (jplens_dir / "i18n_zh_cn.json").write_text(
        json.dumps(zh_cn_map, ensure_ascii=False, indent=1),
        encoding="utf-8",
    )

    i18n_code = '''"""介面語言（Config.ui_lang）：選單、按鈕、提示、訊息的文字。

    程式裡給使用者看的中文都包成 t("中文")：中文原文就是查表的鍵，英文介面時查 i18n_en.json（{中文: 英文}），
    簡體中文介面時查 i18n_zh_cn.json（{繁體中文: 簡體中文}），查不到就顯示原文。
    有變數的寫成 t("已複製「{word}」", word=w)：先查表再填變數（英文的語序可能不同）。
    日誌、例外的內部訊息不翻。

    語言在 import 時從 config.json 讀一次（模組層級的常數，例如選取模式的名稱，在 import 時就呼叫 t()），
    所以改了介面語言要重開程式才生效。對照表的維護：tools/i18n_check.py。
    """

    import json
    from pathlib import Path

    EN_PATH = Path(__file__).with_name("i18n_en.json")
    ZH_CN_PATH = Path(__file__).with_name("i18n_zh_cn.json")
    UI_LANGS = {"zh-TW": "繁體中文", "zh-CN": "简体中文", "en": "English"}


    def _load_lang() -> str:
        """config.json 的 ui_lang；環境變數 JPLENS_UI_LANG 優先（測試、截圖用）。"""
        import os
        from .config import Config
        if os.environ.get("JPLENS_UI_LANG") in UI_LANGS:
            return os.environ["JPLENS_UI_LANG"]
        try:
            lang = Config.load().ui_lang
        except Exception:  # noqa: BLE001（設定檔壞掉：Config.load 本身會用預設值，這裡只是保險）
            lang = "zh-TW"
        return lang if lang in UI_LANGS else "zh-TW"


    _lang = _load_lang()
    _table: dict[str, str] = {}
    if _lang == "en":
        try:
            _table = json.loads(EN_PATH.read_text(encoding="utf-8"))
        except (OSError, ValueError):
            _table = {}
    elif _lang == "zh-CN":
        try:
            _table = json.loads(ZH_CN_PATH.read_text(encoding="utf-8"))
        except (OSError, ValueError):
            _table = {}


    def ui_lang() -> str:
        return _lang


    def english() -> bool:
        return _lang == "en"


    def simplified_chinese() -> bool:
        return _lang == "zh-CN"


    def t(text: str, /, **kw) -> str:
        """介面文字：非繁體介面時換成對應語言（沒翻到就用原文）；kw 是要填進 {名稱} 的變數（可以叫 text，所以 text 只能用位置傳）。"""
        s = _table.get(text) or text
        return s.format(**kw) if kw else s


    def mark(*texts: str) -> tuple[str, ...]:
        """列出從資料來、顯示時才 t(變數) 的值（詞性、級數名稱），讓 tools/i18n_check.py collect 收進要翻的字串。原樣回傳。"""
        return texts
    '''

    (jplens_dir / "i18n.py").write_text(i18n_code, encoding="utf-8")
    print("Done:", len(zh_cn_map), "entries written.")
  ```

- 安装必要的包： pip install opencc zhconv ，再执行： python .\make_zh_cn.py ，程序自动生成 jplens/i18n_zh_cn.json 。
  
- 修改 settings_ui.py ，以及 config.py 追加简体中文选项：
  ![alt text](/assets/images/JplensAppTrail/image-1.png)
  ![alt text](/assets/images/JplensAppTrail/image-4.png)

- 重新打包生成 jplens.exe (需要将 i18n_en.json 也打包进去)
  ![alt text](/assets/images/JplensAppTrail/image-5.png)  

## 💻 试用成果
### 1. 桌面端
- 点开 D:\Project\JplensApp\jplens-0.5.0\dist\jplens\jplens.exe 后，右击桌面右下角的【字】图标会弹窗出来，默认【反白模式】。

  ![alt text](/assets/images/JplensAppTrail/image-7.png)

- 找一张日语学习笔记照片，按住Alt+鼠标右滑选择句子，自动会弹出查询界面。👍
  ![alt text](/assets/images/JplensAppTrail/image-6.png)

- 再选一个单词，自动弹出查询结果，挺顺畅。👍
  ![alt text](/assets/images/JplensAppTrail/image-8.png)

- 查了若干单词后，导出来的文件格式如下：
  ![alt text](/assets/images/JplensAppTrail/image-9.png)

### 2. 网页端
- 用 Gemini 自动生成了一个单词本+测验+导入功能的网页前端：[前端网页](/assets/files/JplensAppTrail/jplens_mobile.html) 。
- 先导入桌面版导出来的单词本，然后在【挑战】功能里面，选择合适的范围开始测验。
![alt text](/assets/images/JplensAppTrail/image-10.png)
![alt text](/assets/images/JplensAppTrail/image-11.png)
- 做完测验还可以对错题进行巩固。
![alt text](/assets/images/JplensAppTrail/image-12.png)

## 📄 总结
1. 从下载源码搭建环境，直到整个编译完成后上手试用，过程非常丝滑，必须给原Github主点赞👍上星⭐。
2. 唯一想提一点的是，原Github主没有提供手机版 APK 的源码，就还是下载了，然后让 Gemini 仿作了一份前端 Html 界面，放到手机的浏览器收藏夹里面，再设一个手机桌面快捷方式，感觉完全够用了。