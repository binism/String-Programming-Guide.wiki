# Character Sets
# 字符集
一个```NSCharacterSet```对象代表了一组Unicode字符。```NSString```和```NSScanner```对象使用```NSCharaterSet```对象来把字符集中起来以供搜索操作，所以它们可以在搜索操作中找到任意的一个特定字符集合。

## 字符集基础
一个字符集对象代表了一组Unicode字符。字符集是由一个类簇（class cluster）的实例表示的。这个（类）簇有两个public类，```NSCharacterSet```和```NSMutableCharacterSet```，分别为不可变字符集与可变字符集定义了可编程接口。一个不可变字符集，被定义后不能修改。一个可变字符集能在被定义后修改。

字符集对象不执行任何任务。它只是保存一组字符值来限制对字符串的操作。```NSString```和```NSScaner```类定义了一些方法，这些方法将```NSCharacterSet```对象当作参数来寻找任意的几个字符。例如，这个代码片段用来寻找```myString```中第一个大写字母的位置。
```Objective-c
NSString *myString = @"some text in an NSString...";
NSCharacterSet *characterSet = [NSCharacterSet uppercaseLetterCharacterSet];
NSRange letterRange = [myString rangeOfCharacterFromSet:characterSet];
```
在这段代码执行后，```letterRange.location```等于第一次以大写形式出现的字母“N”在“NSString”中的下标。如果字符串的第一个字母为大写字母“S“，```letterRange.location```的值为0。

## 创建字符集

类```NSCharacter```定义的类方法返回常用的字符集，如字母（大写或小写）、十进制数、
空格等。这些“标准”的字符集是始终不变的，即时通过给```NSCharaterSet```发送消息的方式来创建。更多关于标准字符集的信息，请参见[Standard Character Sets and Unicode Definitions](https://developer.apple.com/library/ios/documentation/Cocoa/Conceptual/Strings/Articles/CharacterSets.html#//apple_ref/doc/uid/20000153-74241)。

使用Unicode码位定义传统的字符集，使用和下面相似的代码片段（它将创建一个字符集，包括换和行分隔符）：

```Objective-c
UniChar chars[] = {0x000C, 0x2028};
NSString *string = [[NSString alloc] initWithCharacters:chars
                            length:sizeof(chars) / sizeof(UniChar)];
NSCharacterSet *characterSet = [NSCharacterSet characterSetWithCharactersInString:string];
```

## 性能注意事项
因为字符集经常是性能关键型代码处理的一部分，你应该意识到，它们各个方面的使用都可能会影响你的应用程序的性能。可变字符集的操作代价通常比不可变字符集操作的代价高得多。它们会消耗更多的内存并且转换的代价是十分昂贵的（经常会遍历整个字符串）。正因如此，你应该遵守以下规则：
* 尽可能少的创建可变字符集
* 缓存（cache）字符集（在一个全局的字典里），而不是不断的重新创建它们。
* 当需要一个创建后不会被更该的字符串时，把不可变字符集副本当作最后使用的字符集，并且处理正在使用的可变字符集。另外，像[Creating a character set file](https://developer.apple.com/library/ios/documentation/Cocoa/Conceptual/Strings/Articles/CharacterSets.html#//apple_ref/doc/uid/20000146-SW3)中描述的那样创建字符集文件，并将它存储在应用的main bundle中。
* 同样，避免归档（archiving）字符串对象；把它们存储在字符集文件中。归档（archiving）可能导致一个字符集在归档中拥有多个副本，造成硬盘空间的浪费和内存副本的分离的归档读取开销。

## 创建一个字符集文件
如果您的程序平凡使用常用字符集（custom character set），你应该在一个资源文件中保存和加载它的定义，而不是每次都在你使用字符串时，都单独地为它们创建一个字符集（对象）。你可以通过获取一个字符集的位图表示来保存这个字符（一个NSData对象），并将它保存至文件中：
```Objective-c
NSData *charSetRep = [finalCharacterSet bitmapRepresentation];
NSURL *dataURL = <#URL for character set#>;
NSError *error;
BOOL result = [charSetRep writeToURL:dataURL options:NSDataWritingAtomic error:&error];
```
按照惯例，字符集的文件名 ​​使用扩展.bitmap。如果你打算让其他人使用你的字符集文件，你应该遵循这个惯例。要读取一个字符集文件.bitmap扩展，只需使用```characterSetWithContentsOfFile：``` 方法。

## 标准字符集和Unicode的定义
标准字符集，例如由```letterCharacterSet```返回的，是Unicode标准中正式定义的一种规范的、广阔的类别形式，比如大小写字母、组合标记等等。标准字符集的正式定义大多数情况下是在给定的一个或多个标准中定义的类别之中。例如，```lowercaseLetterCharacterSet```返回的字符集包括规范类小写字母的所有字符，```letterCharacterSet```返回的字符集包括在所有的字母（letter）类的字符。

需要注意的是，类别定义本身也会随着Unicode标准的更新而变化。你可以从以下网址下载下载类别成员关系文件：[http://www.unicode.org/](http://www.unicode.org/)。


