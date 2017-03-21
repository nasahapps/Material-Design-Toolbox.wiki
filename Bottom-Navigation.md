https://material.io/guidelines/components/bottom-navigation.html

The [`BottomNavigationView`](https://developer.android.com/reference/android/support/design/widget/BottomNavigationView.html) widget is part of the "design" support library:

`compile 'com.android.support:design:{latest_version}'`

## XML Attributes

|Attribute|Type|Java Method|Default Value|Description|
|:----:|:----:|:-----:|:-----:|:------|
|`itemIconTint`|Color|`setItemIconTintList(ColorStateList)`|R.attr.textColorSecondary|Set the tint which is applied to the menu items' icons
|`itemTextColor`|Color|`setItemTextColor(ColorStateList)`|R.attr.textColorSecondary|Set the colors to use for the different states (normal, selected, focused, etc.) of the menu item text
|`menu`|Menu|`inflateMenu(@MenuRes int)`|None|Menu resource to create tabs from

## How to Use

To set up tabs in the `BottomNavigationView`, create a menu resource file with three to five items:

```xml
res/menu/navigation_items.xml:
<menu xmlns:android="http://schemas.android.com/apk/res/android">
     <item android:id="@+id/action_search"
          android:title="@string/menu_search"
          android:icon="@drawable/ic_search" />
     <item android:id="@+id/action_settings"
          android:title="@string/menu_settings"
          android:icon="@drawable/ic_add" />
     <item android:id="@+id/action_navigation"
          android:title="@string/menu_navigation"
          android:icon="@drawable/ic_action_navigation_menu" />
</menu>
```

The `android:title` attribute will be the title of the tab and the `android:icon` attribute will be the icon of the tab. Be sure each item also has its `android:id` set to be able to be referred to later. 

Using this menu resource, you can set your tabs either in XML using the `app:menu` attribute:

```xml
<android.support.design.widget.BottomNavigationView
     xmlns:android="http://schemas.android.com/apk/res/android"
     xmlns:app="http://schemas.android.com/apk/res-auto"
     android:id="@+id/navigation"
     android:layout_width="match_parent"
     android:layout_height="56dp"
     android:layout_gravity="start"
     app:menu="@menu/navigation_items" />
```

or in Java:

```java
BottomNavigationView bottomNav = (BottomNavigationView) findViewById(R.id.navigation);
bottomNav.inflateMenu(R.menu.navigation_items);
```

To listen for tab clicks, you can use a `BottomNavigationView.OnNavigationItemSelectedListener` whenever a tab is selected and a `BottomNavigationView.OnNavigationItemReselectedListener` whenever a tab is re-selected. An example of an `OnNavigationItemSelectedListener`:

```java
bottomNav.setOnNavigationItemSelectedListener(new OnNavigationItemSelectedListener() {
        @Override
        public boolean onNavigationItemSelected(MenuItem item) {
            switch (item.getItemId()) {
                case R.id.item_one:
                    // Do something
                    return true;
                case R.id.item_two:
                    // Do something else
                    return true;
                . . .
                default:
                    return false;
            }
        }
}
```

Return `true` if you wish to display the selected item as selected, `false` if you want to cancel the selection.

## Material Design Toolbox Extras

To have the bottom nav bar hide when scrolling downwards and reappear when scrolling back up, use the
`ScrollDownBehavior` (part of the base module) when it is part of a `CoordinatorLayout`:

```xml
<android.support.design.widget.CoordinatorLayout
    xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    android:layout_width="match_parent"
    android:layout_height="match_parent">
    

    <android.support.v7.widget.RecyclerView
        android:id="@+id/recyclerView"
        android:layout_width="match_parent"
        android:layout_height="match_parent"/>
        

    <android.support.design.widget.BottomNavigationView
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:layout_gravity="bottom"
        app:layout_behavior="@string/mdt_scroll_down_behavior"
        app:menu="@menu/menu_of_items"/>
        

</android.support.design.widget.CoordinatorLayout>
```

The string resource to use is `R.string.mdt_scroll_down_behavior`.