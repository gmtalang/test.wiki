1. 1. 横竖屏切换activity的生命周期
1. 1. a切换到b的生命周期onPause oncreate onstart onresum onstop
1. 1. 1.standard
1. 1. 2.singleTop:生命周期 onNewIntent()---onRestart---onStart---onResume  防止多次点击登陆和注册页面；推送notification打开activity
1. 1. 3.singleTask:主页mainactivity中可以用;第三方的分享页面可以设置singletask，往往跟affinity结合使用
1. 1. 4.singInstance:系统内唯一的实例