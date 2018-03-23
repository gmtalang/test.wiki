简单来说，MD5算法是固定的，比如同一个数字它的加密结果是固定的，并且它理论上是不可逆的。(不过，现在已经可以被破解了，更多信息请自行上网搜索) https://blog.csdn.net/briblue/article/details/52984551

MD5常见用途

登陆密码保护时将密码进行MD5加密再上传到数据库，可以防止被密码被劫持破解。如密码是123456，如果明文上传，被人获取后能轻易盗取账号，如果用md5加密后，它变成”49ba59abbe56e057”,这样即使被劫持，也难以将这串字符反译成123456
检验文件完整性 网络传输文件时，受到网络环境的影响，有时会发生文件传输不完整的现象。这个时候常见的方法就是用md5校验码。如果两个文件的md5一样，那么文件就下载完整了，如果不一样说明下载不完成。
Android平台上MD5代码编写

加密字符串

在Android编写MD加密代码示例如下：

public static String md5(String content) {
        byte[] hash;
        try {
            hash = MessageDigest.getInstance("MD5").digest(content.getBytes("UTF-8"));
        } catch (NoSuchAlgorithmException e) {
            throw new RuntimeException("NoSuchAlgorithmException",e);
        } catch (UnsupportedEncodingException e) {
            throw new RuntimeException("UnsupportedEncodingException", e);
        }

        StringBuilder hex = new StringBuilder(hash.length * 2);
        for (byte b : hash) {
            if ((b & 0xFF) < 0x10){
                hex.append("0");
            }
            hex.append(Integer.toHexString(b & 0xFF));
        }
        return hex.toString();
    }

代码很简单，通过MessageDigest.getInstance("MD5")得到一个MessageDigest对象，这个类是Java自带的一个加密类。然后通过调用.digest(byte[])得到了加密后的字节数组。 
得到加密后的字节数组后，我们通常要把它们转换成16进制式的字符串。 
值得注意的是，在16进制中数字的正确表达应该是0x0f这种。一个数字如果超过了15就要进位，超过255就会溢出。比如十进制中17用16进制表示就是0x11。所以加密后的字节数组中，每个byte构成一个16进制的数，而这个16进制数需要两个char来表示。高位在前，低位在后。比如：

//byte[] result = byte[]{13,14,25,09}
//result[0]为0x0d,result[2]为0x19

所以很容易得到网上的转换十进制到十六进制的方法：

private static String convertByteArrayToHex(byte[] byteArray){
        // 首先初始化一个字符数组，用来存放每个16进制字符
        char[] hexDigits = {'0','1','2','3','4','5','6','7','8','9', 'A','B','C','D','E','F' };

        // new一个字符数组，这个就是用来组成结果字符串的（解释一下：一个byte是八位二进制，也就是2位十六进制字符（2的8次方等于16的2次方））
        char[] resultCharArray =new char[byteArray.length * 2];

        // 遍历字节数组，通过位运算（位运算效率高），转换成字符放到字符数组中去
        int index = 0;
        for (byte b : byteArray) {
            resultCharArray[index++] = hexDigits[b>>> 4 & 0xf];
            resultCharArray[index++] = hexDigits[b& 0xf];
        }

        // 字符数组组合成字符串返回
        return new String(resultCharArray);
    }

当然，本文的例子中转换16进制的效果与上面也是一样的

StringBuilder hex = new StringBuilder(hash.length * 2);
        for (byte b : hash) {
            if ((b & 0xFF) < 0x10){
            //避免出现0x5这样的数字，应该是0x05
                hex.append("0");
            }
            hex.append(Integer.toHexString(b & 0xFF));
        }
        return hex.toString();
 
字符串加密

加密文件

我之前在项目开发中为了验证文件下载的完整性，想到了用md5去校验。思路还是将文件转换成byte数组，然后再进行Md5转码。可有时候，Android应用直接就崩掉了，原因是内存溢出。想想也是，如果一个文件太大了，比如512M，那么用byte数组来表示文件肯定就不合适。直接读到内存肯定崩掉。于是我想到在java中读取文件可以用流的形式，那么md5中有没有类似的流处理呢？答案是肯定的，这个类就是DigestInputStream.示例代码如下：

public static String md5ForFile(File file){
        int buffersize = 1024;
        FileInputStream fis = null;
        DigestInputStream dis = null;

        try {
            //创建MD5转换器和文件流
            MessageDigest messageDigest =MessageDigest.getInstance("MD5");
            fis = new FileInputStream(file);
            dis = new DigestInputStream(fis,messageDigest);

            byte[] buffer = new byte[buffersize];
            //DigestInputStream实际上在流处理文件时就在内部就进行了一定的处理
            while (dis.read(buffer) > 0);

            //通过DigestInputStream对象得到一个最终的MessageDigest对象。
            messageDigest = dis.getMessageDigest();

            // 通过messageDigest拿到结果，也是字节数组，包含16个元素
            byte[] array = messageDigest.digest();
            // 同样，把字节数组转换成字符串
            StringBuilder hex = new StringBuilder(array.length * 2);
            for (byte b : array) {
                if ((b & 0xFF) < 0x10){
                    hex.append("0");
                }
                hex.append(Integer.toHexString(b & 0xFF));
            }
            return hex.toString();
        } catch (FileNotFoundException e) {
            e.printStackTrace();
        } catch (NoSuchAlgorithmException e) {
            e.printStackTrace();
        } catch (IOException e) {
            e.printStackTrace();
        }

        return null;
    }

但有点需要注意的是，md5加密文件可能要耗时很久，所以在Android平台上开发最好是异步进行。我demo例子加密了一个188M大小的视频大概用了2秒。 
 
