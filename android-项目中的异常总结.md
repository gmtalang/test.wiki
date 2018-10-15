### * 1.ActivityNotFindException 找不到activity
* 1)混淆和拆分不当
* 2）url没有包含http
* 3）没有指定浏览器html
### * 2.不能启动BroadcastReceiver
* 1）intent.setFlags(intent.FLAG_ACTIVITY_NEW_TASK)启动activity  （service启动activity同）
* 2) ClassLoader概念
*  Parcelbale(badParcelableException)：classA.class.getClassLoader()
