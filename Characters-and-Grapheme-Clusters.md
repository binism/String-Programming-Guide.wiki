# Characters and Grapheme Clusters
# 字符和字位集群（grapheme cluster）
一个字符串常常被认为是一个包含多个字符的序列，但在使用```NSString```对象或者一般的Unicode字符串时，最好是处理它们的子串而不是处理单个字符。这样做的原因是，在很多情况下用户看见的一个字符是由字符串中的多个字符表示的。```NSString```有很多适当处理Unicode字符串的方法。这些方法会使Unicode变得简单，但是，你仍然需要提前注意几条事项。

```NSString```是概念上的平台相关字节序（platform endianness）的 UTF-16，没有必要了解任何关于字符串内部存储结构的信息。这意味着，```NSString```对象的长度、字符、下标索引以及字符范围，都是按照UTF-16字符单元（uint）来表示的，且```NSString```中的“字符”形式都以16位平台字节序（platform-endianness）的UTF-16单元（unit）来表示的。这是对字符串对象常见的约定。大多数情况下，客户端不必过于在意。只要你在处理子串，范围索引的精确解释不一定显著。（as long as you are dealing with substrings, the precise interpretation of the range indexes is not necessarily significant. ）

绝大多数用于写现实生活中使用的语言的码位都是由单个UTF-16单元表示的。但是，有一些不常见的Unicode码位在UTF-16中是由编码代理对（surrogate pairs（两个UTF-16单元））表示。一个编码代理对（surrogate pairs）是一个包含两个UTF-16单元的序列，这个序列使用了特别保留的unit范围，整体代表一个Unicode码位。```CFString```拥有能将对应的Unicode码位在编码代理对（surrogate pairs）和UTF-32之间相互转换的转换函数。在使用```NSString```对象时，一个约束是字串的分界线不应该把一个编码代理对（surrogate pairs）分成两半。对大多数Cocoa方法，（编码代理对）序列总是会被自动地返回，但是，如果你需要自己构建字串范围（substring ranges）你应该把这一点牢记在心。然而，这不是你需要考虑的唯一约束。

在很多的书写系统（writing systems）中，一个单独的字符可能由一个基本的字母（letter）加上（它的）发音或者其他的修饰信息组成。可能的0字母数量和发音阻碍了Unicode使用一个码位来代表每一种组合，所以，在大多数情况下这样的组合是由一个基本的字符（character）后面跟着一个或多个组合标记（combining marks）。从兼容性角度来说，对许多最常见的组合，Unicode使用单个位码来表示。这些被称作预组合形式（precomposed forms），Unicode的标准转换可以用作预组合形式（precomposed forms）和分解形式（decomposed representations）之间的相互转换。但是，即便一个字符串是完全预组合（precomposed），仍然存在很多的组合必须由一个基本的字符和组合标记来表示。对大多数文本处理来说，子串的范围应该被（妥善地）计划以达到子串的边界不会将基本字符与和它相关的组合标记分离开来的效果。

除此之外，存在一些书写系统（writing systems），它的字符是由许多比发音标记更复杂的标记部分组成。例如，在韩国，一个单一的朝鲜语音节可以由被称为JAMO两个或三个子部分组成。在整个南亚和东南亚地区，常见的印度语和受印度语影响的书写系统，单一的书面文字中经常会由声母，韵母和例如viramas标记的组合组成，Unicode对这些独立的部分（声母，韵母和例如viramas标记）常常单独使用一个码位来表示，所以一个字符可能由多个码位组成。对大多数文本处理来说，子串的范围应该被（妥善地）计划以达到子串的边界不会将单一韩文音节JAMO分开，并且不会将印度语的组成分量分离。

总的来说，这些组合————编码代理对（surrogate pairs）、基本字符加组合标记、韩文jamo、印度语辅音集合（Indic consonant clusters）————被称作字素簇（grapheme clusters）。为了顾及他们，你可以使用```NSString```的[```rangeOfComposedCharacterSequencesForRange:```](https://developer.apple.com/library/ios/documentation/Cocoa/Reference/Foundation/Classes/NSString_Class/index.html#//apple_ref/occ/instm/NSString/和:)或[```rangeOfComposedCharacterSequenceAtIndex:```](https://developer.apple.com/library/ios/documentation/Cocoa/Reference/Foundation/Classes/NSString_Class/index.html#//apple_ref/occ/instm/NSString/rangeOfComposedCharacterSequenceAtIndex:)方法或[```CFStringGetRangeOfComposedCharactersAtIndex```](https://developer.apple.com/library/ios/documentation/CoreFoundation/Reference/CFStringRef/index.html#//apple_ref/c/func/CFStringGetRangeOfComposedCharactersAtIndex)。这些方法可以被用来调整字符串索引或子串的范围，使他们恰好落在字素簇（grapheme clusters）边界，并考虑到上面提到的所有限制。

