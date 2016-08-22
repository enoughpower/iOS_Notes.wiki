## iOS设置label中一部分string的字体,颜色
```
- (NSMutableAttributedString *)attributedString:(NSString *)string withString:(NSString *)keyString color:(UIColor *)color font:(UIFont *)font
{
    NSRange range = [string rangeOfString:keyString];
    NSMutableAttributedString *attributedString = [[NSMutableAttributedString alloc] initWithString:string];
    [attributedString addAttribute:NSForegroundColorAttributeName value:color range:range];
    [attributedString addAttribute:NSFontAttributeName value:font range:range];
    return [attributedString autorelease];
}
```

举例:
```
self.distanceLabel.text = @"12345abc6789";
self.distanceLabel.attributedText = [self attributedString:@"12345abc6789" withString:@"abc" color:
[UIColor redColor] font:fontBold(13)];
```
