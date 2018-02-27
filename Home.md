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






