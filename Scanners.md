# Scanners #
# Scanner对象 #
一个```NSScanner```对象扫描```NSString```对象的字符，并代表性地解释字符，将它们转换为数字或字符串值。你在创建的同时指定了scanner的字符串，按照你的要求，scanner将会由始至终地对整个串的字符进行处理。

## 创建一个Scanner
对象```NSScanner```是一个拥有public类NSSscanner的类簇。通常情况下，你可以通过该对象的类方法[scannerWithString:](https://developer.apple.com/library/ios/documentation/Cocoa/Reference/Foundation/Classes/NSScanner_Class/index.html#//apple_ref/occ/clm/NSScanner/scannerWithString:)或[localizedScannerWithString:](https://developer.apple.com/library/ios/documentation/Cocoa/Reference/Foundation/Classes/NSScanner_Class/index.html#//apple_ref/occ/clm/NSScanner/localizedScannerWithString:)来实例化一个Scanner对象。无论使用哪一种方法，都会返回一个由你传入的字符串初始化的scanner对象。新建的Scanner在字符串的开头开始。你可以使用```scan...```方法来扫描（字符串）成分（components），比如使用[scanInt:](https://developer.apple.com/library/ios/documentation/Cocoa/Reference/Foundation/Classes/NSScanner_Class/index.html#//apple_ref/occ/instm/NSScanner/scanInt:)，[scanDouble:](https://developer.apple.com/library/ios/documentation/Cocoa/Reference/Foundation/Classes/NSScanner_Class/index.html#//apple_ref/occ/instm/NSScanner/scanDouble:)和[scanString:intoString:](https://developer.apple.com/library/ios/documentation/Cocoa/Reference/Foundation/Classes/NSScanner_Class/index.html#//apple_ref/occ/instm/NSScanner/scanString:intoString:)。如果需要扫描多次，通常可以创建一个while循环，让它扫描至字符串结尾，如下代码段所示：
```Objective-c
float aFloat;
NSScanner *theScanner = [NSScanner scannerWithString:aString];
while ([theScanner isAtEnd] == NO) {
 
    [theScanner scanFloat:&aFloat];
    // implementation continues...
}
```
你可以使用[setCaseSensitive:](https://developer.apple.com/library/ios/documentation/Cocoa/Reference/Foundation/Classes/NSScanner_Class/index.html#//apple_ref/occ/instm/NSScanner/setCaseSensitive:)方法来配置scanner使它考虑或忽视大小写。
