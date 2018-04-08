## 一、状态的保存onSaveInstanceState(Bundle outState)

主要工作：

1、保存当前应用窗口的视图层次
 outState.putBundle(WINDOW_HIERARCHY_TAG,mWindows.saveHierarchyState());

 2、如果当前界面有Fragment，就保存Fragment的状态
 Parcelable p = mFragments.saveAllState();
if(p != null){
	outState.putParcelable(FRAGMENT_TAG,p);
}

3、将outState分发到应用程序生命周期监控器的回调中
 getApplication().dispatchActivitySaveInstanceState(this,outState);



onSaveInstanceState是在Activity正在停止的时候被调用，在onStop方法之前被调用。

Activity停止的调用场景：

1、启动新的Activity,Activity完全被覆盖不可见

2、回退按钮回退应用程序

3、主动结束Activity（调用finish方法）

4、长期没有使用，设备黑屏

那种情况会调用onSaveInstanceState呢？

1.启动新的Activity，Activity完全被覆盖不可见

2.长期没有使用，设备黑屏

针对1的特殊情况：

启动新的Activity，Activity完全被覆盖不可见才会调用onSaveInstanceState()

例外情况：

如果新启动的Activity被定义为Dialog风格，启动DialogActivity,并且没有完全覆盖Activity，那么当前Activity只是处于暂停状态，并没有处于停止状态。但是同样调用了Activity的onSaveInstanceState()方法

## 二、状态的恢复  onRestoreInstanceState()
调用onRestoreInstanceState()的条件：
1、系统非正常结束，mFinish为false

2、执行了onSaveInstanceState方法进行保存

两种情况下才会执行恢复：

1、一个Activity处于后台，当内存较低时需要杀死当前内存，以保证前台的Activity有足够的内存

2、当前设备的配置发生了变化



