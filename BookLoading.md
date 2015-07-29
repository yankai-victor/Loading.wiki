BookLoading
====

BookLoading looks like a book.

Supported on API Level 11 and above.

The idea was inspired by this gif in [Dribbble](https://dribbble.com/shots/2086544-Book-Loading-AEP).

![](https://github.com/yankai-victor/Loading/blob/master/images/book_loading_dribbble.gif)


And the effect is here

![](https://github.com/yankai-victor/Loading/blob/master/images/BookLoading.gif)

Usage
=======
Add RingButton to your xml.
```
  <com.victor.loading.book.BookLoading
        android:id="@+id/bookloading"
        android:layout_width="150dp"
        android:layout_height="100dp"
        app:loading_width="5dp"
        android:layout_centerInParent="true"/>

```

When start() is called, the animation will start.

When stop() is called, the animation will stop after the animation is finished.