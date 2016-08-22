## UITabBar设置相关
### 1.UITabBar设置点击图片和未点击图片
这个iOS7以后才有的</br>
`- (instancetype)initWithTitle:(nullable NSString *)title image:(nullable UIImage *)image selectedImage:(nullable UIImage *)selectedImage
`

这个是以前的方法，在iOS7之后被弃用，我的建议是用第一个</br>
`- (void)setFinishedSelectedImage:(nullable UIImage *)selectedImage withFinishedUnselectedImage:(nullable UIImage *)unselectedImage`

### 2.设置图片为原本的颜色
当我们设置好tabbar的图片以后，会发现，图片的颜色不对，系统默认给图片加上了灰色，选中后是蓝色，我们设置的自己的图就没用了。</br>
在上个方法中，传递image实例前先执行下面的代码，就可以避免图片颜色被系统默认的覆盖。</br>
`[image imageWithRenderingMode:UIImageRenderingModeAlwaysOriginal]`

### 3.设置选中和未选中字体颜色
和图片一样，字体颜色也是默认灰色，选中时为蓝色，下面是自定义颜色的方法

**未选中状态**</br>
` [[UITabBarItem appearance] setTitleTextAttributes:@{ NSForegroundColorAttributeName:[UIColor colorWith256Red:72 green:96 blue:109]} forState:UIControlStateNormal];`

**选中状态**</br>
` [[UITabBarItem appearance] setTitleTextAttributes:@{ NSForegroundColorAttributeName:[UIColor colorWith256Red:67 green:148 blue:210]} forState:UIControlStateSelected];`

### 4.设置TabBar Push后隐藏
这个需求比较常见了，方法也很简单的，就是在你push下一个controller之前，设置他的一个属性</br>
例：</br>
```
xxxVC *vc = [[xxxVC alloc] init];
vc.hideBottomBarWhenPushed = YES;
[self.navigationController pushViewController:vc animated:YES];
```
push出下一个vc之后，tabBar会自动隐藏，pop回来时，tabBar会自动出现
