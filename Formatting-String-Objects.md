# Formatting String Objects
# 格式化字符串对象
这篇文章将阐述如何使用格式化的字符创建字符串对象、如何在格式化字符串中使用非ASCII编码字符以及开发者在使用*NSLog*或*NSLogv*时会常犯的一个错误。
## （字符串）格式化基础
*NSString*使用的字符串格式化语法与其他字符格式化对象的语法相似。它支持**ANSI C**函数```printf()```的加上```%@```表示任何对应的对象的定义方式（见[ String Format Specifiers](https://developer.apple.com/library/ios/documentation/Cocoa/Conceptual/Strings/Articles/formatSpecifiers.html#//apple_ref/doc/uid/TP40004265-SW1)和[ IEEE printf specification](http://www.opengroup.org/onlinepubs/009695399/functions/printf.html)。如果这个对象回应了``` descriptionWithLocale:```消息（message），*NSString*发送这样一条消息(message)去重新检索文本的表现形式。否则，它将发送```description```消息（message）。*Localizing String Resources*描述了如何使用本地化字符串，以及如何重新排列可变参数。

在格式化字符中，一个‘%’代表着一个值的占位符，‘%’后的字母决定了这个值的（期望）类型和格式信息。如：“%d house”代表着将会有一个整形值来取代‘%d’。*NSString*支持**ANSI C**函数```printf()```的加上```%@```表示任何对应的对象的定义方式。如果这个对象回应了```descriptionWithLocale:```消息（message），*NSString*发送这样一条消息(message)去重新检索文本的表现形式。否则，它将发送```description```消息（message）。

值的格式化，受用户当前使用环境（*NSDictionary*对象，数字、日期和其他值的指定格式）影响。日期等多种格式。NSString的只使用语言环境的定义小数点分隔符（由指定键*NSDecimalSeparator*给出）。如果您使用不指定区域的方法，该字符串假定默认语言环境。

可以使用*NSString*的[```stringWithFormat```](https://developer.apple.com/library/ios/documentation/Cocoa/Reference/Foundation/Classes/NSString_Class/index.html#//apple_ref/occ/clm/NSString/stringWithFormat:)及其他相似地方法来创建字符串并指定输出格式（*printf-style*)标识符和参数列表，就像在[Creating and Converting String Objects](https://github.com/binism/String-Programming-Guide/wiki/Creating-and-Converting-String-Objects)中描述的那样。下面的例子说明如何使用各种格式标识符和参数来创建字符串。
```Objective-c
NSString *string1 = [NSString stringWithFormat:@"A string: %@, a float: %1.2f",
                                               @"string", 31415.9265];
// string1 is "A string: string, a float: 31415.93"
 
NSNumber *number = @1234;
NSDictionary *dictionary = @{@"date": [NSDate date]};
NSString *baseString = @"Base string.";
NSString *string2 = [baseString stringByAppendingFormat:
        @" A number: %@, a dictionary: %@", number, dictionary];
// string2 is "Base string. A number: 1234, a dictionary: {date = 2005-10-17 09:02:01 -0700; }"
```

## 字符串和非ASCII字符
在字符串中，你可以使用```stringWithFormat:```或```stringWithUTF8String:```的方法来include非ASCII字符（包括Unicode字符）
```Objective-c
NSString *s = [NSString stringWithFormat:@"Long %C dash", 0x2014];
```

既然```\xe2\x80\x94``` 是 ```0x2014```的3字节UTF-8码，你也可以这样：

```Objective-c
NSString *s = [NSString stringWithUTF8String:"Long \xe2\x80\x94   dash"];
```

## NSLog和NSLogv
多效用的```NSLog()```函数和```NSLogv```函数利用*NSString*字符格式化服务来记录error信息。请注意，当你这样做时，在指定函数参数上要小心。一个常见的错误就是，指定一个包含格式化字符的字符串，就像下面例子中所展示的：
```Objective-c
NSString *string = @"A contrived string %@";
NSLog(string);
// The application will probably crash here due to signal 10 (SIGBUS)
```
更好（安全）的做法是用一个格式化字符来输出另一个字符串，如下面例子中展示的：
```Objective-c
NSString *string = @"A contrived string %@";
NSLog(@"%@", string);
// Output: A contrived string %@
```