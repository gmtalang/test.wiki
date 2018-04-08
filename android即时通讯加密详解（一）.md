参考http://www.52im.net/thread-216-1-1.html
**密码学的三大作用：加密（ Encryption）、认证（Authentication），鉴定（Identification） 。**

* 加密：防止坏人获取你的数据。 
* 认证：防止坏人修改了你的数据而你却并没有发现。 
* 鉴权：防止坏人假冒你的身份。

**Android SDK提供的API**

* Android SDK使用的API和JAVA提供的基本相似，由以下部分组成：

* Java Cryptography Architecture：JCA，java加密体系结构；
* Java Cryptography Extension：JCE，Java加密扩展包)；
* Java Secure Sockets Extension：JSSE，Java安全套接字扩展包；
* Java Authentication and Authentication Service：JAAS，Java 鉴别与安全服务。
* JCA提供基本的加密框架，如证书、数字签名、消息摘要和密钥对产生器
* JCE扩展了JCA，提供了各种加密算法、摘要算法、密钥管理等功能
* JSSE提供了SSL（基于安全套接层）的加密功能，使用HTTPS加密传输使用
* JAAS 提供了在Java平台上进行用户身份鉴别的功能。

**1.Base54**
* Base64编码算法是一种用64个字符（ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz0123456789+/）来表示任意二进制数据的方法。在计算机网络发展的早期，由于“历史原因”，电子邮件不支持非ASCII码字符，如果要传送的电子邮件带有非ASCII码字符（诸如中文）或者图片，用户收到的电子邮件将会是一堆乱码，因此发明了Base64编码算法。至于为何会乱码？请大家自行Google。在加解密算法中，原始的数据和加密后的数据一般也是二进制数据，为了不传输出错，方便保存或者调试代码，一般需要对加密后的数据进行base64编码。 

* Android提供了Base64编码的工具类android.util.Base64，可以直接使用，不用自己去实现base64编码的算法了。
**消息认证码（mac）**
* 防止别人伪造数据，提供一个消息认证码，认证码是一个带有密钥的hash函数，也就是说认证码还有密钥和hash
* 消息发送者使用MAC算法计算出消息的MAC值，追加到消息后面一起发送给接收者。接收者收到消息后，用相同的MAC算法计算接收到消息MAC值，并与接收到的MAC值对比是否一样
**几条原则**
* - 1、不要自己设计加密算法和协议，使用业界标准的算法。 
* - 2、对称加密算法不要使用ECB模式，不建议使用DES算法。 
* - 3、要选择合适长度的密钥。 
* - 4、要确保随机数生成器的种子具有足够的信息熵。 
* - 5、不要使用没有消息认证的加密算法加密消息，无法防重放。 
* - 6、当多个字符串拼接后做hash，要非常当心。 
* - 7、当给算法加yan盐取值时不要太短，不要重复。 
* - 8、使用初始化向量时IV时，IV为常量的CBC，CFB，GCM等和ECB一样可以重放，即采用上一个消息的最后一块密文作为下一个消息的IV，是不安全的。 
* - 9、密钥应遵循的原则 ：
* （1）密钥不能为常量，应随机，定期更换，如果加密数据时使用的密钥为常量，则相同明文加密会得到相同的密文，很难防止字典攻击。
* （2）开发同学要防范密钥硬编码的毛病。