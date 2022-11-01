# Overview

List of other Nodes. It has a single button for creating and adding a new Node to the list. And a button near every element to remove it. A supplier function must be specified to create new nodes in the list.


![elements_holder](https://user-images.githubusercontent.com/70916741/199343658-e256d2d2-71e7-4a19-8d04-d1d687038da4.png)

Creation of the ElementsHolder from the image above:
```java
var elementsHolder = new ElementsHolder<>(() -> {
            var node = new SearchComboBox<>(myClassList);
            node.setNameAndSearchBy(MyClass::getName);
            return node;
        });
```

