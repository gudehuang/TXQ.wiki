
# [SpannableStringBuilder](https://developer.android.com/reference/android/text/SpannableStringBuilder.html)
>
```
public class SpannableStringBuilder 
extends Object implements CharSequence, GetChars, Spannable, Editable, Appendable, CharSequence
```
>
 一个可以改变文本和标记内容的类。
 可以在TextView上使用
 
 
 
#### 相关类对比
header 1 | header 2
---|---
SpannedString   | 文本和标记都不可变
SpannableString | 文本内容不变，标记可编辑
SpannableStringBuilder | 文本和标记都可以编辑
Spannable | 声明文本和标记可附加和分离的接口 
Spanned |表示具有可标记对象的接口 
Editable |表示可以更改文本和标记的接口
 
#### Spanned [flags](https://developer.android.com/reference/android/text/Spanned.html)
 flags | 应用范围说明
 ---|---
 SPAN_EXCLUSIVE_EXCLUSIVE | 不包括起点和终点处插入的文本
 SPAN_EXCLUSIVE_INCLUSIVE |不包括起点处插入的文本，包括终点出插入的文本
 SPAN_INCLUSIVE_INCLUSIVE |包括起点处和终点处插入的文本
 SPAN_INCLUSIVE_EXCLUSIVE |包括起点处插入的文本，不包括终点处插入的文本
 
 #### [Span对象](https://developer.android.com/reference/android/text/style/package-summary.html)
