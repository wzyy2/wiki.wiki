# 在linaro-alip-jessie下使用qt

因为jessie下qt是5.31的版本，这个版本没有一些需要的模组，所以需要升级到5.61。  
因为debian目前的testing上qt是5.61版本，所以可以直接用testing上的包  

在/etc/apt/sources.list里加入testing仓库  
`deb     http://ftp.de.debian.org/debian/    testing main contrib non-free`  
`deb-src http://ftp.de.debian.org/debian/    testing main contrib non-free`  
`deb     http://security.debian.org/         testing/updates  main contrib non-free`  

在/etc/apt/preferences.d/linaro-default-pins.pref里加入优先级设置  
`Package: *`  
`Pin: release a=jessie`  
`Pin-Priority: 400`  

`Package: *`  
`Pin: release a=testing`  
`Pin-Priority: 200`  

更新和安装必要的软件包  
`apt-get update`  

`apt-get -y -t testing install  \`  
`qt5-default \`  
`qtmultimedia5-dev \`  
`libqt5quick5 \`  
`qtdeclarative5-dev \`  
`qml-module-qt-labs-folderlistmodel \`  
`qtbase5-private-dev \`  
`qtdeclarative5-private-dev \`  
`qml-module-qtquick2 \`  
`qml-module-qtquick-window2 \`  
`libqt5quickwidgets5 \`  
`libqt5quicktest5 \`  
`libqt5quickparticles5 \`  
`libqt5multimediaquick-p5 \`  
`libqt5gstreamerquick-1.0-0 \`  
`qml-module-qtquick-controls \`  
`qml-module-qtquick-dialogs \`  
`qml-module-qtquick-extras \`  
`qml-module-qt-labs-settings \`  
`qtmultimedia5-examples`  

需要其他的qt包的话可以先在debian源里找一找有没有 用-t testing选项安装上  
如果要用到的模块在源里没有的话，比如qtwebengine，就需要下载qt-everywhere-opensource-src-5.6.1源码包  

进入需要的模块目录下  
`qmake`  
`make`  
`make install`  