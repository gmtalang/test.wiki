* 1.质量压缩
*   通过降低图片透明度和饱和度，但是bitmap的大小不变
* 2、尺寸压缩
*   通过缩放像素的个数，降低图片的大小
* 3、采样率压缩
*  通过降低像素的个数，降低图片的大小

* ----------------------------------------------
* 保证图片不变形
* 设置ImageView的时候，用backgroud会变形，用src不会变形
* 变形：
*     image2.setBackground(getResources().getDrawable(R.drawable.blackk));//变形
*     image2.setBackgroundResource(R.drawable.blackk);//变形
*     image2.setBackgroundDrawable(getResources().getDrawable(R.drawable.blackk));////变形
* 不变形：
*     image2.setImageDrawable(getResources().getDrawable(R.drawable.blackk)); //不会变形
*     String path=Environment.getExternalStorageDirectory()+File.separator+"test1.jpg";
*     Bitmap bm = BitmapFactory.decodeFile(path); 
*     image2.setImageBitmap(bm);//不会变形
*     image2.setImageResource(R.drawable.blackk);//不会变形
              