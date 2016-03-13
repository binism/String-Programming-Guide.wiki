# Creating and Converting String Objects
# 创建和转换字符串对象
*NSString*类和它的子类*NSMutableString*围绕着它们支持的各种字符编码，提供了多种方式来创建字符串对象（string object）。虽然字符串对象（string object）内容通常以[Unicode](https://en.wikipedia.org/wiki/Unicode)字符形式呈现，这些类依然可以将他们的内容转换为其他编码或从其他编码转换到Unicode编码，这些编码包括7位的ASCII，ISO Latin 1，EUC和 Shift-JIS。[```availableStringEncodings```](https://developer.apple.com/library/ios/documentation/Cocoa/Reference/Foundation/Classes/NSString_Class/index.html#//apple_ref/occ/clm/NSString/availableStringEncodings)类函数返回所支持的编码。当C string和字符对象（string object）需要相互转换时，你可以明确地指定编码的格式，或者使用默认的C string编码（编码格式因程序平台而异，可通过```defaultCStringEncoding```类函数返回值查看）。
## 创建字符串
最简单的创建源代码字符串对象（string object）的方法是使用 **Objective-C**的@"..."构造方法：
```Objective-C
NSString *temp = @"Contrafibularity";
```
注意：如果经常使用这种方法创建字符常量，你应该使用[UTF-8](https://en.wikipedia.org/wiki/UTF-8)字符。对于当地文本，你可以直接插入实际的Unicode数据到字符串中，如：
```Objective-C
NSString *hello = @"こんにちは";
```
也可以将非书写字元（控制字元,如：*\u*,*\U*）插入字符串。
**Objective-C**的字符常量在编译时刻被创建并在程序执行过程中存活（不会被释放）。对相同内容的字符常量，编译器分配的内存地址是完全相同的，不会额外分配内存。你可以直接向一个字符常量和其他字符常量发送[message](https://developer.apple.com/library/ios/documentation/Cocoa/Conceptual/ProgrammingWithObjectiveC/WorkingwithObjects/WorkingwithObjects.html)，如：
```Objective-C
BOOL same = [@"comparison" isEqualToString:myString];
```
## 从**C string**数据中创建*NSString*
你可以用[```initWithCString:encoding:```](https://developer.apple.com/library/ios/documentation/Cocoa/Reference/Foundation/Classes/NSString_Class/index.html#//apple_ref/occ/instm/NSString/initWithCString:encoding:)来从*c string*创建一个*NSString*的对象。你必须正确地指明*c string*的编码方式。```initWithData:encoding:```允许你将一个*NSData*对象储存的字符数据转换为一个*NSString*对象。
```Objective-C
char *utf8String = /* Assume this exists. */ ;
NSString *stringFromUTFString = [[NSString alloc] initWithUTF8String:utf8String];
 
char *macOSRomanEncodedString = /* assume this exists */ ;
NSString *stringFromMORString =
            [[NSString alloc] initWithCString:macOSRomanEncodedString
                              encoding:NSMacOSRomanStringEncoding];
 
NSData *shiftJISData =  /* assume this exists */ ;
NSString *stringFromShiftJISData =
            [[NSString alloc] initWithData:shiftJISData
                              encoding:NSShiftJISStringEncoding];
```

下面的例子是转换一个*NSString*对象，这个对象包含UTF-8和ASCII字符数据。
```Objective-C
unichar ellipsis = 0x2026;
NSString *theString = [NSString stringWithFormat:@"To be continued%C", ellipsis];
 
NSData *asciiData = [theString dataUsingEncoding:NSASCIIStringEncoding allowLossyConversion:YES];
 
NSString *asciiString = [[NSString alloc] initWithData:asciiData encoding:NSASCIIStringEncoding];
 
NSLog(@"Original: %@ (length %d)", theString, [theString length]);
NSLog(@"Converted: %@ (length %d)", asciiString, [asciiString length]);
 
// output:
// Original: To be continued… (length 16)
// Converted: To be continued... (length 18)
```
> 注意：*NSString*并非旨在作为字节任意序列的数据储存容器。要了解这个类型，参见[NSData](https://developer.apple.com/library/ios/documentation/Cocoa/Reference/Foundation/Classes/NSData_Class/index.html#//apple_ref/occ/cl/NSData)

## 字符串变量
为了创建一个字符串变量，通常可使用[```stringWithFormat:```](https://developer.apple.com/library/ios/documentation/Cocoa/Reference/Foundation/Classes/NSString_Class/index.html#//apple_ref/occ/clm/NSString/stringWithFormat:)或者[```initWithFormat:```](https://developer.apple.com/library/ios/documentation/Cocoa/Reference/Foundation/Classes/NSString_Class/index.html#//apple_ref/occ/instm/NSString/initWithFormat:)（对于本地字符，[``` localizedStringWithFormat:```](https://developer.apple.com/library/ios/documentation/Cocoa/Reference/Foundation/Classes/NSString_Class/index.html#//apple_ref/occ/clm/NSString/localizedStringWithFormat:)）等方法。这一系列方法把你提供的值（字符串或其他对象、数字值等）插入到一个模板中，这个模板由格式化的字符串构成。[Formatting String Objects](Formatting String Objects)介绍了这些方法的使用和支持的格式化标识符。

 [```stringByAppendingString:```](https://developer.apple.com/library/ios/documentation/Cocoa/Reference/Foundation/Classes/NSString_Class/index.html#//apple_ref/occ/instm/NSString/stringByAppendingString:)能用已存在的字符串创建新的字符串，
 [```stringByAppendingFormat:```](https://developer.apple.com/library/ios/documentation/Cocoa/Reference/Foundation/Classes/NSString_Class/index.html#//apple_ref/occ/instm/NSString/stringByAppendingFormat:)可以通过把一个字符串添加到另一个字符串后的方式创建新的字符串。
```Objective-C
NSString *hString = @"Hello";
NSString *hwString = [hString stringByAppendingString:@", world!"];
```

## 呈现给用户的字符串
当要创建呈现给用户的字符串时，你需要考虑程序本地化的重要性。一般来说，你需要避免直接在代码中创建用户可见的字符串。与此相反，在你的源代码中，你需要把你创建的字符串当作键（keys）在本地化的、用户语言字典中找出所支持的、用户可见的字符串。典型地，你可以使用下面例子中[``` NSLocalizedString ```](https://developer.apple.com/library/ios/documentation/Cocoa/Reference/Foundation/Miscellaneous/Foundation_Functions/index.html#//apple_ref/c/macro/NSLocalizedString)和类似宏方法。
```Objective-c
NSString *greeting = NSLocalizedStringFromTable
    (@"Hello", @"greeting to present in first launch panel", @"greetings");
```
想了解关于国际化你的应用的信息，参见[*Internationalization and Localization Guide*](https://developer.apple.com/library/ios/documentation/MacOSX/Conceptual/BPInternational/Introduction/Introduction.html#//apple_ref/doc/uid/10000171i)。*Localizing String Resources*描述了如何使用本地化字符串，以及如何重新排列可变参数。

## 字符串的拼接和（子串）提取
这里有多种拼接和提取字符串的方法。将两个字符串拼接到一起，最简单的一种方法是把一个按顺序添加到另一个的后面。[``` stringByAppendingString:```](https://developer.apple.com/library/ios/documentation/Cocoa/Reference/Foundation/Classes/NSString_Class/index.html#//apple_ref/occ/instm/NSString/stringByAppendingString:)通过已给出的和它接收到参数返回一个字符串对象（string object）。
```Objective-c
NSString *beginning = @"beginning";
NSString *alphaAndOmega = [beginning stringByAppendingString:@" and end"];
// alphaAndOmega is @"beginning and end"
```

你也可通过一些利用[``` initWithFormat:```](https://developer.apple.com/library/ios/documentation/Cocoa/Reference/Foundation/Classes/NSString_Class/index.html#//apple_ref/occ/instm/NSString/initWithFormat:)、[```stringWithFormat:```](https://developer.apple.com/library/ios/documentation/Cocoa/Reference/Foundation/Classes/NSString_Class/index.html#//apple_ref/occ/clm/NSString/stringWithFormat:)、[```stringByAppendingFormat:```](https://developer.apple.com/library/ios/documentation/Cocoa/Reference/Foundation/Classes/NSString_Class/index.html#//apple_ref/occ/instm/NSString/stringByAppendingFormat:)方法的模板将几个字符串组合到一块。有关细节请见[Formatting String Objects](https://github.com/binism/String-Programming-Guide/wiki/Formatting-String-Objects)。

通过[```substringToIndex:```](https://developer.apple.com/library/ios/documentation/Cocoa/Reference/Foundation/Classes/NSString_Class/index.html#//apple_ref/occ/instm/NSString/substringToIndex:)、[``` substringFromIndex:```](https://developer.apple.com/library/ios/documentation/Cocoa/Reference/Foundation/Classes/NSString_Class/index.html#//apple_ref/occ/instm/NSString/substringFromIndex:)、[```substringWithRange:```](https://developer.apple.com/library/ios/documentation/Cocoa/Reference/Foundation/Classes/NSString_Class/index.html#//apple_ref/occ/instm/NSString/substringWithRange:)等方法，指定合法的下标、利用字符串的开头与结尾，你可以提取特定的子串序列。利用[```componentsSeparatedByString:```](https://developer.apple.com/library/ios/documentation/Cocoa/Reference/Foundation/Classes/NSString_Class/index.html#//apple_ref/occ/instm/NSString/componentsSeparatedByString:)方法可将一个字符串从中间分裂成相应子串（取决于 separator string）。以上方法的使用都列举在下面例子中————注意：下标索引都是从*0*开始的：
```Objective-c
NSString *source = @"0123456789";
NSString *firstFour = [source substringToIndex:4];
// firstFour is @"0123"
 
NSString *allButFirstThree = [source substringFromIndex:3];
// allButFirstThree is @"3456789"
 
NSRange twoToSixRange = NSMakeRange(2, 4);
NSString *twoToSix = [source substringWithRange:twoToSixRange];
// twoToSix is @"2345"
 
NSArray *split = [source componentsSeparatedByString:@"45"];
// split contains { @"0123", @"6789" }
```
如果你需要用模式匹配（pattern-matching）而不是下标方法来提取字符串，你需要利用**Scanner**——参见[Scanner](https://github.com/binism/String-Programming-Guide/wiki/Scanners)。

## 获取 C 字符串（C string)
从一个字符串对象（string object）获取一个C语言字符串（C string)，推荐使用```UTF8String```。它返回一个UTF8编码的```char *```型字符串。
```Objective-c
const char *cString = [@"Hello, world" UTF8String];
```
你接收到的C 字符串（C string）属于一个临时对象，临时对象的空间被收回后无效。若你需要得到一个非临时的C 字符串（C string），必须要创建一个buffer，然后将此方法返回的```const char *```字符串内容拷贝到buffer中。

类似的方法允许你从Unicode编码或其他任意一种编码的字符中创建字符串对象（string object），或者在这些编码中提取数据。``` initWithData:encoding:```和```dataUsingEncoding```可以在以上编码字符和*NSData*对象中执行这些转换。

## （字符串）转换总结
这张表总结了几种最常见的字符串对象创建和转换的方法：
:+1: 
| Source | Creation method | Extraction method |
| ------- |:--------------| :-----------------|
| In code | @"..." compiler construct | **N/A** |
| UTF8 encoding|[stringWithUTF8String:](https://developer.apple.com/library/ios/documentation/Cocoa/Reference/Foundation/Classes/NSString_Class/index.html#//apple_ref/occ/clm/NSString/stringWithUTF8String:) | [UTF8String](https://developer.apple.com/library/ios/documentation/Cocoa/Reference/Foundation/Classes/NSString_Class/index.html#//apple_ref/occ/instm/NSString/UTF8String) |
| Unicode encoding | [stringWithCharacters:length:](https://developer.apple.com/library/ios/documentation/Cocoa/Reference/Foundation/Classes/NSString_Class/index.html#//apple_ref/occ/clm/NSString/stringWithCharacters:length:) | [getCharacters:](https://developer.apple.com/library/ios/documentation/Cocoa/Reference/Foundation/Classes/NSString_Class/index.html#//apple_ref/occ/instm/NSString/getCharacters:)、[getCharacters:range:](https://developer.apple.com/library/ios/documentation/Cocoa/Reference/Foundation/Classes/NSString_Class/index.html#//apple_ref/occ/instm/NSString/getCharacters:range:) |
| Arbitrary encoding | [initWithData:encoding:](https://developer.apple.com/library/ios/documentation/Cocoa/Reference/Foundation/Classes/NSString_Class/index.html#//apple_ref/occ/instm/NSString/initWithData:encoding:) | [dataUsingEncoding:](https://developer.apple.com/library/ios/documentation/Cocoa/Reference/Foundation/Classes/NSString_Class/index.html#//apple_ref/occ/instm/NSString/dataUsingEncoding:) |
| Existing strings |[stringByAppendingString:](https://developer.apple.com/library/ios/documentation/Cocoa/Reference/Foundation/Classes/NSString_Class/index.html#//apple_ref/occ/instm/NSString/stringByAppendingString:)、[stringByAppendingFormat:](https://developer.apple.com/library/ios/documentation/Cocoa/Reference/Foundation/Classes/NSString_Class/index.html#//apple_ref/occ/instm/NSString/stringByAppendingFormat:) | **N/A** |
| Format string |[localizedStringWithFormat:](https://developer.apple.com/library/ios/documentation/Cocoa/Reference/Foundation/Classes/NSString_Class/index.html#//apple_ref/occ/clm/NSString/localizedStringWithFormat:)、[initWithFormat:locale:](https://developer.apple.com/library/ios/documentation/Cocoa/Reference/Foundation/Classes/NSString_Class/index.html#//apple_ref/occ/instm/NSString/initWithFormat:locale:) | **Use** *NSScanner*|
| Localized strings |[NSLocalizedString](https://developer.apple.com/library/ios/documentation/Cocoa/Reference/Foundation/Miscellaneous/Foundation_Functions/index.html#//apple_ref/c/macro/NSLocalizedString) and similar | **N/A** |