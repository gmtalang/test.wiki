* 方法2：
*     找到路径C:\Users\admin\.gradle\wrapper\dists，在此文件夹下有一个gradle版本文件夹，打开后是一个名字很长的文件夹，
* 例如我的C:\Users\admin\.gradle\wrapper\dists\gradle-2.4-all\6r4uqcc6ovnq6ac6s0txzcpc0   然后下载对应版本的gradle，将下载的压缩包直接放进名字很长的文件夹中即可，不需要解压

* 方法3：
*  
* 需要在android studio 中配置gradle的代理，当然是用goagent了。
* 打开setting->gradle->Gradle VM Options：
* -Dhttp.proxyHost=127.0.0.1 -Dhttp.proxyPort=8087
* 设置生成功后，重启androidstudio ，速度会非常快。
* 方法4：
* 1）进入刚安装的Android Studio目录下的bin目录。找到idea.properties文件，用文本编辑器打开。
* 2）在idea.properties文件末尾添加一行： disable.android.first.run=true ，然后保存文件。
* 3）关闭Android Studio后重新启动，便可进入界面。