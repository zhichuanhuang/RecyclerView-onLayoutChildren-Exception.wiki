最近出现一个很诡异的RecyclerView的异常：
Added View has RecyclerView as parent but view is not a real child. Unfiltered index:0
查找源码发现报异常的地方是在RecyclerView的addViewInt：
````private void addViewInt(View child, int index, boolean disappearing) {````
            ````RecyclerView.ViewHolder holder = RecyclerView.getChildViewHolderInt(child);````
            ````if (!disappearing && !holder.isRemoved()) {````
                ````this.mRecyclerView.mViewInfoStore.removeFromDisappearedInLayout(holder);````
            ````} else {````
                ````this.mRecyclerView.mViewInfoStore.addToDisappearedInLayout(holder);````
            ````}````
            ````RecyclerView.LayoutParams lp = (RecyclerView.LayoutParams)child.getLayoutParams();````
            ````if (!holder.wasReturnedFromScrap() && !holder.isScrap()) {````
                ````if (child.getParent() == this.mRecyclerView) {````
                    ````int currentIndex = this.mChildHelper.indexOfChild(child);````
                    ````if (index == -1) {````
                        ````index = this.mChildHelper.getChildCount();````
                    ````}````

                    ````if (currentIndex == -1) {````
                        ````throw new IllegalStateException("Added View has RecyclerView as parent but view is not a real child. Unfiltered index:" + this.mRecyclerView.indexOfChild(child) + this.mRecyclerView.exceptionLabel());````
                    ````}````

                    ````if (currentIndex != index) {````
                        ````this.mRecyclerView.mLayout.moveView(currentIndex, index);````
                    ````}````
                ````} else {````
                    ````this.mChildHelper.addView(child, index, false);````
                    ````lp.mInsetsDirty = true;````
                    ````if (this.mSmoothScroller != null && this.mSmoothScroller.isRunning()) {````
                        ````this.mSmoothScroller.onChildAttachedToWindow(child);````
                    ````}````
                ````}````
            ````} else {````
                ````if (holder.isScrap()) {````
                    ````holder.unScrap();````
                ````} else {````
                    ````holder.clearReturnedFromScrapFlag();````
                ````}````

                ````this.mChildHelper.attachViewToParent(child, index, child.getLayoutParams(), false);````
            ````}````

            ````if (lp.mPendingInvalidate) {````
                ````holder.itemView.invalidate();````
                ````lp.mPendingInvalidate = false;````
            ````}````

        ````}````
是ChildHelper.indexOfChild(child)获取子View的索引位置出现-1；
网上说了很多，有些说是动画引起的，但是发现异常信息里边index都是为0的，所以这个不太可能是RecyclerView的Item做动画引起。
这个crash产生的直接原因很简单，就是持有的childview的父view已经是RecyclerView了，换句话说这个View已经在RecyclerView上，并且这个View的mChildHelper.indexOfChild(child)==-1。 
mChildHelper.indexOfChild这个方法干了什么呢？看下面代码，首先会找到这个View在RecyclerView中的index，如果没找到直接返回-1；如果有这个View，再去mBuket中寻找，如果发现这个View是个隐藏View，则返回-1. Buket中记录了隐藏的View的index，什么View需要被隐藏呢？
`int indexOfChild(View child) {`
        `int index = this.mCallback.indexOfChild(child);`
        `if (index == -1) {`
            `return -1;`
        `} else {`
            `return this.mBucket.get(index) ? -1 : index - this.mBucket.countOnesBefore(index);`
        `}`
    `}`
继续追查发现0的位置要么是下拉刷新，要么是加载更多，因为下拉刷新和加载更多也是RecyclerView的一个Item添加进去的。
发现代码里边有可能把加载更多的控件隐藏，同时又没及时调用notifyDataSetChanged。

虽然感觉问题找到了，也不能百分百确定，所以解决方案如下：
1、不隐藏RecyclerView的控件，如果隐藏，要及时调用notifyDataSetChanged；
2、继承LinearLayoutManager，在继承的onLayoutChildren方法里边对super.onLayoutChildren(recycler, state);添加try...catch，
然后加个打点监控一下。

后续：
加了打点监控上线灰度之后，没有发现相关异常，也没发现相关异常打点上报。看来问题确实搞定了。