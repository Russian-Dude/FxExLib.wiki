# Overview

Extended version of JavaFx Combobox with the ability to filter dropdown elements by typed-in text. Also has a simpler way to convert elements to their string name without the need to manually customize the string converter.

![](images/searchcombobox.png)

# Methods

### setCollection
`setCollection (Collection<T> collection)`\
Set any collection (not necessary to be Observable collection)

### setSearchEnabled
`setSearchEnabled (boolean searchEnabled)`\
Set search function enabled\disabled. If disabled this widget will act as the default JavaFX Combobox.

### setSearchBy
`setSearchBy(Collection<Function<T, String>> functions)`\
`setSearchBy (Function<T, String> function, Function<T, String>... functions)`\
Specify one or more functions that will be used to convert elements of this ComboBox collection to String.
These Strings will be used to filter collection elements - if any of returned Strings does not contain a typed-in value then this element will be filtered out.
By default toString() is used.\
Example: `setSearchBy(Person::getName)` will filter persons by their name.

### setSearchByProperty
`setSearchByProperty(Collection<Function<T, ObservableValue<String>>> functions)`\
`setSearchByProperty(Function<T, ObservableValue<String>> function, Function<T, ObservableValue<String>>... functions)`\
Same as `setSearchBy` but with Observable String value.

### setNameBy
`setNameBy(Function<T, String> function)`\
Specify how elements will be named. One-liner method to be used instead of manually customizing string converter.\
If names are supposed to change in runtime, use `setSearchByProperty`.

### setSearchByProperty
`setSearchByProperty(Collection<Function<T, ObservableValue<String>>> function)`\
Same as `setNameBy` but using Observable String value guarantee that changes in those values will be immediately represented in ComboBox. 

### setNameAndSearchBy
`setNameAndSearchBy(Function<T, String> function)`\
Short way to call `setNameBy` and `setSearchBy` with the same argument.

### setNameAndSearchByProperty
`setNameAndSearchByProperty(Function<T, ObservableValue<String>> function)`\
Short way to call `setNameByProperty` and `setSearchByProperty` with the same argument.
