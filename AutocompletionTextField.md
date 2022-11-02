# Overview

Extended version of the JavaFX TextField with the ability to autocomplete text.

![autocompletion_text_field](https://user-images.githubusercontent.com/70916741/199366857-f296c308-0da0-4110-9b07-b6dcfd1a84ca.png)

# Creating text field and providing auto-completion options
To create a new AutocompletionTextField pass a collection that will form autocompletion strings to the constructor. This collection does not have to contain strings - by default `toString` method will be used to obtain a string from the object. This can be changed using `setNameBy(Function<T, String> elementNameFunction)` method. Alternatively, `setNameByProperty(Function<T, ObservableValue<String>> elementNameFunction)` method can be used.

# Applying descriptions
A function that will form descriptions can be set. The description will be shown in the popup next to the autocompletion option, separated by whitespace.
* `setElementDescriptionFunction(Function<T, String> elementDescriptionFunction)`
* `setElementDescriptionByPropertyFunction(Function<T, ObservableValue<String>> elementDescriptionFunction)`
 
In the image above the description function is set as follows:
```java
autocompletionTextField.setElementDescriptionFunction(t -> "(" + t.getValue() + ")");
```

# Autocompletion types
There are 3 autocompletion types:
* `WORDS` - autocompletion will try to complete every word. Words delimiter can be set using `setWordsDelimiter(String regex)` method. Whitespace is the default.
* `FULL_STRING_STARTS_WITH` - autocompletion will try to complete the full string in the text field by checking autocompletion options to see if they start with typed-in text
* `FULL_STRING_CONTAINS` - autocompletion will try to complete the full string in the text field by checking autocompletion options to see if they contain typed-in text

