# Overview

Extended version of JavaFx Combobox with the ability to filter dropdown elements by typed-in text. Also has a simpler way to convert elements to their string name without the need to manually customize the string converter.

![](images/searchcombobox.png)

# Methods

### `setCollection (Collection<T> collection)`
Set any collection (not necessary to be Observable collection)

### `setSearchEnabled (boolean searchEnabled)`
Set search function enabled\disabled. If disabled this widget will act as the default JavaFX Combobox.

### `setSearchBy(Collection<Function<T, String>> functions)`
Also `setSearchBy (Function<T, String> function, Function<T, String>... functions)`\
Specify one or more functions that will be used to convert elements of this ComboBox collection to String.
These Strings will be used to filter collection elements - if any of returned Strings does not contain a typed-in value then this element will be filtered out.
By default toString() is used.\
Example: `setSearchBy(Person::getName)` will filter persons by their name.

### `setSearchByProperty(Collection<Function<T, ObservableValue<String>>> functions)`
Also `setSearchByProperty(Function<T, ObservableValue<String>> function, Function<T, ObservableValue<String>>... functions)`\
Same as `setSearchBy` but with Observable string value.
