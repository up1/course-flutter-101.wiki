# Flutter UI

## Basic of Widget tree
```
import 'package:flutter/material.dart';

void main() {
  runApp(const MyApp());
}

class MyApp extends StatelessWidget {
  const MyApp({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
        title: 'Flutter Tutorial',
        home: Scaffold(
          appBar: AppBar(
            title: const Text('Hello Flutter'),
          ),
          body: const Row(
            children: [
              Expanded(
                child: Text('Text 1', textAlign: TextAlign.center),
              ),
              Expanded(
                child: Text('Text 2', textAlign: TextAlign.center),
              ),
              Expanded(
                child: Text('Text 2', textAlign: TextAlign.center),
              ),
            ],
          ),
        ));
  }
}

```

## Get current size of screen
* MediaQuery
* Flexible

```
```
