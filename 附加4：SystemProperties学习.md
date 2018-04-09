##  SystemProperties学习
  
String modelName = android.os.SystemProperties.get("ro.product.custom", "NULL");

首先android.os.SystemProperties对于应用层是不可见的，我们在运行环境中是不能使用android.os.SystemProperties的

获取方法有三种：

### 第一种：java层获取
1、设置值：

void SystemProperties.set(String key, String value)

key对应的有一些特殊命名的属性会有不同的效果

如ro.开头的属性是只读的

persist.开头的属性，即使重启手机，仍然会存在，其值也将写入/data/property

2、获取设置值：

String SystemProperties.get(String key)

String SystemProperties.get(String key, String def)

int SystemProperties.getInt(String key, int def)

long SystemProperties.getLong(String key, long def)

boolean SystemProperties.getBoolean(String key, boolean def)


其中getBoolean这个函数，只要value为

 'n', 'no', '0', 'false' 或者 'off'，那么返回false

 而'y', 'yes', '1', 'true' 或者 'on' ，则返回true。

### 注意
需要注意的是android属性的名称是有一定的格式要求的，如下： 前缀必须用system\core\init\property_service.c中定义的前缀 ，进行系统属性设置的程序也必须有system或root权限

**举例**

如果我们要添加一个property：例如：silvan_liu

路径：system/core/rootdir/int.rc

在on post-fs-data 目录下

 setprop persist.sys.silvan_liu 1//persist.sys 前缀名； 1为初始值

PS:不同前缀名权限不同，这里就不一一说明；还有为什么要加载on post-fs-data目录下，这和int.rc的语法有关

### 第二种：c层获取或是JNI
对应JAVA的两个函数就是property_set， property_get,其实JAVA是通过JNI调用这两个函数的
在adb shell可以通过以下的命名读取和修改
### 第三种：adb命令获取
#getprop  persist.sys.language

#setprop   persist.sys.language  zh