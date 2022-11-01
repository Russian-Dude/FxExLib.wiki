# Overview

List of elements that can be added/removed from the UI. Every element is wrapped in the specified node that can contain additional information and/or properties. There are several types of predefined wrappers for some common use cases. Containers with these wrappers can be created using a builder. Also, every element has a search button close to the wrapper that opens a search window.

# Simple

![selector_container_simple](https://user-images.githubusercontent.com/70916741/199350516-3669fdee-2285-4988-89ab-097fe4058745.png)

Contains only elements without additional properties. The wrapper for elements is a [SearchComboBox](https://github.com/Russian-Dude/FxExLib/wiki/SearchComboBox). To start building a new simple container, call `SelectorContainer.simple(myListOfElements)`.

Builder methods:
* `disableSearch()` - disable search of SearchComboBoxes and search window
* `setUnique(boolean value)` - if false, the container can have multiple equal elements. Default is true
* `nameBy((Function<T, String> function))` - how elements will be named in combo boxes and inside the search window
* `nameByProperty(Collection<Function<T, ObservableValue<String>>> function)` - same as nameBy but with Observable String value
* `searchBy(Function<T, String> function)` - a string that will be compared against to search an element in combo boxes and inside the search window. Default is `toString`. Multiple functions can be passed
* `searchByProperty(Function<T, ObservableValue<String>> function)` - same as searchBy but with Observable String value
* `addOption(Consumer<E> option)` - a function that will be applied to every created wrapper
* `get()` - construct new SelectorContainer
