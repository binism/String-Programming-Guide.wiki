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

> 重要：对用户可见的排序列表，你应该使用本地化的比较，你应该使用```localizedCompare:```和```localizedCaseInsensitiveCompare:```而不是```compare:```和```caseInsensitiveCompare:```。
