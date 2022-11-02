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

Same as [with text field](https://github.com/Russian-Dude/FxExLib/wiki/SelectorContainer#with-text-field) but the text fields always have a `%` sign and only numbers are available to type in. Also, wrappers have `getPercents` and `getCoefficient` methods. To start building a new container, call `SelectorContainer.withPercents(myListOfElements)`.

# With auto-completion text field

![selector_container_with_auto_text_field](https://user-images.githubusercontent.com/70916741/199361918-cd1aa130-75aa-45b0-bc72-62627dd32f1f.png)

Same as [with text field](https://github.com/Russian-Dude/FxExLib/wiki/SelectorContainer#with-text-field) but instead of regular `TextField` uses [AutocompletionTextField](https://github.com/Russian-Dude/FxExLib/wiki/AutocompletionTextField). To start building a new container, call `SelectorContainer.withAutocompletionTextField(myListOfElements, myListOfAutocompletion)`.

Builder methods:
* All methods from the [simple container](https://github.com/Russian-Dude/FxExLib/wiki/SelectorContainer#simple) builder
* All methods from the [container with text fields](https://github.com/Russian-Dude/FxExLib/wiki/SelectorContainer#with-text-field) builder
* `textFieldType(AutocompletionTextField.Type type)` - should autocompletion complete every word or full string and how (see [AutocompletionTextField](https://github.com/Russian-Dude/FxExLib/wiki/AutocompletionTextField))
* `wordsDelimiter(String regex)` - delimiter for words if textFieldType equals `WORDS`
* `textFieldNameBy(Function<V, String> function)` - function to convert autocompletion list to string (see [AutocompletionTextField](https://github.com/Russian-Dude/FxExLib/wiki/AutocompletionTextField))
* `textFieldNameByProperty(Function<V, ObservableValue<String>> function)` - same as textFieldNameBy but with Observable String value
* `textFieldDescription(Function<V, String> function)` - adds a description to every element in the auto-completion popup (see [AutocompletionTextField](https://github.com/Russian-Dude/FxExLib/wiki/AutocompletionTextField))
* `textFieldDescriptionByProperty(Function<V, ObservableValue<String>> function)` - same as textFieldDescription but with Observable String value

# With two Combo Boxes

![selector_container_two_combo_boxes](https://user-images.githubusercontent.com/70916741/199364100-1bb447af-9d11-4689-b2c5-e3e1a7ab61ba.png)

Same as [simple container](https://github.com/Russian-Dude/FxExLib/wiki/SelectorContainer#simple) but with an additional [SearchComboBox](https://github.com/Russian-Dude/FxExLib/wiki/SearchComboBox). To start building a new container, call `SelectorContainer.withTwoComboBoxes(myMainListOfElements, secondCollection)`.

Builder methods:
* All methods from the [simple container](https://github.com/Russian-Dude/FxExLib/wiki/SelectorContainer#simple) builder
* All methods from the [simple container](https://github.com/Russian-Dude/FxExLib/wiki/SelectorContainer#simple) builder with "secondBox" prefix
* `sizePercentages(double mainBox, double secondBox)` - relative sizes of combo boxes to each other

# With properties window

![selector_container_with_properties_window](https://user-images.githubusercontent.com/70916741/199365027-7bfaea25-af24-4f27-819d-b3a7c2da46b6.png)

Same as [simple container](https://github.com/Russian-Dude/FxExLib/wiki/SelectorContainer#simple) but with an additional button to open a new window. To start building a new container, call `SelectorContainer.withPropertiesWindow(myListOfElements, propertiesNodeSupplier)`.

Builder methods:
* All methods from the [simple container](https://github.com/Russian-Dude/FxExLib/wiki/SelectorContainer#simple) builder
* `propertiesButtonOptions(Consumer<Button> customize)` - a function that will be applied to the properties button of every created wrapper
* `stageOptions` and `stageStyle` - customize properties window

# With custom wrapper

To create a custom wrapper implement the `SelectorElementNode` interface. Wrapper also must extend `Node`.
To create SelectorContainer with a custom wrapper simply call the constructor and pass the elements list and the supplier function that will be used to create your custom element wrappers.