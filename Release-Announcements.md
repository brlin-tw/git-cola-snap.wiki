## Maintainence Links ##
* [Ubuntu 正體中文社團]()
* [PTT #Linux]()
* [Ubuntu Forums]()
* [Snapcraft Forums]()
* [Ubuntu 正體中文站]()

## English ##
After weeks of development and testing, I am thrilled to announce that the packaging work of the Git Cola has finally reached its end.

<https://snapcraft.io/git-cola>

Git Cola is a graphical Git frontend developed by David Aguilar et. al., it provides easy access with core to advanced Git functionalities like staging, committing and history visualization to partial staging, interactive rebasing and integration with external Git applications like Git Large File System and Git Annex.

Git Cola is actively maintained and constantly improving with daily to weekly frequency, and with its dependency on Python Qt binding makes it a viable target to be packaged as a snap that delivers a up-to-date and predictable experience to the users.  This snap packaging ships (most, if not) all of Git Cola's optional dependencies so it can also be used in Snap's confined environment.

We are currently in the process of making this work upstream, which should happen shortly in the future.

### How to Install ###
```
# Install Snap
sudo snap install git-cola

# Connect the Snap to Optional Interfaces
## gpg-keys: For signing commits and tags
sudo snap connect git-cola:gpg-keys

## removable-media: For accessing Git repositories under `/media/*` and `/run/media/*`
sudo snap connect git-cola:removable-media

## ssh-keys: For remote operation via SSH protocol
sudo snap connect git-cola:ssh-keys
```

### Related Links ###
* Packaging recipe source code  
  https://github.com/Lin-Buo-Ren/git-cola-snap
* Upstream project  
  https://github.com/git-cola/git-cola

### Support ###
Please refer our project's issue tracker  
https://github.com/Lin-Buo-Ren/git-cola-snap/issues

or create a new topic under `snap` category in the Snapcraft Forums  
https://forum.snapcraft.io

### Join Snapcrafters ###
https://forum.snapcraft.io/t/join-snapcrafters/1325

<!--
## Taiwanese Chinese ##
#成果發表 經過數週的開發與測試，我很高興地宣佈Git Cola的非官方Snap軟體包的打包工作已經告一段落。

https://snapcraft.io/git-cola

Guvcview為一套由Paulo Assis所開發的USB影像類別(USB Video Class(UVC))相容攝影機的觀看軟體，除支援各種相容Webcam的拍照、錄影等基本功能外還是少數支援Logitech產品UVC動態控制項(UVC Dynamic controls)的應用軟體。

不過Ubuntu軟體庫提供的Guvcview常常會有一些會造成程式崩潰的軟體缺陷（汗），這是這次打包的主要動機之一（更容易安裝上游釋出的較新版本軟體）。目前我們在 stable 與 beta 頻道上提供了目前上游最新釋出版本(2.0.5)與最新開發中版本(2.0.5-8-g9248669)兩種選擇，並且提供了 Intel x86/AMD64/armhf 與 ARM64 處理器架構的建構版本，供一般桌面使用者與嵌入式系統產品使用者使用。

雖然目前尚無進展，但是我們正在嘗試將打包成果轉移給上游，這樣就可以最大程度確保功能凍結GNU+Linux系統散佈版的使用者隨時都能夠存取最新版本的上游軟體。

### 如何安裝 ###
```
sudo snap install guvcview-brlin
# 連結必要權限
sudo snap connect guvcview-brlin:hardware-observe
sudo snap connect guvcview-brlin:camera
# 選用（如果你要存取可移除式儲存裝置的話）
sudo snap connect guvcview-brlin:removable-media
```

### 相關連結 ###
* 打包食譜來源碼  
  https://github.com/Lin-Buo-Ren/guvcview-snap
* 上游專案  
  https://sourceforge.net/projects/guvcview

### 支援 ###
請參閱本專案的議題追蹤系統  
https://github.com/Lin-Buo-Ren/guvcview-snap/issues

或是到 Snapcraft 論壇的 snap 主題類別中建檔新主題  
https://forum.snapcraft.io

### 成為 Snapcrafters 的一份子 ###
https://forum.snapcraft.io/t/join-snapcrafters/1325
-->