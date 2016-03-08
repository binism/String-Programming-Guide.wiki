# Strings
# 字符串
String对象代表了Cocoa框架体系（framework）中的字符型字串。将字符串表示为对象，可以允许你使用任何在其他对象中使用的字符串，封装的好处也得以显现，比如string对象可以任何方式进行编码、存储，以字符数组的简单形式表现保证了对象的高效性。

string对象是一个由Unicode字符组成的数组（文本串）。immutable string（常量字符串）是一个一旦被定义就不能被更改的文本串。你可以使用*NSString*类来创建和管理immutable string（常量字符串），使用*NSMutableString*类来创建和管理一个创建后可被更改的字符串。

使用*NSString*和*NSMutableString*类创建的对象被称为字符串对象“string objects”（准确地说应该是字符串“strings”)。C string形式定义的代表c语言标准char*类型。 

