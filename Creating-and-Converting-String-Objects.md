# Creating and Converting String Objects
# 创建和转换字符串对象
*NSString*类和它的子类*NSMutableString*围绕着它们支持的各种字符编码，提供了多种方式来创建字符串对象（string object）。虽然字符串对象（string object）内容通常以[Unicode](https://en.wikipedia.org/wiki/Unicode)字符形式呈现，这些类可以将他们的内容转换为其他编码或从其他编码转换到Unicode编码，这些编码包括7位的ASCII，ISO Latin 1，EUC和 Shift-JIS。[availableStringEncodings](https://developer.apple.com/library/ios/documentation/Cocoa/Reference/Foundation/Classes/NSString_Class/index.html#//apple_ref/occ/clm/NSString/availableStringEncodings)类函数返回所支持的编码。当C string和字符对象（string object）需要相互转换时，你可以明确地指定编码的格式，或者使用默认的C string编码（编码格式因程序平台而异，可通过*defaultCStringEncoding *类函数返回值查看）。
## 创建字符串
最简单的创建源代码字符串对象（string object）的方法是使用** Objective-C**的@"..."构造方法：
```Objective-C
NSString *temp = @"Contrafibularity";
```
注意：如果经常使用这种方法创建字符串，你应该使用[UTF-8](https://en.wikipedia.org/wiki/UTF-8)字符。对于当地文本，你可以直接插入实际的Unicode数据到字符串中，如：
```swift
 NSString *hello = @"こんにちは";
```