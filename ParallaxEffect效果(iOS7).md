## ParallaxEffect效果(iOS7)

### 添加
```
if (_enabledParallaxEffect && NSClassFromString(@"UIInterpolatingMotionEffect"))
{
    UIInterpolatingMotionEffect *effectHorizontal = [[UIInterpolatingMotionEffect alloc] initWithKeyPath:@"position.x" type:UIInterpolatingMotionEffectTypeTiltAlongHorizontalAxis];
    UIInterpolatingMotionEffect *effectVertical = [[UIInterpolatingMotionEffect alloc] initWithKeyPath:@"position.y" type:UIInterpolatingMotionEffectTypeTiltAlongVerticalAxis];
    [effectHorizontal setMaximumRelativeValue:@(20.0f)];
    [effectHorizontal setMinimumRelativeValue:@(-20.0f)];
    [effectVertical setMaximumRelativeValue:@(50.0f)];
    [effectVertical setMinimumRelativeValue:@(-50.0f)];
    [self.containerView addMotionEffect:effectHorizontal];
    [self.containerView addMotionEffect:effectVertical];
}
```

### 取消
```
if (_enabledParallaxEffect && NSClassFromString(@"UIInterpolatingMotionEffect"))
{
    [self.containerView.motionEffects enumerateObjectsUsingBlock:^(id obj, NSUInteger idx, BOOL *stop) {
        [self.containerView removeMotionEffect:obj];
    }];
}

```

