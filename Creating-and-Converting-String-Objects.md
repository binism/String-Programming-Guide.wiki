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
为了创建一个字符串变量，通常可使用[```stringWithFormat:```](https://developer.apple.com/library/ios/documentation/Cocoa/Reference/Foundation/Classes/NSString_Class/index.html#//apple_ref/occ/clm/NSString/stringWithFormat:)或者[```initWithFormat:```](https://developer.apple.com/library/ios/documentation/Cocoa/Reference/Foundation/Classes/NSString_Class/index.html#//apple_ref/occ/instm/NSString/initWithFormat:)（对于本地字符，[``` localizedStringWithFormat:```](https://developer.apple.com/library/ios/documentation/Cocoa/Reference/Foundation/Classes/NSString_Class/index.html#//apple_ref/occ/clm/NSString/localizedStringWithFormat:)）等方法。