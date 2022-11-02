# Overview

List View that can be filtered with complex filtering by linking with other nodes. Also, complex tooltips for each element of the ListView can be set.

The naming of elements represented in the list view can be set by passing a function to the `setNameBy` or `setNameByProperty` methods. The default naming function is `Object::toString`.

By default, there is a TextField at the top of the list. Input text of this text field is used to filter the list, applying one or more search functions on elements of the list. Search can be configured with the `setSearchBy` or `setSearchByProperty` methods. The default naming function is `Object::toString`. The text field can be disabled with the `setHasSearchTextField` method.

# Linking with other nodes

To link a Control, the instance of the Control and a linking function should be passed to the `addSearchOption` or `setSearchOptions` methods. The type of the value returned by the function and the type of the Control determine how filtering will work. Also, filtering can be set by passing a custom Predicate to the `addSearchOptions` method. 

Filtering can be configured automatically with the `addNodeAndAutoLinkControls` method.

### TextInputControl
* If the linked function returns a Collection, SearchPane checks if collection values after applying `toString` to them contain the text of the control.
* If the function returns a number, SearchPane checks if the text field can be parsed and if is it equal to the returned number value.
* If the function returns any other type, SearchPane checks if returned by the function value, after applying `toString` is equal to the text of the control.

### ComboBox, ChoiceBox, Spinner
* If the linked function returns a Collection, SearchPane checks if the collection contains a selected value.
* Else checks if the function return value equals the selected value.

### CheckBox
* If the linked function returns a boolean value, SearchPane checks if this boolean is equal to the `isSelected` of the check box.
* If the linked function returns null, the result will be true.
* If the function returns any other type, SearchPane checks if returned by the function value, after applying `toString` is equal to the text of the control.

### RadioButton
Same as CheckBox but filtering happens only when RadioButton is selected.

### SelectorContainer
* If the linked function returns a Collection, SearchPane checks if this collection contains all selected elements from the [SelectorContainer](https://github.com/Russian-Dude/FxExLib/wiki/SelectorContainer).
* Else checks if SelectorContainer selected elements contain the return value.

# Tooltips of the elements
Elements of the List View can have custom tooltips. They can be set with the `setPopupFunction` method or by using a popup builder. Customizing tooltips with a builder is preferred and more performant way.