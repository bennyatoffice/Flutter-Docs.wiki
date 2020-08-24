### What is the use of the Provider package?

It's used for state management in Flutter. The provider is a widget that keeps track of Class.

### Where is the parent widget placed?
If there are to widgets that need to communicate or share a state, the parent provider is placed on the nearest ancestor widget.

Provider version when writing the doc. provider 4.3.2+1

## Types of provider widgets

### 1. ChangeNotifierProvider()

**Class that is tracked by the provider**
```
import 'package:flutter/cupertino.dart';
import 'package:flutter/foundation.dart';

class Counter with ChangeNotifier {
  int value = 0;

  void incrementNumber() {
    value++;
    notifyListeners();
  }
}
```


***

**Using parent class**
```
ChangeNotifierProvider<Class>(
   create: (_) => Class(),
   child: MyHomePage(title: 'Flutter Demo Home Page'),
),
```
**Lister**
```
final counter = Provider.of<Counter>(context, listen: false);
```
listen : false if used so that the entire widget dont rebuild everytime there is change in the class

**Consumer**
```
Consumer<Class>(
  builder: (_, class, __) => Text(
    '${class.value}',
  style: Theme.of(context).textTheme.headline4,
  ),
),
```
 