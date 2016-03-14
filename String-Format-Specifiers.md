# String Format Specifiers
# 字符串格式说明符
本文总结了字符串格式化函数、方法所支持的格式化标识符。
## 格式化标识符
*NSString*字符格式化方法和*CFSting*字符格式化函数所支持的格式化标识符遵循[ IEEE printf specification](http://www.opengroup.org/onlinepubs/009695399/functions/printf.html)；这些标识符的使用总结在了Table 1。注意，你也可以使用像“```n$```"这样的位置标识符（如：```%1$``` ```%2$```)。获取更多细节，参见[ IEEE printf specification](http://www.opengroup.org/onlinepubs/009695399/functions/printf.html)。同样，你也可以把这些格式化标识符用在*NSLog*函数中。

**Table 1** *NSString*字符格式化方法和*CFSting*字符格式化函数所支持的格式化标识符

| **Specifier**  | **Description** |
| :--------------| :----------------|
| ```%@``` | Objective-C object, printed as the string returned by ```descriptionWithLocale:``` if available, or ```description``` otherwise. Also works with ```CFTypeRef``` objects, returning the result of the ```CFCopyDescription``` function. |
| ```%%``` | '%' character. |
| ```%d```, ```%D``` | Signed 32-bit integer (```int```). |
| ```%u```, ```%U``` | Unsigned 32-bit integer (```unsigned int```). |
| ```%x``` | Unsigned 32-bit integer (```unsigned int```), printed in hexadecimal using the digits 0–9 and lowercase a–f. |
| ```%X``` | Unsigned 32-bit integer (```unsigned int```), printed in hexadecimal using the digits 0–9 and uppercase A–F. |
| ```%o```, ```%O``` | Unsigned 32-bit integer (unsigned int), printed in octal. |
| ```%f``` | 64-bit floating-point number (```double```). |
| ```%e``` | 64-bit floating-point number (```double```), printed in scientific notation using a lowercase e to introduce the exponent. |
| ```%E``` | 64-bit floating-point number (```double```), printed in scientific notation using an uppercase E to introduce the exponent. |
| ```%g``` | 64-bit floating-point number (```double```), printed in the style of %e if the exponent is less than –4 or greater than or equal to the precision, in the style of %f otherwise. |
| ```%G``` | 64-bit floating-point number (```double```), printed in the style of %E if the exponent is less than –4 or greater than or equal to the precision, in the style of %f otherwise. |
| ```%c``` | 8-bit unsigned character (```unsigned char```). |
| ```%C``` | 16-bit UTF-16 code unit (```unichar```). |
| ```%s``` | Null-terminated array of 8-bit unsigned characters. Because the %s specifier causes the characters to be interpreted in the system default encoding, the results can be variable, especially with right-to-left languages. For example, with RTL, %s inserts direction markers when the characters are not strongly directional. For this reason, it’s best to avoid ```%s``` and specify encodings explicitly. |
| ```%S``` | Null-terminated array of 16-bit UTF-16 code units. |
| ```%p``` | Void pointer (```void *```), printed in hexadecimal with the digits 0–9 and lowercase a–f, with a leading ```0x```. |
| ```%a``` | 64-bit floating-point number (```double```), printed in scientific notation with a leading ```0x``` and one hexadecimal digit before the decimal point using a lowercase p to introduce the exponent. |
| ```%A``` | 64-bit floating-point number (```double```), printed in scientific notation with a leading ```0X``` and one hexadecimal digit before the decimal point using a uppercase P to introduce the exponent. |
| ```%F``` | 64-bit floating-point number (```double```), printed in decimal notation. |

**Table 2** *NSString*字符格式化方法和*CFSting*字符格式化函数所支持的长度修饰符

| **Length moddifier** | **Description** |
| :--------------------| :---------------|
| ```h``` | Length modifier specifying that a following ```d```, ```o```, ```u```, ```x```, or ```X``` conversion specifier applies to a ```short``` or ```unsigned short``` argument. |
| ```hh``` | Length modifier specifying that a following ```d```, ```o```, ```u```, ```x```, or ```X``` conversion specifier applies to a ```signed char``` or ```unsigned char``` argument. |
| ```l``` | Length modifier specifying that a following ```d```, ```o```, ```u```, ```x```, or ```X``` conversion specifier applies to a ```long``` or ```unsigned long``` argument. |
| ```ll```,```q``` | Length modifiers specifying that a following ```d```, ```o```, ```u```, ```x```, or ```X``` conversion specifier applies to a ```long long``` or ```unsigned long long``` argument. |
| ```L``` | Length modifier specifying that a following ```a```, ```A```, ```e```, ```E```, ```f```, ```F```, ```g``, or ```G``` conversion specifier applies to a ````long double```` argument. |
| ```z``` | Length modifier specifying that a following ```d```, ```o```, ```u```, ```x```, or ```X``` conversion specifier applies to a ```size_t``` or the corresponding signed integer type argument. |
| ```t``` | Length modifier specifying that a following ```d```, ```o```, ```u```, ```x```, or ```X``` conversion specifier applies to a ```ptrdiff_t``` or the corresponding unsigned integer type argument. |
| ```j``` | Length modifier specifying that a following ```d```, ```o```, ```u```, ```x```, or ```X``` conversion specifier applies to a ```intmax_t``` or ```uintmax_t``` argument. |

## 平台相关性
OS X 使用了几种数据类型————```NSInteger```,```NSUInteger```，```CGFloat```及```CFIndex```——来提供32位和64位环境中一致的类型表示方法。在32位环境中，```NSInteger```和```NSUInteger```分别被定义为```int```和```unsighed int```。在64位环境中，```NSInteger```和```NSUInteger```分别被定义为```long```和```unsighed long```。为了避免在不同平台上需要用不同的输出格式类型标识符，你可以使用**Table 3**里的标识符。注意：在某些状况下，你需要显示转换值的类型（cast the value）。

**Table 3** 数据类型的格式化标识符

| **Type** | **Format specifier** | **Considerations** |
| :--------| :--------------------| :------------------|
| ```NSInteger``` | ```%ld``` or ```%lx``` | Cast the value to ```long```. |
| ```NSUInteger``` | ```%lu``` or```%lx``` | Cast the value to ```unsigned long```. |
| ```CGFloat``` | ```%f```or```%g``` | ```%f``` works for floats and doubles when formatting; but note the technique described below for scanning. |
| ```CFIdex``` | ```%ld```or```%lx``` | The same as ```NSInteger```. |
| pointer | ```%p``` or ```%zx``` | ```%p``` adds ```0x``` to the beginning of the output. If you don't want that, use ```%zx``` and no typecast. |

 下面的例子例举了使用```%ld```来格式化一个```NSInteger```数据，并使用了cast。
```Objective-c
NSInteger i = 42;
printf("%ld\n", (long)i);
```

除了**Table 3* 中提到的方法，你还会遇到额外的一种scan请求：你必须区分```float```和```double```类型。你应该使用```%f```代表float，```%lf```代表double。如果你需要使用```scanf```（或者其他的变体）来输入```CGFloat```，你可以先用```scanf```来输入一个double值，再把double拷贝到```CGFloat```中去。
```Objective-c
CGFloat imageWidth;
double tmp;
sscanf (str, "%lf", &tmp);
imageWidth = tmp;
```

值得注意的是，无论在32位环境还是64位环境，```%lf```都不能正确地表示```CGFloat```类型，而```%ld```可以在以上两种环境中正确表示```long```类型。