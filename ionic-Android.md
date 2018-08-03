1、安装android studio 
下载对应版本JDK（安装带有SDK的android studio）
2、安装ionic cordova 
npm install -g ionic cordova
3、创建APP
ionic start myApp tabs
3、打包
在android studio中打包

其他命令
icon和splash
原始图标尺寸及位置：1024×1024px and located at resources/icon.png
原始启动页面尺寸及位置：2732×2732px and located at resources/splash.png
以下命令可以根据原始图标和启动页面自动生成不同尺寸以适应不同机型的图标和启动页面：
ionic cordova resources 
ionic cordova resources ios
ionic cordova resources android