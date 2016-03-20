# Searching, Comparing, and Sorting Strings
# 字符串的搜索、比较、排序
字符串对象提供了多种查找字符或者子串、字符串之间的比较方法。这些方法一直按照**Unicode**标准来判断两个字符序列是否是等价的。~~字符串类提供比较方法，这些方法能够妥善处理字符序列的组成，当然，如果效率十分重要的情况下，你也可以选择指定的字面搜索。~~（The string classes provide comparison methods that handle composed character sequences properly, though you do have the option of specifying a literal search when efficiency is important and you can guarantee some canonical form for composed character sequences.）

## （字符串对象）查找和比较的方法

（字符串）查找和比较有很多不同变体。最简单的一种是对整个字符串进行查找和比较。~~其它变型允许你改变方式来对字符序列的执行比较，并进行搜索或比较字符串中特定范围指定的字符;~~ （Other variants allow you to alter the way comparison of composed character sequences is performed and to specify a specific range of characters within a string to be searched or compared; ）在给定的（编码）环境下，也能进行字符串查找和比较。
这里是一些基本的查找和比较方式：

| **Search methods** | **Comparison** |
| :------------------| :--------------|
| [rangeOfString:](https://developer.apple.com/library/ios/documentation/Cocoa/Reference/Foundation/Classes/NSString_Class/index.html#//apple_ref/occ/instm/NSString/rangeOfString:) | [compare:](https://developer.apple.com/library/ios/documentation/Cocoa/Reference/Foundation/Classes/NSString_Class/index.html#//apple_ref/occ/instm/NSString/compare:) |
| [rangeOfString:options:](https://developer.apple.com/library/ios/documentation/Cocoa/Reference/Foundation/Classes/NSString_Class/index.html#//apple_ref/occ/instm/NSString/rangeOfString:options:) | [compare:options:](https://developer.apple.com/library/ios/documentation/Cocoa/Reference/Foundation/Classes/NSString_Class/index.html#//apple_ref/occ/instm/NSString/compare:options:) |
| [rangeOfString:options:range:](https://developer.apple.com/library/ios/documentation/Cocoa/Reference/Foundation/Classes/NSString_Class/index.html#//apple_ref/occ/instm/NSString/rangeOfString:options:range:) | [compare:options:range:](https://developer.apple.com/library/ios/documentation/Cocoa/Reference/Foundation/Classes/NSString_Class/index.html#//apple_ref/occ/instm/NSString/compare:options:range:) |
| [rangeOfString:options:range:locale:](https://developer.apple.com/library/ios/documentation/Cocoa/Reference/Foundation/Classes/NSString_Class/index.html#//apple_ref/occ/instm/NSString/rangeOfString:options:range:locale:) | [compare:options:range:locale:](https://developer.apple.com/library/ios/documentation/Cocoa/Reference/Foundation/Classes/NSString_Class/index.html#//apple_ref/occ/instm/NSString/compare:options:range:locale:) |
| [rangeOfCharacterFromSet:](https://developer.apple.com/library/ios/documentation/Cocoa/Reference/Foundation/Classes/NSString_Class/index.html#//apple_ref/occ/instm/NSString/rangeOfCharacterFromSet:) |   |
| [rangeOfCharacterFromSet:options:](https://developer.apple.com/library/ios/documentation/Cocoa/Reference/Foundation/Classes/NSString_Class/index.html#//apple_ref/occ/instm/NSString/rangeOfCharacterFromSet:options:) |   |
| [rangeOfCharacterFromSet:options:range:](https://developer.apple.com/library/ios/documentation/Cocoa/Reference/Foundation/Classes/NSString_Class/index.html#//apple_ref/occ/instm/NSString/rangeOfCharacterFromSet:options:range:) |   |

### 字符串搜索
使用````rangeOfString:...```来在一个给定字符串中查找子串。```rangeOfCharacterFromSet:...```方法来从指定字符集中查找单个的字符。仅当一个子串完全被包含在一个特定的序列中，它可被发现。不使用[NSLiteralSearch](https://developer.apple.com/library/ios/documentation/Cocoa/Reference/Foundation/Classes/NSString_Class/index.html#//apple_ref/doc/c_ref/NSLiteralSearch)方法（见下）或者指定一个序列的范围去做搜索或比较，这一段序列范围不能超过字符序列的两端；若超过了字符序列的两端，你将得到不正确的结果。（参见[rangeOfComposedCharacterSequenceAtIndex:](https://developer.apple.com/library/ios/documentation/Cocoa/Reference/Foundation/Classes/NSString_Class/index.html#//apple_ref/occ/instm/NSString/rangeOfComposedCharacterSequenceAtIndex:)方法介绍：一个调整指定范围使其恰好落在字符序列的边界上。）

你可以使用```NSString```的一个实例来对一个数值的、字符的字符串对象来进行读入。scannner的更多信息，参见[Scanners](https://developer.apple.com/library/ios/documentation/Cocoa/Conceptual/Strings/Articles/Scanners.html#//apple_ref/doc/uid/20000147-BCIEFGHC)。```NSSstring```和```NSString```类都使用```NSCharacterSet```类来做搜索操作。字符集（character set）的更多信息，参见[Character Set](https://developer.apple.com/library/ios/documentation/Cocoa/Conceptual/Strings/Articles/CharacterSets.html#//apple_ref/doc/uid/20000146-BAJBJHCG)。
若简单地判断一个字符串是否包含一个给定的式样（pattern），使用predicate：
```Objective-c
BOOL match = [myPredicate evaluateWithObject:myString];
```
predicate的更多信息，参见[*Predicate Programming Guide*](https://developer.apple.com/library/ios/documentation/Cocoa/Conceptual/Predicates/AdditionalChapters/Introduction.html#//apple_ref/doc/uid/TP40001789)。

### 字符串比较与排序

```compare:...``` 方法的返回值是所给字符串的字母序。其他的几种方法可以让你判断两个字符串是否是相等的、或者一个是否是另一个的前缀或字串，但是它们没有可以让你指定搜索选项或搜索范围的变体。

最简单的字符串比较方法是[compare:](https://developer.apple.com/library/ios/documentation/Cocoa/Reference/Foundation/Classes/NSString_Class/index.html#//apple_ref/occ/instm/NSString/compare:)这是[ compare:options:range:](https://developer.apple.com/library/ios/documentation/Cocoa/Reference/Foundation/Classes/NSString_Class/index.html#//apple_ref/occ/instm/NSString/compare:options:range:)的一种援引方式，不带选项（option）范围是给定字符串宽度的全部范围。如果想使用带选项（[NSCaseInsensitiveSearch](https://developer.apple.com/library/ios/documentation/Cocoa/Reference/Foundation/Classes/NSString_Class/index.html#//apple_ref/doc/c_ref/NSCaseInsensitiveSearch), [NSLiteralSearch](https://developer.apple.com/library/ios/documentation/Cocoa/Reference/Foundation/Classes/NSString_Class/index.html#//apple_ref/doc/c_ref/NSLiteralSearch), or [NSNumericSearch](https://developer.apple.com/library/ios/documentation/Cocoa/Reference/Foundation/Classes/NSString_Class/index.html#//apple_ref/doc/c_ref/NSNumericSearch)）的比较，可使用[compare:options:](https://developer.apple.com/library/ios/documentation/Cocoa/Reference/Foundation/Classes/NSString_Class/index.html#//apple_ref/occ/instm/NSString/compare:options:)；如果还想指定（比较）的范围，可使用[compare:options:range:locale:](https://developer.apple.com/library/ios/documentation/Cocoa/Reference/Foundation/Classes/NSString_Class/index.html#//apple_ref/occ/instm/NSString/compare:options:range:locale:)。```NSString```也同样提供多种不指定范围和选项的直接比较方法，例如[caseInsensitiveCompare:](https://developer.apple.com/library/ios/documentation/Cocoa/Reference/Foundation/Classes/NSString_Class/index.html#//apple_ref/occ/instm/NSString/caseInsensitiveCompare:)和[localizedCompare:](https://developer.apple.com/library/ios/documentation/Cocoa/Reference/Foundation/Classes/NSString_Class/index.html#//apple_ref/occ/instm/NSString/localizedCompare:)。

> 重要提示：对用户可见的排序列表，你应该使用本地化的比较，你应该使用```localizedCompare:```和```localizedCaseInsensitiveCompare:```而不是```compare:```和```caseInsensitiveCompare:```。

如果您想要比较的字符串，命令他们以Finder中的排序方式来展示（If you want to compare strings to order them in the same way as they’re presented in Finder,），你应该使用[compare:options:range:locale:](https://developer.apple.com/library/ios/documentation/Cocoa/Reference/Foundation/Classes/NSString_Class/index.html#//apple_ref/occ/instm/NSString/compare:options:range:locale:)加上使用者的（编码）环境和以下选项：[NSCaseInsensitiveSearch](https://developer.apple.com/library/ios/documentation/Cocoa/Reference/Foundation/Classes/NSString_Class/index.html#//apple_ref/doc/c_ref/NSCaseInsensitiveSearch)、[NSNumericSearch](https://developer.apple.com/library/ios/documentation/Cocoa/Reference/Foundation/Classes/NSString_Class/index.html#//apple_ref/doc/c_ref/NSNumericSearch)、[NSWidthInsensitiveSearch](https://developer.apple.com/library/ios/documentation/Cocoa/Reference/Foundation/Classes/NSString_Class/index.html#//apple_ref/doc/c_ref/NSWidthInsensitiveSearch)、[NSForcedOrderingSearch](https://developer.apple.com/library/ios/documentation/Cocoa/Reference/Foundation/Classes/NSString_Class/index.html#//apple_ref/doc/c_ref/NSForcedOrderingSearch)。例如：[Sorting strings like Finder](Sorting strings like Finder)。

### 搜索和比较选项
有几种（字符串）搜索和比较方法含有一个“options”参数。这是一个对（搜索、比较）操作添加进一步的约束的位掩码（bit mask）。可以通过组合以下的选项来创建掩码（mask）。（一些选项对于某些方法不适用(not all options are available for every method)）：

| **Search opion** | **Effect** |
| :----------------| :----------|
| [NSCaseInsensitiveSearch](https://developer.apple.com/library/ios/documentation/Cocoa/Reference/Foundation/Classes/NSString_Class/index.html#//apple_ref/c/econst/NSCaseInsensitiveSearch) | Ignores case distinctions among characters |
| [NSLiteralSearch](https://developer.apple.com/library/ios/documentation/Cocoa/Reference/Foundation/Classes/NSString_Class/index.html#//apple_ref/c/econst/NSLiteralSearch) | Performs a byte-for-byte comparison. Differing literal sequences (such as composed character sequences) that would otherwise be considered equivalent are considered not to match. Using this option can speed some operations dramatically. |
| [NSBackwardsSearch](https://developer.apple.com/library/ios/documentation/Cocoa/Reference/Foundation/Classes/NSString_Class/index.html#//apple_ref/c/econst/NSBackwardsSearch) | Performs searching from the end of the range toward the beginning. |
| [NSAnchoredSearch](https://developer.apple.com/library/ios/documentation/Cocoa/Reference/Foundation/Classes/NSString_Class/index.html#//apple_ref/c/econst/NSAnchoredSearch) | Performs searching only on characters at the beginning or, if ```NSBackwardsSearch``` is also specified, the end of the range. No match at the beginning or end means nothing is found, even if a matching sequence of characters occurs elsewhere in the string. |
| [NSNumericSearch](https://developer.apple.com/library/ios/documentation/Cocoa/Reference/Foundation/Classes/NSString_Class/index.html#//apple_ref/c/econst/NSNumericSearch) | When used with the ```compare:options: methods```, groups of numbers are treated as a numeric value for the purpose of comparison. For example, Filename9.txt < Filename20.txt < Filename100.txt. |

若[NSLiteralSearch](https://developer.apple.com/library/ios/documentation/Cocoa/Reference/Foundation/Classes/NSString_Class/index.html#//apple_ref/doc/c_ref/NSLiteralSearch)被指定，搜索和比较将会按照当前的（设置）来执行。


 ## 例子

### 区分大小写的前缀和后缀搜索

