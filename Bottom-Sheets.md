https://material.io/guidelines/components/bottom-sheets.html

Bottom sheets are part of the "design" support library:

`compile 'com.android.support:design:{latest_version}'`

However, this library provides helper methods for bottom sheets as well:

`compile 'com.github.nasahapps.Material-Design-Toolbox:bottomsheets:{latest_version}'`

Bottom sheets are provided by the `design` module in the support library, by the use of [BottomSheetDialog](https://developer.android.com/reference/android/support/design/widget/BottomSheetDialog.html),
[BottomSheetDialogFragment](https://developer.android.com/reference/android/support/design/widget/BottomSheetDialogFragment.html),
or with your own custom View in a CoordinatorLayout using a [BottomSheetBehavior](https://developer.android.com/reference/android/support/design/widget/BottomSheetBehavior.html).

# BottomSheetBehavior XML Attributes

|Attribute|Type|Java Method|Default Value|Description|
|:----:|:----:|:-----:|:-----:|:------|
|`behavior_hideable`|Boolean|`setHideable(boolean)`|false|Sets whether the bottom sheet can hide when it is swiped down
|`behavior_peekHeight`|Dimension|`setPeekHeight(int)`|BottomSheetBehavior.PEEK_HEIGHT_AUTO (peek at the 16:9 ratio keyline of its parent)|Sets the height of the bottom sheet when it is collapsed
|`behavior_skipCollapsed`|Boolean|`setSkipCollapsed(boolean)`|false|Sets whether the bottom sheet should skip the collapsed state when it is being hidden after it is expanded once

# How to Use

## BottomSheetDialog

BottomSheetDialogs are used in the same way as regular [Dialogs](https://developer.android.com/reference/android/app/Dialog.html):

```java
BottomSheetDialog dialog = new BottomSheetDialog(context);
dialog.setContentView(R.layout.your_view_layout);
dialog.show();
```

When shown, it'll automatically appear at the bottom of your screen.

## BottomSheetDialogFragment

BottomSheetDialogFragments are used in the same way as regular [DialogFragments](https://developer.android.com/reference/android/support/v4/app/DialogFragment.html):

```java

public class CustomBottomSheetDialogFragment extends BottomSheetDialogFragment {
    
    @Override
    public Dialog onCreateDialog(Bundle savedInstanceState) {
        Dialog dialog = super.onCreateDialog(savedInstanceState);
        dialog.setContentView(R.layout.your_view_layout);
        return dialog;
    }

}

// Elsewhere
BottomSheetDialogFragment dialogFragment = new BottomSheetDialogFragment();
dialogFragment.show(getSupportFragmentManager(), tag);
```

Using a DialogFragment over a regular Dialog is usually most beneficial on rotation. Regular Dialogs will disappear on rotation; DialogFragments remain on screen after rotation.

## BottomSheetBehavior

A BottomSheetBehavior is a layout behavior used for child views in a CoordinatorLayout:

```xml
<android.support.design.widget.CoordinatorLayout
    xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    android:layout_width="match_parent"
    android:layout_height="match_parent">
    

    <FrameLayout
        android:id="@+id/contentView"
        android:layout_width="match_parent"
        android:layout_height="match_parent"/>
        

    <FrameLayout
        android:id="@+id/bottomSheet"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:visibility="gone"
        app:layout_behavior="@string/bottom_sheet_behavior"
        app:behavior_hideable="true"
        app:behavior_peekHeight="60dp"
        app:behavior_skipCollapsed="true"/>
        

</android.support.design.widget.CoordinatorLayout>
```

Using a BottomSheetBehavior allows you to have any view have the same visual properties as a BottomSheetDialog or BottomSheetDialogFragment but with further customization.

You can also listen for callbacks for views with a BottomSheetBehavior:

```java
BottomSheetBehavior behavior = BottomSheetBehavior.from(view);
behavior.setBottomSheetCallback(new BottomSheetCallback() {
    
    /**
     * Called when the bottom sheet is being dragged
     *
     * The slideOffset is a value between -1 and 1, where:
     * -1 means bottomSheet is fully hidden
     * 0 means bottomSheet is at the collapsed height
     * 1 means bottomSheet is fully expanded
     */
    @Override
    public void onSlide(View bottomSheet, float slideOffset) {}

    /**
     * Called when the bottom sheet changes its state
     *
     * The newState is one of the following:
     * BottomSheetBehavior.STATE_COLLAPSED: bottomSheet is collapsed
     * BottomSheetBehavior.STATE_DRAGGING: bottomSheet is being dragged
     * BottomSheetBehavior.STATE_EXPANDED: bottomSheet is expanded
     * BottomSheetBehavior.STATE_HIDDEN: bottomSheet is hidden
     * BottomSheetBehavior.STATE_SETTLING: bottomSheet is settling
     */
    @Override
    public void onStateChanged(View bottomSheet, int newState) {}

});
```

# Material Design Toolbox Extras

This library provides a utils class that will create [a single-choice list styled as a BottomSheetDialog](https://developer.android.com/guide/topics/ui/dialogs.html#AddingAList)
in a similar fashion to how you can already create a single-choice Dialog.

For example, the following code will create and show a BottomSheetDialog with a title and its items aligned in a grid.

```java
new BottomSheetDialogBuilder(context, useGrid)
        .setTitle(title)
        .setItems(items, onClickListener)
        .show();
```

When initializing the `BottomSheetDialogBuilder`, you pass in a `Context` and whether you want the items to be laid
out in a list or in a grid.

The type of item the BottomSheetDialogBuilder accepts is a `BottomSheetItem`, which takes a `CharSequence` title and a `Drawable` icon.
You can also pass in a menu resource instead:

`builder.setItems(R.menu.bottom_sheet, listener)`

The item click listener is very similar to the standard Dialog's OnClickListener:

`void onClick(DialogInterface dialog, int position, int itemId);`

In the `onClick` callback, if you passed in a menu resource instead of a list of items, you can use `itemId`
to refer to the selected item's menu id you set in XML. Else, use `position` for the item's list position.

If you want the icons to all be tinted a certain color, you can use `builder.setIconTint(colorInt)`. Also
you can use `builder.create()` to build the Dialog but not show it yet in case you want to alter the
Dialog any further.