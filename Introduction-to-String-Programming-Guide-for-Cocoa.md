# Introduction to String Programming Guide for Cocoa
# (Cocoa字符串编程指南 简介）
Cocoa字符串编程指南将介绍如何创建、搜索、拼接和绘制字符串。它还将介绍character set（字符集）和scanner。character set能从一组字符中找到你需要的字符串，而scanner能够将数字转换成字符串，也能将字符串转换为相应数字。

## 谁应该阅读这份文档
如果在编程时需要直接使用string（字符串）、character set（字符集），你应该阅读本文档。

## 本文档的组织结构
此文档包含以下文章：
* [Strings](https://github.com/binism/String-Programming-Guide/wiki/Strings#strings)
介绍了cocoa中string（字符串）对象的特性。
* [Creating and Converting String Objects](https://github.com/binism/String-Programming-Guide/wiki/Creating-and-Converting-String-Objects)
介绍了支持多种字符编码的类*NSString* 和它的子类 *NSMutableString*如何创建string对象并将string对象的内容在各编码间相互转换。
* [Formatting String Objects](https://github.com/binism/String-Programming-Guide/wiki/Formatting-String-Objects)
介绍了如何去格式化*NSString*对象。
* [String Format Specifiers](https://github.com/binism/String-Programming-Guide/wiki/String-Format-Specifiers)
介绍了类*NSString*所支持的字符串格式化输出（*printf*）的标识符。
* [Reading Strings From and Writing Strings To Files and URLs](https://github.com/binism/String-Programming-Guide/wiki/Reading-Strings-From-and-Writing-Strings-To-Files-and-URLs#reading-strings-from-and-writing-strings-to-files-and-urls)
介绍了如何从文件和URL（统一资源定位器）中读取字符串、将字符串写入文件和URL（统一资源定位器）中。
* [Searching, Comparing, and Sorting Strings](https://github.com/binism/String-Programming-Guide/wiki/Searching,-Comparing,-and-Sorting-Strings)介绍了在字符串中查找字符和子串和比较两个字符串的方法。
* [Words, Paragraphs, and Line Breaks](https://github.com/binism/String-Programming-Guide/wiki/Words,-Paragraphs,-and-Line-Breaks)
介绍了单词、段落、行的定义方式。
* [Characters and Grapheme Clusters](https://github.com/binism/String-Programming-Guide/wiki/Characters-and-Grapheme-Clusters)
介绍了如何把字符串分解为用户实际感知和使用的字符最小单元。

> 注：在多数情况下，*NSString*和Unicode string的最小字符单元不是单独的一个字母，而是包含多个字母的子串。见：[Unicode](https://en.wikipedia.org/wiki/Unicode)

* [Character Sets ](https://github.com/binism/String-Programming-Guide/wiki/Character-Sets)
介绍了如何使用character set（字符集）对象和如何使用*NSCharacterSet*的方法去创建标准的或自定义的character set（字符集）。
* [Scanners](https://github.com/binism/String-Programming-Guide/wiki/Scanners)
介绍了*NSScanner*对象，它能将一个*NSString*的对象的字符解释转换为数字或字符串的值。
* [String Representations of File Paths](https://github.com/binism/String-Programming-Guide/wiki/String-Representations-of-File-Paths)
介绍了*NSString*类中可以将字符串当作文件系统路径的方法。
* [Drawing Strings](https://github.com/binism/String-Programming-Guide/wiki/Drawing-Strings)
介绍了在*NSView*对象中，*NSString*类直接绘制字符串的方法。

## 参见
获取更多的信息，请参见以下文档：
* [Attributed String Programming Guide ](https://developer.apple.com/library/ios/documentation/Cocoa/Conceptual/AttributedStrings/AttributedStrings.html#//apple_ref/doc/uid/10000036i)
是与*String Programming Guide for Cocoa*（Cocoa字符串编程）关系最近的一篇文档。它提供了*NSAttributedString*对象的信息，如与子串或单个字符相关的字体、间距等属性的管理、设置。
* [Data Formatting Guide](https://developer.apple.com/library/ios/documentation/Cocoa/Conceptual/DataFormatting/DataFormatting.html#//apple_ref/doc/uid/10000029i)
描述了如何使用对象创建、翻译、确认文本从而使数据格式化。
* [Internationalization and Localization Guide](https://developer.apple.com/library/ios/documentation/MacOSX/Conceptual/BPInternational/Introduction/Introduction.html#//apple_ref/doc/uid/10000171i)
提供了本地化项目工程中字符串的相关信息，包括字符串格式化的参数信息。
* [String Programming Guide for Core Foundation](https://developer.apple.com/library/ios/documentation/CoreFoundation/Conceptual/CFStrings/introCFStrings.html#//apple_ref/doc/uid/10000131i)
在Core Foundation框架中讨论了不透明的类型*CFSring*与*NSString*类的无缝对接。


