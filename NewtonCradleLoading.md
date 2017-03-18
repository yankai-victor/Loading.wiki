NewtonCradleLoading
====
[What is Newton's Cradle?](https://en.wikipedia.org/wiki/Newton%27s_cradle)

And the effect is here

![](https://github.com/yankai-victor/Loading/blob/master/images/NewtonCradleLoading.gif)

Usage
=======
Add NewtonCradleLoading to your xml.
```
  <com.victor.loading.newton.NewtonCradleLoading
        android:id="@+id/newton_cradle_loading"
        android:layout_width="wrap_content"
        android:layout_height="150dp"/>


```

When start() is called, the animation will start.

When stop() is called, the animation will stop.


  ## Example Java code
`NewtonCradleLoading   newtonCradleLoading;                                          
 newtonCradleLoading = (NewtonCradleLoading)findViewById(R.id.newton_cradle_loading); 
 newtonCradleLoading.start(); 
 newtonCradleLoading.setLoadingColor(R.color.colorPrimary);`

