# Words, Paragraphs, and Line Breaks
# 单词，段落和换行符
这篇文章将讨论单词（words）和段落（paragraphs）的分界线（boundaries）是如何定义的、换行符是如何表示的、如何通过段落（by paragraph）分离字符串。

## 单词的分界线（Word Boundaries）
文本系统将根据特定语言的规则决定单词的分界，就像[Unicode Standard Annex #29](http://www.unicode.org/reports/tr29/#Word_Boundaries)相关内容（additional customization for locale）描述的那样。在OS X上，cocoa提供了几种与单词分界相关的API，比如```NSAttributedString```方法的```doubleClickAtIndex:```和```nextWordFromIndex:forward:```，但是你不能改变这些API的单词分界算法。

## 行与段落的分隔字符（Line and Paragraph Separator Characters）
行或者段落的分隔符有多种表示方式。```\n```、```\r```、```\n\r```是常被使用的分隔符。Unicode定义了一个明确的（unambiguous）段落分隔符``` U+2029 ```（Cocoa中用常量```NSParagraphSeparatorCharacter```表示）和一个明确的（unambiguous）行分隔符```U+2028```（Cocoa中用常量```NSLineSeparatorCharacter```表示）。

在Cocoa的文本系统中，```NSParagraphSeparatorCharacter```始终被视为一个段落分隔符。```NSLineSeparatorCharacter```始终被视为一个换行符而不会被视为段落的分隔符，这意味着，一个换行符在一个段落的内部。然而，在其他情况下，很难保证这些字符将如何被处理。例如，POSIX级别的软件只识别```\n```为分隔符。一些老的Macintosh软件只识别```\r```，一些windows软件只识别```\r\n```。在这些软件中，行分隔符与段落分隔符并没有区分。

使用哪一种行、段落分隔符取决于数据将如何被使用以及在哪一种平台上使用。Cocoa文本系统识别```\n```，```\r```和```\n\r```，并将它们全部当作段落分隔符————等价于```NSParagraphSeparatorCharacter```。当需要插入一个段落分隔符时（例如：使用```insertNewline:```)，使用```\n```。一般来讲，```NSLineSeparatorCharacter ```只被当作行分隔符而不是段落分隔符，例如：``` insertLineBreak:```，或者代表HTML中的```<br>元素。

如果想指定使用的分隔符是行分隔符而不是段落分隔符，那么你应该使用```NSLineSeparatorCharacter```。否则，如何使用```\n```，```\r```，```\n\r```将取决于软件处理文本的方式。Cocoa中默认的选择是```\n```。

## “通过段分隔符”（by Paragraph）分离字符串
一种常用的“通过段分隔符”（by Paragraph）分离字符串的方法是：
```Objective-c
NSArray *arr = [myString componentsSeparatedByString:@"\n"];
```
但这种方法忽视了在一个字符串中，段落、行分隔符有着多种不同的表现形式————```\r```，```\n\r```，或者Unicode分隔符。

取而代之的方法是使用 [```enumerateSubstringsInRange:options:usingBlock:```](https://developer.apple.com/library/ios/documentation/Cocoa/Reference/Foundation/Classes/NSString_Class/index.html#//apple_ref/occ/instm/NSString/enumerateSubstringsInRange:options:usingBlock:)和[```enumerateLinesUsingBlock:```](https://developer.apple.com/library/ios/documentation/Cocoa/Reference/Foundation/Classes/NSString_Class/index.html#//apple_ref/occ/instm/NSString/enumerateLinesUsingBlock:)————它们能考虑到各种可能的行分隔符，就像下面例子中列出的。
```Objective-c
NSString *string = /* assume this exists */;
NSRange range = NSMakeRange(0, string.length);
[string enumerateSubstringsInRange:range
                           options:NSStringEnumerationByParagraphs
                        usingBlock:^(NSString * _Nullable paragraph, NSRange 
paragraphRange, NSRange enclosingRange, BOOL * _Nonnull stop) {             // ... }];
```


