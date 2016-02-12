## ShaderTransitionView.EffectDOORWAY

![ShaderTransitionView.EffectDOORWAY](https://img-fotki.yandex.ru/get/3114/603575.21/0_d349e_72d280dd_orig)

```QML
STView {
    transition: ShaderTransitionView.EffectDOORWAY
    transitionOptions: { "forward":true, "reflection":0.4, "perspective":0.4, "depth":2 }
}
```

Options:
* *bool* **forward** - the option defines a direction of animation which will be applied. The default value is *true*.
* *real* **reflection** - the option defines how intensively the reflection is. The default value is *0.4*.
* *real* **perspective** - the option defines how much the foreground view has a perspective effect when it's opening. The closer the value to zero the less the perspective effect is. The default value is *0.4*.
* *real* **depth** - the option defines how deep one goes away back replacing by the next one. The default value is *2*.