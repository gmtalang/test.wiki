## 1.关于注解bug
* 编译运行出现bug:编码GBK不可映射的字符错误
* 解决：所在模块工程项目下的build.gradle
* //////////////////////////////////////////
* apply plugin: 'java'

* dependencies {
*     compile fileTree(dir: 'libs', include: ['*.jar'])
* }
* tasks.withType(JavaCompile){
*     options.encoding="UTF-8"
* }//解决编码GBK不可以映射字符的问题
* ////////////////////////////////////////////
## 2.Android studio中有个别文件没有在git中无法提交
在版本控制version control标签中会出现没有添加进的文件，然后右键
点击add to vcs中就可以