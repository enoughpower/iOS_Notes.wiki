## iOS给任意view设置渐变色背景
```
- (void)setViewGradientColor:(UIView *)view fromColor:(UIColor *)fromColor toColor:(UIColor *)toColor {
    // 渐变色
    CAGradientLayer *gradient = [CAGradientLayer layer];
    gradient.frame = CGRectMake(0, 0, view.frame.size.width, view.frame.size.height);
    gradient.startPoint = CGPointMake(0, 0.5);
    gradient.endPoint = CGPointMake(1, 0.5);
    gradient.colors = [NSArray arrayWithObjects:
                       (id)fromColor.CGColor,
                       (id)toColor.CGColor,
                       nil];
    [[[view.layer sublayers] objectAtIndex:0]removeFromSuperlayer];
    [view.layer insertSublayer:gradient atIndex:0];
}
```
