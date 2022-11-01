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

# With text field

![selector_container_with_text_field](https://user-images.githubusercontent.com/70916741/199359280-d31ac04b-56e8-4d50-89c6-ab137dee114a.png)

Same as [simple container](https://github.com/Russian-Dude/FxExLib/wiki/SelectorContainer#simple) but with an additional text field. To start building a new container, call `SelectorContainer.withTextField(myListOfElements)`.

Builder methods:
* All methods from the [simple container](https://github.com/Russian-Dude/FxExLib/wiki/SelectorContainer#simple) builder
* `sizePercentages(double comboBox, double textField)` - relative sizes of combo boxes to text fields

# With percents

![selector_container_with_percents](https://user-images.githubusercontent.com/70916741/199360431-59a20476-42d6-4845-9ad5-cfca49d389ff.png)

Same as [with text field](https://github.com/Russian-Dude/FxExLib/wiki/SelectorContainer#with-text-field) but the text fields always have a `%` sign and only numbers are available to type in. Also, wrappers have `getPercents` and `getCoefficient` methods.

# 
