CVDisplayLink 的创建：

```Objective-C
CVDisplayLinkRef displayLink;
CGDirectDisplayID displayID = CGMainDisplayID();
CVReturn error = CVDisplayLinkCreateWithCGDisplay(displayID, &displayLink);
if (error == kCVReturnSuccess) {
    CVDisplayLinkSetOutputCallback(displayLink, renderCallback, (__bridge void*)self);
    CVDisplayLinkStart(displayLink);
}
```

回调函数的定义：

```Objective-C
static CVReturn renderCallback(CVDisplayLinkRef displayLink,
                               const CVTimeStamp *inNow,
                               const CVTimeStamp *inOutputTime,
                               CVOptionFlags flagsIn,
                               CVOptionFlags *flagsOut,
                               void *displayLinkContext) {
    return kCVReturnSuccess;
}
```

此外还有两个控制生命周期的函数：

`CVDisplayLinkStop`

`CVDisplayLinkRelease`
