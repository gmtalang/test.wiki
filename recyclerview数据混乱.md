**【解决方法】**

* 首先，在绑定adapter给RecycleView之前，设定adapter的stableIds为true。

* adapter.setHasStableIds(true);
* recyclerView.setAdapter(adapter);

* 其次，在adapter中，需要重写getItemId方法。

* @Override
* public long getItemId(int position) {
*     return position;
* }
* 之后重新运行app，发现问题完美解决了。
* 更多RecyclerView的问题，可参阅如下文章。