# String Representations of File Paths #
# 文件路径的字符串表示 #
对象```NSString```提供了一套丰富的用于把文件系统路径当作字符串操作的的方法。您可以提取路径的目录，文件名 ​​和扩展名，展开“~”表达式（~/表示当前用户的主目录）（如：“~me”）。或创建一个针对用户的主目录，并清理包含符号链接的路径，多余的斜杠“/”，并引用路径“.”（表示当前目录）和“..”（表示父目录）。

> 注意：尽可能使用[NSURL](https://developer.apple.com/library/ios/documentation/Cocoa/Reference/Foundation/Classes/NSURL_Class/index.html#//apple_ref/occ/cl/NSURL)的实例来代表（文件）路径————相比处理字符串代表的（文件）路径，操作系统处理URL会更高效。

## 表示一个（文件）路径 ## 
对象```NSString```代表路径一般以“/”作为路径分隔符（path separator），以“.”作为扩展分隔符（extension separator）。```NSString```接受字符串作为路径参数，并将这些一般的路径表示转换为合适的、系统特定的表示形式。在有一个隐含的根目录的操作系统，绝对路径开始于一个路径分隔符（path separator）或者一个“~”表达式（“~/....”或者“~user/....”）。在必须指定设备时，你可以自己指定，引入一个系统的依赖，或允许字符串对象添加默认设备。

你可以使用[stringByStandardizingPath](https://developer.apple.com/library/ios/documentation/Cocoa/Reference/Foundation/Classes/NSString_Class/index.html#//apple_ref/occ/instm/NSString/stringByStandardizingPath)来创建一个（文件）路径的标准表示，这将执行多项任务，包括：
* 扩展一个初始的“~”表达式
* 去除空组件（empty components）的使用，把当前文件路径(“//” and “/./”)以单一路径分隔符表示。
* 在绝对路径中，把父目录的引用（“..”）替换为真正父目录的路径。
例如：
```Objective-c
NSString *path = @"/usr/bin/./grep";
NSString *standardizedPath = [path stringByStandardizingPath];
// standardizedPath: /usr/bin/grep
 
path = @"~me";
standardizedPath = [path stringByStandardizingPath];
// standardizedPath (assuming conventional naming scheme): /Users/Me
 
path = @"/usr/include/objc/..";
standardizedPath = [path stringByStandardizingPath];
// standardizedPath: /usr/include
 
path = @"/private/usr/include";
standardizedPath = [path stringByStandardizingPath];
// standardizedPath: /usr/include
```

## 用户目录 ##
下面的例子展示了如何使用```NSString```的实用路径工具和其它的Cocoa函数来获取用户主目录：
```Objective-c
// Assuming that users’ home directories are stored in /Users
 
NSString *meHome = [@"~me" stringByExpandingTildeInPath];
// meHome = @"/Users/me"
 
NSString *mePublic = [@"~me/Public" stringByExpandingTildeInPath];
// mePublic = @"/Users/me/Public"
```


你可以发现当前用户和给定用户的主目录[NSHomeDirectory](https://developer.apple.com/library/ios/documentation/Cocoa/Reference/Foundation/Miscellaneous/Foundation_Functions/index.html#//apple_ref/c/func/NSHomeDirectory)和[NSHomeDirectoryForUser](https://developer.apple.com/library/ios/documentation/Cocoa/Reference/Foundation/Miscellaneous/Foundation_Functions/index.html#//apple_ref/c/func/NSHomeDirectoryForUser)分别为：
```Objective-c
NSString *currentUserHomeDirectory = NSHomeDirectory();
NSString *meHomeDirectory = NSHomeDirectoryForUser(@"me");
```
需要注意的是，你通常应该使用函数[NSSearchPathForDirectoriesInDomains](https://developer.apple.com/library/ios/documentation/Cocoa/Reference/Foundation/Miscellaneous/Foundation_Functions/index.html#//apple_ref/c/func/NSSearchPathForDirectoriesInDomains)为当前用户定位标准主目录。例如：你不应该使用
```Objective-c
NSString *documentsDirectory =
                [NSHomeDirectory() stringByAppendingPathComponent:@"Documents"];
```
而应该使用
```Objective-c
NSString *documentsDirectory;
NSArray *paths = NSSearchPathForDirectoriesInDomains(NSDocumentDirectory, NSUserDomainMask, YES);
if ([paths count] > 0) {
    documentsDirectory = [paths objectAtIndex:0];
}
```

## 路径组件
对象```NSString```提供了一套丰富的用于把文件系统路径当作字符串操作的的方法，例如：

| Name | Description          |
| :-------- | :------- |
| [pathExtension](https://developer.apple.com/library/ios/documentation/Cocoa/Reference/Foundation/Classes/NSString_Class/index.html#//apple_ref/occ/instm/NSString/pathExtension) | The path extension, if any, of the string as interpreted as a path. (read-only) |
| [stringByDeletingPathExtension](https://developer.apple.com/library/ios/documentation/Cocoa/Reference/Foundation/Classes/NSString_Class/index.html#//apple_ref/occ/instm/NSString/stringByDeletingPathExtension) | A new string made by deleting the extension (if any, and only the last) from the receiver. (read-only) |
| [stringByDeletingLastPathComponent](https://developer.apple.com/library/ios/documentation/Cocoa/Reference/Foundation/Classes/NSString_Class/index.html#//apple_ref/occ/instm/NSString/stringByDeletingLastPathComponent) | A new string made by deleting the last path component from the receiver, along with any final path separator. (read-only) |

这些方法及相关方法在[*NSString Class Reference*](https://developer.apple.com/library/ios/documentation/Cocoa/Reference/Foundation/Classes/NSString_Class/index.html#//apple_ref/doc/uid/TP40003744)中有详细的描述，你可以提取路径的目录，文件名和扩展名，就像下面例子中所做的：
```Objective-c
NSString *documentPath = @"~me/Public/Demo/readme.txt";
 
NSString *documentDirectory = [documentPath stringByDeletingLastPathComponent];
// documentDirectory = @"~me/Public/Demo"
 
NSString *documentFilename = [documentPath lastPathComponent];
// documentFilename = @"readme.txt"
 
NSString *documentExtension = [documentPath pathExtension];
// documentExtension = @"txt"
```

## 文件名补全 ##
你可以使用[completePathIntoString:caseSensitive:matchesIntoArray:filterTypes:](https://developer.apple.com/library/ios/documentation/Cocoa/Reference/Foundation/Classes/NSString_Class/index.html#//apple_ref/occ/instm/NSString/completePathIntoString:caseSensitive:matchesIntoArray:filterTypes:)来找到可能的文件名拓展。例如，给定一个含有以下文件的文件目录“~/Demo”：
```
ReadMe.txt readme.html readme.rtf recondite.txt test.txt
```
可以使用下面例子来找出路径```~/Demo/r ```的含有拓展名“.txt”和“.rtf”的所有补全：
```Objective-c
NSArray *filterTypes = @[@"txt", @"rtf"];
 
unsigned textMatches = [partialPath completePathIntoString:&outputName
    caseSensitive:NO
    matchesIntoArray:&outputArray
    filterTypes:filterTypes];
// allMatches = 2
// longestCompletion = @"~/Demo/re"
// outputArray = (@"~/Demo/readme.rtf", @"~/Demo/recondite.txt")
```