## [English Document](https://github.com/yinfuyuan/php-enum/wiki)

# PHP 枚举

PHPEnum是为PHP开发人员准备的枚举类库。其想法来源于 [Java枚举](https://docs.oracle.com/javase/8/docs/api/java/lang/Enum.html) 并利用PHP的特性巧妙的实现单值枚举和多值枚举。PHPEnum与Laravel集成非常方便。

## 版本

#### [Version-3.x TODO](https://github.com/yinfuyuan/php-enum/wiki/Version-3.x-CN)

依赖 PHP version 8.*

从 Version-3.0 起在 Version-1.3 的基础上独立出一个新的分支 [3.x](https://github.com/yinfuyuan/php-enum/projects/3)

此版本支持PHP8 会引入强类型约束增强枚举的安全性 新功能会在此版本上进行开发

#### [Version-2.x TODO](https://github.com/yinfuyuan/php-enum/wiki/Version-2.x-CN)

依赖 PHP version 7.*

从 Version-2.0 起在 Version-1.3 的基础上独立出一个新的分支 [2.x](https://github.com/yinfuyuan/php-enum/projects/2) 以保持对 PHP version 7.* 的支持

此版本使用PHP7的语法，部分新功能会在此版本上进行开发

#### [Version-1.x](https://github.com/yinfuyuan/php-enum/wiki/Version-1.x-CN)

依赖 PHP version 5.6+

从 Version-1.3 开始从主分支上独立出一个分支 [1.x](https://github.com/yinfuyuan/php-enum/projects/1) 以保持对 PHP version 5.6+ 的支持

从 Version-1.3 开始在 Version-1.2 的基础上进行了重构，真正在PHP version 5.6 环境上开发的

实现的功能大体没变，增加了枚举类的封闭性和安全性，增强了列表枚举的实现，也对大量的方法进行重新命名

#### [Version-1.2](https://github.com/yinfuyuan/php-enum/wiki/Version-1.2-CN) 

依赖 PHP version 5.6+

这个版本比较特殊，由于是在 PHP version 7.0 上开发的，导致有少部分语法是 PHP version 7.0 的，在 PHP version 5.6 并不能运行。
这个版本不在维护，并会在未来的计划中废弃，请尽快升级到 Version-1.3 及以上版本。
在这个版本中，列表枚举功能并不完善，这也是 [数组枚举](https://github.com/yinfuyuan/php-enum/blob/master/src/ArrayEnum.php) 产生的原因

## 枚举类

PHPEnum包含三个核心枚举类，分别为：

- [基础枚举](https://github.com/yinfuyuan/php-enum/blob/master/src/Enum.php) - [测试用例](https://github.com/yinfuyuan/php-enum/blob/master/tests/EnumTest.php) 这是一个单值枚举类，也是一个基础类，枚举类都会集成此类
- [列表枚举](https://github.com/yinfuyuan/php-enum/blob/master/src/ListEnum.php) - [测试用例](https://github.com/yinfuyuan/php-enum/blob/master/tests/ListEnumTest.php) 这是一个基于单值枚举类实现的多值枚举类，可以定义任意数量的属性
- [数组枚举](https://github.com/yinfuyuan/php-enum/blob/master/src/ArrayEnum.php) - [测试用例](https://github.com/yinfuyuan/php-enum/blob/master/tests/ArrayEnumTest.php) 这是一个基于多值枚举实现的两值枚举类，也是列表枚举的快速实现，内置了key和value两个属性

这里所说的单值和多值的值是指属性值，其实枚举本身没有单值和多值之分，但在PHP的枚举实现中，大多是没有属性这个概念的，所以在这里进行了区分。
