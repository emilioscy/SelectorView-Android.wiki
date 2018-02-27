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

The second argument is the object class (MyObject) for this case, which must extend the abstract class `SelectorDataGetter<T>`, where T is the MyObject. The class implements three methods as you can see below. 
1) getDisplayName()
2) getModelId()
3) getData()

The first one is the variable which is going to be displayed on the adapter. The second is the unique id of the object, 
which is going to return as a result at the end, or even pre select specific objects. The getData methods get as argument a list of type `T`, in this case `List<MyObject>` which are the data of the adapter. This list can be loaded from the database usually and it is executed asynchronously (for this example i created dummy data).

_Note: Empty constructor is needed._

```
public class MyObject extends SelectorDataGetter<MyObject> {

    String name;
    long id;

    public MyObject() {
    }

    public MyObject(String s, long x) {
        this.id = x;
        this.name = s;
    }

    @Override
    public String getDisplayName() {
        return name;
    }

    @Override
    public Long getModelId() {
        return id;
    }

    @Override
    public List<MyObject> getData() {
        return createData();
    }

    private List<MyObject> createData() {
        List<MyObject> list = new ArrayList<>();
        for (int x = 0; x < 20; x++) {
            list.add(new MyObject(("Model : " + x), x));
        }
        return list;
    }
}
```

Next we have `.multipleSelection()`. This indicates that the user has the option to select multiple objects. If there are preselected objects then call `.setSelectedObjects(x)`, where x may be `long selectedObject` or `List<Long> selectedObjects` or `Long... selectedValues`. You cannot set multiple preselected objects without using `.multipleSelection()` but you can use it vise versa.

Then we have to call startActivityForResult to show the selector passing as first argument the instance of the activity or fragment . If you want to customise the selector the use the builder `SelectorActivityAttributes` as a second argument like the example below, otherwise pass null.

```
private SelectorActivityAttributes getSelectorAttrsForActivity() {
        return SelectorActivityAttributes.instance()
                .setTextNormalColor(R.color.black)
                .setNormalTickColor(R.color.black)
                .setBackArrowColor(R.color.blue)
                .enableSelectedItemsCount()
                .setTextMarginStartPercent(0.04f)
                .setTickMarginEndPercent(0.96f);
    }
```

This are all the attributes that can be used to customise the selector.
**Table 1**
| Attribute         | Type                | Description  |
| -------------     |:-------------:      | -----:       |
| setActivityTheme  |int @StyleRes            |Activity for result theme|
| setToolbarColor   |int @ColorRes            | ToolBar color        |
| setTitleText     | int @StringRes           | Title       |
| setTitleTextSize  | int @DimenRes           | Title text size       |
| setTitleTextColor     | int @ColorRes           | Title text color      |
| setDoneButtonText     | int @StringRes           | Done button text       |
| setDoneButtonTextSize     | int @DimenRes           | Done button text size       |
| setDoneButtonTextColor     | int @ColorRes           | Done button text color       |
| setDoneDrawable     | int @DrawableRes           | Uses drawable instead of done button|
| setClearButtonText     | int @StringRes           | Clear button text       |
| setClearButtonTextSize     | int @DimenRes           | Clear button text size       |
| setClearButtonTextColor     | int @ColorRes           | Clear button text color       |
| setClearDrawable     | int @DrawableRes           | Uses drawable instead of clear button|
| setBackArrowColor     | int @ColorRes           | Home button tint color       |
| enableSelectedItemsCount     |            | Enables the selected objects count        |

You can also edit the list item of the adapter using the following attributes :

**Table 2**
| Attribute         | Type                | Description  |
| -------------     |:-------------:      | -----:       |
| setListItemHeight  |int @DimenRes            |Single adapter item height|
| setTextNormalColor   |int @ColorRes            | Normal text color       |
| setTextSelectedColor     | int @ColorRes           | Selected text color       |

| setTitleTextSize  | int @DimenRes           | Title text size       |
| setTitleTextColor     | int @ColorRes           | Title text color      |
| setDoneButtonText     | int @StringRes           | Done button text       |
| setDoneButtonTextSize     | int @DimenRes           | Done button text size       |
| setDoneButtonTextColor     | int @ColorRes           | Done button text color       |
| setDoneDrawable     | int @DrawableRes           | Uses drawable instead of done button|
| setClearButtonText     | int @StringRes           | Clear button text       |
| setClearButtonTextSize     | int @DimenRes           | Clear button text size       |
| setClearButtonTextColor     | int @ColorRes           | Clear button text color       |
| setClearDrawable     | int @DrawableRes           | Uses drawable instead of clear button|
| setBackArrowColor     | int @ColorRes           | Home button tint color       |
| enableSelectedItemsCount     |            | Enables the selected objects count        |








