# **SelectorView**

## **Description**

This library was developed for fast and easy build of a list of attributes for selection.

The main idea is to pass the values that you want to display to the user and get a callback with the selected attributes.

There many are options to use, like pre-selected attributes, multiple selection, search through the attributes and customise
the whole appearance. 

## **Installation**

In your root build.gradle file add jitpack:

```
allprojects {
    repositories {
        jcenter()
        maven { url 'https://jitpack.io' }
    }
}
```

In your app's project build.gradle file add dependency:
```
dependencies {
    compile 'com.github.emilioscy:SelectorView-Android:v0.1.0'
}
```

## **Main Functionalities**
 1. ObjectSelectorBuilder
 2. ValuesSelectorBuilder
 3. SelectorView
 
### 1. ObjectSelectorBuilder
![Test](https://github.com/emilioscy/SelectorView-Android/blob/master/object_selector.gif)

With this functionality, you can start activity for result and show the objects you want like this :

```
public void startActivityForResult(View view) {
        ObjectSelectorBuilder.with(this)
                .setClass(MyObject.class)
                .multipleSelection()
                .setSelectedObjects(getSelectedObjects())
                .startActivityForResult(this, getSelectorAttrsForActivitySearch());
}
```

The first argument ```.with(this)``` is callback of class `OnObjectSelectorListener` which implements three functions.

```
   @Override
    public void onObjectClick(long id) {
    }

    @Override
    public void onObjectsSelected(List<Long> selectedIds) {
    }

    @Override
    public void onObjectsUpdated(List<Long> selectedIds) {
    }
```

The second argument is the object class (MyObject) for this case, which must extend the class `SelectorDataGetter<T>`, where T is the MyObject.






