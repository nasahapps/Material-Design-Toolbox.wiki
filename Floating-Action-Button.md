https://material.io/guidelines/components/buttons-floating-action-button.html

The [`FloatingActionButton`](https://developer.android.com/reference/android/support/design/widget/FloatingActionButton.html) widget is part of the "design" support library:

`compile 'com.android.support:design:{latest_version}'`

# XML Attributes

|Attribute|Type|Java Method|Default Value|Description|
|:----:|:----:|:-----:|:-----:|:------|
|`elevation`|Dimension|`setCompatElevation(float)`|0dp|Sets the view elevation
|`backgroundTint`|Color|`setBackgroundColor(int)` or `setBackgroundTintList(ColorStateList)`|R.attr.colorAccent|Sets the background color
|`backgroundTintMode`|Enum|`setBackgroundTintMode(PorterDuff.Mode)`|null|Specifies the blending mode used to apply the background tint
|`rippleColor`|Color|`setRippleColor(@ColorInt int)`|Black|Sets the ripple color
|`fabSize`|Enum|`setSize(int)`|SIZE_AUTO|Sets the size. Can be one of SIZE_AUTO, SIZE_MINI, or SIZE_NORMAL
|`borderWidth`|Dimension| |0dp|Sets the border width for the background drawable
|`pressedTranslationZ`|Dimension| |0dp|Sets the translationZ animation value for when button is in a pressed state
|`useCompatPadding`|Boolean|`setUseCompatPadding(boolean)`|false|Sets whether the FAB should add inner padding on API 21+ to ensure consistent dimensions on all versions of Android

# How to Use

