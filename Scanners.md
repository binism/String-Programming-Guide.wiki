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

## 使用一个scanner ##
Scanner操作在扫描的位置开始，并将Scanner的位置向前移动至扫描器刚刚扫描过的字符表示（如果有的话）的最后一个字符。例如，在对字符串``` “137 small cases of bananas”```进行整形数（integer）扫描后，scanner的位置将会是3，指出了数字后的位置。通常你需要向前移动扫描位置来跳过你不感兴趣的字符。你可以利用[setScanLocation:](https://developer.apple.com/library/ios/documentation/Cocoa/Reference/Foundation/Classes/NSScanner_Class/index.html#//apple_ref/occ/instm/NSScanner/setScanLocation:)更改隐式的扫描位置以便向前跳过一定数目的字符（你同样可以在一次（扫描）错误之后利用这个方法再一次地字符串的一部分）。但是，通常情况下，你只想跳过一个特定字符集的字符，或者扫描过（past）一个特定的字符串，再或者扫描到（up）一个特定的字符串。

你可以通过[setCharactersToBeSkipped:](https://developer.apple.com/library/ios/documentation/Cocoa/Reference/Foundation/Classes/NSScanner_Class/index.html#//apple_ref/occ/instm/NSScanner/setCharactersToBeSkipped:)方法来配置一个scanner来跳过一组字符。Scanner将会在任何扫描操作开始时忽略需要被跳过的字符。但是，一旦它发现一个可扫描的字符，它会把所有符合要求的字符包括（include）进来。Scanner默认跳过空格符和换行符。注意：它们是总是被跳过的类型。比如，你要跳过所有英语元音字母，一定要设置跳过字符串包含字符串“AEIOUaeiou”。

如果你想从当前位置到一个特定的字符串中读取内容，你可以使用[scanUpToString：intoString:](https://developer.apple.com/library/ios/documentation/Cocoa/Reference/Foundation/Classes/NSScanner_Class/index.html#//apple_ref/occ/instm/NSScanner/scanUpToString:intoString:)方法（你可以传递NULL作为第二个参数，如果你想跳过中间的字符）。例如，给定如下字符串：
```
137 small cases of bananas
```
你可以使用[scanUpToString:intoString:](https://developer.apple.com/library/ios/documentation/Cocoa/Reference/Foundation/Classes/NSScanner_Class/index.html#//apple_ref/occ/instm/NSScanner/scanUpToString:intoString:)方法发现容器的类型和容器的数量，就像下面的例子中所做的：
```Objective-c
NSString *bananas = @"137 small cases of bananas";
NSString *separatorString = @" of";
 
NSScanner *aScanner = [NSScanner scannerWithString:bananas];
 
NSInteger anInteger;
[aScanner scanInteger:&anInteger];
NSString *container;
[aScanner scanUpToString:separatorString intoString:&container];
```
要注意，搜索（分离）的字符串（```separatorString```）是“``` of```”。scanner默认忽略空格符，所以数字后面的空格字符被忽略了。然而，一旦scanner开始积累字符，所有的字符被添加到输出字符串直到达到搜索字符串为止。因此，如果搜索字符串是“```of```”（前面没有空格），容器的第一个值为“small case ”（包含后面的空格）。如果搜索字符串是“``` of```”（前面有空格），容器的第一个值为“small case”（不包含后面的空格）。

在搜索到给定字符串后，扫描位置是给定字符串的开始位置。如果你要扫描过去那个字符串，你必须因此首对先扫描到的字符串进行扫描。下面的代码段演示了如何跳过前面的例子中搜索的字符串，并确定容器中的类型。注意使用[substringFromIndex:](https://developer.apple.com/library/ios/documentation/Cocoa/Reference/Foundation/Classes/NSString_Class/index.html#//apple_ref/occ/instm/NSString/substringFromIndex:)以便有效地扫描到字符串的末尾。
```objective-c
[aScanner scanString:separatorString intoString:NULL];
NSString *product;
product = [[aScanner string] substringFromIndex:[aScanner scanLocation]];
// could also use:
// product = [bananas substringFromIndex:[aScanner scanLocation]];
```

## 例子
假设你有一些字符串包含以下几行：
```
Product: Acme Potato Peeler; Cost: 0.98 73
Product: Chef Pierre Pasta Fork; Cost: 0.75 19
Product: Chef Pierre Colander; Cost: 1.27 2
```
下面的示例使用可选的扫描操作提取产品名称和费用（为简单起见，成本为float类型），跳过预期的子串“产品”和“成本”，以及分号。请注意，由于scanner默认跳过空白和换行符，循环确实没有特殊处理它们（特别是没有必要做额外的空格处理用以检索最后整数）。
```objective-c
NSString *string = @"Product: Acme Potato Peeler; Cost: 0.98 73\n\
Product: Chef Pierre Pasta Fork; Cost: 0.75 19\n\
Product: Chef Pierre Colander; Cost: 1.27 2\n";
 
NSCharacterSet *semicolonSet;
NSScanner *theScanner;
 
NSString *PRODUCT = @"Product:";
NSString *COST = @"Cost:";
 
NSString *productName;
float productCost;
NSInteger productSold;
 
semicolonSet = [NSCharacterSet characterSetWithCharactersInString:@";"];
theScanner = [NSScanner scannerWithString:string];
 
while ([theScanner isAtEnd] == NO)
{
    if ([theScanner scanString:PRODUCT intoString:NULL] &&
        [theScanner scanUpToCharactersFromSet:semicolonSet
            intoString:&productName] &&
        [theScanner scanString:@";" intoString:NULL] &&
        [theScanner scanString:COST intoString:NULL] &&
        [theScanner scanFloat:&productCost] &&
        [theScanner scanInteger:&productSold])
    {
        NSLog(@"Sales of %@: $%1.2f", productName, productCost * productSold);
    }
}
```

## 本地化
Scanner以本地语言环境的一些扫描操作为基础，这些扫描操作指定了一种语言，和他们的值的转换。```NSScanner```只使用本地语言环境对对于小数点分隔符定义（名```NSDecimalSeparator```的关键字）。你可以使用[localizedScannerWithString:](https://developer.apple.com/library/ios/documentation/Cocoa/Reference/Foundation/Classes/NSScanner_Class/index.html#//apple_ref/occ/clm/NSScanner/localizedScannerWithString:)来创建用户语言环境的Scanner，或者，使用[setLocale:](https://developer.apple.com/library/ios/documentation/Cocoa/Reference/Foundation/Classes/NSScanner_Class/index.html#//apple_ref/occ/instm/NSScanner/setLocale:)明确的指出使用的语言环境。如果您使用不指定区域的方法，扫描仪采用缺省的语言环境值。