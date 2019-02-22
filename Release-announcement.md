## Maintainance Links ##
* [x] [Snapcraft Forums](https://forum.snapcraft.io/t/the-unofficial-snap-packaging-for-gallery-dl/10098)
* [ ] [PTT #Linux](http://term.ptt.cc)
* [ ] [Ubuntu Forums](https://ubuntuforums.org)
* [x] [Ubuntu 正體中文社團](https://www.facebook.com/groups/ubuntu.zh.hant/permalink/2482368038485170/)
* [ ] [Ubuntu 正體中文站](https://www.ubuntu-tw.org)

## English ##
After a few days of development and testing, I am thrilled to announce that the unofficial packaging work of gallery-dl has finally reached its end.

<https://snapcraft.io/gallery-dl>

gallery-dl is a command-line program to download image-galleries and -collections from several image hosting sites developed by Mike Fährmann et. al., it can download from a broad range of [supported sites](https://github.com/mikf/gallery-dl/blob/master/docs/supportedsites.rst) including but not limited to Imgur, Pixiv and many, many others.

The main motivation of snapping `gallery-dl` is that I want to use it, but it is currently not available in the Debian software archive and requires installing from PyPI which may contaminate the python environment in my system.  This snap supports most (if not all) features of gallery-dl including but not limited to the automatic conversion of Pixiv Ugoira clips to WebM and OAuth authentication to supporting sites.

We are now getting in touch with the upstream to transfer the snap into their control, [stay tuned for more updates](https://github.com/mikf/gallery-dl/issues/169)!

### How to Install ###
([Don't have snapd installed?](https://snapcraft.io/docs/core/install))

#### In a Terminal ####
    # Install the snap #
    sudo snap install gallery-dl
    
    # Connect the snap to optional security confinement interfaces #
    ## For downloading the files to `/media` and `/mnt` ##
    sudo snap connect gallery-dl:removable-media
    
    # Launch the application #
    gallery-dl
    snap run gallery-dl # If you have another existing gallery-dl installation

#### The Graphical Way ####
[![Get it from the Snap Store](https://snapcraft.io/static/images/badges/en/snap-store-black.svg)](https://snapcraft.io/gallery-dl)

### Related Links ###
* Packaging recipe source code  
  <https://github.com/Lin-Buo-Ren/gallery-dl-snap>
* Upstream project  
  <https://github.com/mikf/gallery-dl>

### Support ###
Please refer our project's issue tracker  
<https://github.com/Lin-Buo-Ren/gallery-dl-snap/issues>

or create a new topic under the `snap` category in the Snapcraft Forums  
<https://forum.snapcraft.io>

### Join Snapcrafters ###
<https://forum.snapcraft.io/t/join-snapcrafters/1325>

## Taiwanese Chinese ##
經過數天的開發與測試，我很高興地宣佈 gallery-dl 的非官方Snap軟體包的打包工作已經告一段落。

<https://snapcraft.io/gallery-dl>

gallery-dl是一個由 Mike Fährmann 等人所開發的一個可自數個圖片託管網站中下載圖片藝廊或集合的命令列界面程式，它能夠自包含但不限於 Imgur、Pixiv等等非常大範圍的[支援網站](https://github.com/mikf/gallery-dl/blob/master/docs/supportedsites.rst)進行圖片下載。

打包 gallery-dl 的主要動機是我要用到這個軟體，但是它目前並沒有在 Debian 軟體庫中提供，而自 PyPI 安裝有可能會弄髒我的系統的 Python 環境。這個 Snap 軟體包支援大多數（如果不是全部的話）gallery-dl的功能包含但不限於 Pixiv Ugoira 動圖的 WebM 自動轉換以及相容網站的 OAuth 身份驗證。

我們目前正在讓這份成果貢獻至 gallery-dl 上游，敬請[一同關注](https://github.com/mikf/gallery-dl/issues/169)！

### 如何安裝 ###
([還沒有安裝 Snapd 嗎？](https://snapcraft.io/docs/core/install))

#### 於終端機 ####
    # 安裝 Snap 軟體 #
    sudo snap install gallery-dl
    
    # 將 Snap 軟體連接自選用的權限限縮界面 #
    ## 如果你要下載檔案至 `/media` 或 `/mnt` ##
    sudo snap connect gallery-dl:removable-media
    
    # 啟動軟體 #
    gallery-dl --help
    snap run gallery-dl --help # 如果你有其他 gallery-dl 的安裝的話

#### 於桌面環境 ####
[於 Snap 軟體商店安裝軟體](https://snapcraft.io/gallery-dl)

### 相關連結 ###
* 打包食譜來源碼  
  <https://github.com/Lin-Buo-Ren/gallery-dl-snap>
* 上游專案  
  <https://github.com/mikf/gallery-dl>

### 支援 ###
請參閱本專案的議題追蹤系統  
<https://github.com/Lin-Buo-Ren/gallery-dl-snap/issues>

或是到 Snapcraft 論壇的 snap 主題類別中建檔新主題  
<https://forum.snapcraft.io>

### 成為 Snapcrafters 的一份子 ###
<https://forum.snapcraft.io/t/join-snapcrafters/1325>
