# Workshop with MVVM (Model-View-ViewModel)
* Model = data
* View = UI for display
* ViewModel = States of View

## Step 1 :: Create project
```
$flutter create mycart
```

**Dependencies**
* Provider to manage state
* cached_network_image to load and cached image from network

```
$flutter pub add provider
$flutter pub add cached_network_image
```

## Step 2 :: Feature 1 => List of products
* create folder `products`
  * view => screen/product_list_screen.dart
  * view => widget/product_item_widget.dart
  * view => widget/cart_counter_widget.dart
  * model => product.dart

**File `product_list_screen.dart`**
```
import 'package:flutter/material.dart';
import 'package:mycart/product/view/widget/cart_counter_widget.dart';
import 'package:mycart/product/view/widget/product_item_widget.dart';
import 'package:mycart/router.dart';

class ProductScreen extends StatefulWidget {
  const ProductScreen({super.key});

  @override
  ProductScreenState createState() => ProductScreenState();
}

class ProductScreenState extends State<ProductScreen> {
  @override
  Widget build(BuildContext context) {
    var screenSize = MediaQuery.of(context).size;
    return Scaffold(
      appBar: AppBar(
        backgroundColor: Colors.white,
        toolbarHeight: 50,
        actions: [
          InkWell(
            key: Key("cart"),
            onTap: () {
              // Use app router to navigate to cart screen
              Navigator.push(
                context,
                AppRouter.generateRoute(
                  RouteSettings(name: AppRouter.cartRoute),
                ),
              );
            },
            child: Padding(
              padding: const EdgeInsets.only(
                left: 0,
                right: 15,
                top: 8,
                bottom: 8,
              ),
              child: Stack(
                children: [
                  Align(
                    alignment: Alignment.bottomCenter,
                    child: Icon(
                      Icons.shopping_cart_rounded,
                      color: Colors.blue,
                      size: 25,
                    ),
                  ),
                  Positioned(
                    top: 0,
                    left: 0,
                    right: 0,
                    child: CartCounter(
                      count: "0",
                    ), // Implement the CartCounter with state management
                  ),
                ],
              ),
            ),
          ),
        ],
        leading: Padding(
          padding: const EdgeInsets.all(8.0),
          child: Icon(Icons.menu_rounded, color: Colors.blue, size: 25),
        ),
        title: Center(
          child: Text("Product Listing", style: TextStyle(color: Colors.blue)),
        ),
      ),
      body: SafeArea(
        child: SingleChildScrollView(
          child: Container(
            margin: EdgeInsets.symmetric(vertical: 10),
            height: 200,
            child: ListView.builder(
              scrollDirection: Axis.horizontal,
              itemCount: products.length,
              itemBuilder:
                  (context, index) => ProductItem(
                    screenSize: screenSize,
                    image: products[index]["image"] ?? "",
                    itemName: products[index]["name"] ?? "",
                  ),
            ),
          ),
        ),
      ),
    );
  }
}

// Mock data for testing
final products = [
  {
    "name": "Essence Mascara Lash Princess",
    "image":
        "https://cdn.dummyjson.com/products/images/beauty/Essence%20Mascara%20Lash%20Princess/thumbnail.png",
  },
  {
    "name": "yeshadow Palette with Mirror",
    "image":
        "https://cdn.dummyjson.com/products/images/beauty/Eyeshadow%20Palette%20with%20Mirror/thumbnail.png",
  },
  {
    "name": "Powder Canister",
    "image":
        "https://cdn.dummyjson.com/products/images/beauty/Powder%20Canister/thumbnail.png",
  },
  {
    "name": "Red Lipstick",
    "image":
        "https://cdn.dummyjson.com/products/images/beauty/Red%20Lipstick/thumbnail.png",
  },
  {
    "name": "Red Nail Polish",
    "image":
        "https://cdn.dummyjson.com/products/images/beauty/Red%20Nail%20Polish/thumbnail.png",
  },
  {
    "name": "Calvin Klein CK One",
    "image":
        "https://cdn.dummyjson.com/products/images/fragrances/Calvin%20Klein%20CK%20One/thumbnail.png",
  },
];
```

**File `product_item_widget.dart`**
```
import 'package:cached_network_image/cached_network_image.dart';
import 'package:flutter/material.dart';

class ProductItem extends StatelessWidget {
  const ProductItem({
    super.key,
    required this.screenSize,
    required this.image,
    required this.itemName,
  });

  final Size screenSize;
  final String image, itemName;

  @override
  Widget build(BuildContext context) {
    return Container(
      margin: EdgeInsets.all(10),
      height: screenSize.height * 0.2,
      width: screenSize.width * 0.3,
      decoration: BoxDecoration(
        color: Colors.white,
        borderRadius: BorderRadius.circular(15),
        boxShadow: [
          BoxShadow(
            color: const Color.fromRGBO(33, 150, 243, 0.3),
            offset: Offset(0, 0),
            blurRadius: 3,
            spreadRadius: 3,
          ),
        ],
      ),
      child: Column(
        children: [
          ClipRRect(
            borderRadius: BorderRadius.circular(15),
            child: CachedNetworkImage(
              height: screenSize.height * 0.13,
              width: double.infinity,
              fit: BoxFit.cover,
              placeholder:
                  (context, url) => Center(child: CircularProgressIndicator()),
              imageUrl: image,
            ),
          ),
          Padding(
            padding: const EdgeInsets.all(4.0),
            child: SizedBox(
              width: double.infinity,
              child: Text(
                itemName,
                overflow: TextOverflow.ellipsis,
                textAlign: TextAlign.center,
                maxLines: 1,
              ),
            ),
          ),
          InkWell(
            key: Key("add"),
            onTap: () {
              // TODO: Add item to cart
            },
            child: Padding(
              padding: const EdgeInsets.all(2.0),
              child: Container(
                height: screenSize.height * 0.03,
                width: screenSize.width * 0.15,
                decoration: BoxDecoration(
                  borderRadius: BorderRadius.circular(15),
                  color: Colors.blue,
                ),
                child: Center(
                  child: Text(
                    "ADD",
                    style: TextStyle(
                      color: Colors.white,
                      fontSize: 11,
                      fontWeight: FontWeight.bold,
                    ),
                  ),
                ),
              ),
            ),
          ),
        ],
      ),
    );
  }
}
```

**File `cart_counter_widget.dart`**
```
import 'package:flutter/material.dart';

class CartCounter extends StatelessWidget {
  const CartCounter({super.key, required this.count});

  final String count;
  @override
  Widget build(BuildContext context) {
    return Container(
      height: 12,
      width: 12,
      decoration: BoxDecoration(color: Colors.red[800], shape: BoxShape.circle),
      child: Center(
        child: Text(
          count.isNotEmpty ? count : "0",
          style: TextStyle(color: Colors.white, fontSize: 7),
        ),
      ),
    );
  }
}

```

**File `product_model.dart`**
```
class Product {
  final String name;
  final String image;

  Product({required this.name, required this.image});

  Map<String, dynamic> toJson() => {"name": name, "image": image};
}

```

## Step 3 :: Create cart screen
* create folder `products`
  * view => screen/cart_screen.dart
  * view => widget/cart_item_widget.dart


**File `cart_screen.dart`***
```
import 'package:flutter/material.dart';
import 'package:mycart/cart/view/widget/cart_item_widget.dart';

class CartScreen extends StatefulWidget {
  const CartScreen({super.key});

  @override
  CartScreenState createState() => CartScreenState();
}

class CartScreenState extends State<CartScreen> {
  @override
  Widget build(BuildContext context) {
    var screenSize = MediaQuery.of(context).size;
    return Scaffold(
      appBar: AppBar(
        title: Text(
          key: Key("cart_title"),
          "Cart",
          style: TextStyle(color: Colors.blue),
        ),
        backgroundColor: Colors.white,
      ),
      body: SafeArea(
        child: SizedBox(
          height: screenSize.height,
          width: double.infinity,
          child: ListView.builder(
            key: Key("cart_list"),
            itemCount: 0,
            itemBuilder: (context, index) {
              return Dismissible(
                key: UniqueKey(),
                direction: DismissDirection.horizontal,
                background: Container(
                  color: const Color.fromARGB(255, 240, 238, 238),
                ),
                onDismissed: (direction) {
                  // Delete item from cart
                },
                child: CartItem(
                  screenSize: screenSize,
                  image: "",
                  itemName: "",
                  del: () {
                    // Delete item from cart
                  },
                ),
              );
            },
            shrinkWrap: true,
            physics: NeverScrollableScrollPhysics(),
          ),
        ),
      ),
    );
  }
}
```

**File `cart_item_widget.dart`***
```
import 'package:cached_network_image/cached_network_image.dart';
import 'package:flutter/material.dart';

class CartItem extends StatelessWidget {
  final Size screenSize;
  final String image, itemName;
  final Function del;

  const CartItem({
    super.key,
    required this.screenSize,
    required this.image,
    required this.itemName,
    required this.del,
  });

  @override
  Widget build(BuildContext context) {
    return Container(
      margin: EdgeInsets.all(10),
      height: screenSize.height * 0.15,
      width: screenSize.width,
      decoration: BoxDecoration(
        color: Colors.white,
        borderRadius: BorderRadius.circular(15),
        boxShadow: [
          BoxShadow(
            color:
                HSLColor.fromColor(
                  Colors.blue[200]!,
                ).withLightness(0.3).toColor(),
            offset: Offset(0, 0),
            blurRadius: 3,
            spreadRadius: 3,
          ),
        ],
      ),
      child: Row(
        mainAxisAlignment: MainAxisAlignment.spaceAround,
        children: [
          ClipRRect(
            borderRadius: BorderRadius.circular(15),
            child: CachedNetworkImage(
              height: screenSize.height * 0.13,
              width: screenSize.width * 0.3,
              fit: BoxFit.cover,
              placeholder:
                  (context, url) => Center(child: CircularProgressIndicator()),
              imageUrl: image,
            ),
          ),
          Expanded(
            child: Padding(
              padding: const EdgeInsets.all(4.0),
              child: Text(
                itemName,
                style: TextStyle(fontSize: 20),
                maxLines: 2,
                overflow: TextOverflow.ellipsis,
              ),
            ),
          ),
        ],
      ),
    );
  }
}

```

## Step 4 :: Create AppRouter to route to screen

**File `router.dart`**
```
import 'package:flutter/material.dart';
import 'package:mycart/cart/view/screen/cart_screen.dart';
import 'package:mycart/product/view/screen/product_list_screen.dart';

class AppRouter {
  static const String homeRoute = '/';
  static const String productListingRoute = '/product_listing';
  static const String cartRoute = '/cart';

  static Route<dynamic> generateRoute(RouteSettings settings) {
    switch (settings.name) {
      case homeRoute:
        return MaterialPageRoute(builder: (_) => ProductScreen());
      case productListingRoute:
        return MaterialPageRoute(builder: (_) => ProductScreen());
      case cartRoute:
        return MaterialPageRoute(builder: (_) => CartScreen());
      default:
        return MaterialPageRoute(
          builder:
              (_) => Scaffold(
                body: Center(
                  child: Text('No route defined for ${settings.name}'),
                ),
              ),
        );
    }
  }
}
```

## Step 5 :: Main app
```
import 'package:flutter/material.dart';
import 'package:mycart/product/view/screen/product_list_screen.dart';

void main() {
  runApp(MyApp());
}

class MyApp extends StatelessWidget {
  const MyApp({super.key});

  // This widget is the root of your application.
  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      title: 'Demo with MVVM',
      debugShowCheckedModeBanner: false,
      theme: ThemeData(
        colorScheme: ColorScheme.fromSwatch().copyWith(
          secondary: Colors.blueGrey[100],
        ),
        primaryColor: Colors.blue[200],
        visualDensity: VisualDensity.adaptivePlatformDensity,
      ),
      home: ProductScreen(),
    );
  }
}
```

## Step 6 :: State management with provider and change notifier
* Manage products in cart
  * Create CartViewModel
    * addProduct (change)
    * deleteProduct (change)

**File `cart_viewmodel.dart`**
```
import 'package:flutter/widgets.dart';
import 'package:mycart/product/model/product_model.dart';

class CartViewModel with ChangeNotifier {
  List<Product> lists = List<Product>.empty(growable: true);

  void add(String image, String name) {
    lists.add(Product(image: image, name: name));
    notifyListeners();
  }

  void del(int index) {
    if (index >= 0 && index < lists.length) {
      lists.removeAt(index);
      notifyListeners();
    }
  }

  void clear() {
    lists.clear();
    notifyListeners();
  }

  int get count => lists.length;

  Product get(int index) {
    return lists[index];
  }
}
```

## Step 7 :: Initial provider in Main App
```
import 'package:flutter/material.dart';
import 'package:mycart/cart/viewmodel/cart_viewmodel.dart';
import 'package:mycart/product/view/screen/product_list_screen.dart';
import 'package:provider/provider.dart';

void main() {
  runApp(MyApp());
}

class MyApp extends StatelessWidget {
  const MyApp({super.key});

  // This widget is the root of your application.
  @override
  Widget build(BuildContext context) {
    return MultiProvider(
      providers: [ChangeNotifierProvider(create: (context) => CartViewModel())],
      child: MaterialApp(
        title: 'Demo with MVVM',
        debugShowCheckedModeBanner: false,
        theme: ThemeData(
          colorScheme: ColorScheme.fromSwatch().copyWith(
            secondary: Colors.blueGrey[100],
          ),
          primaryColor: Colors.blue[200],
          visualDensity: VisualDensity.adaptivePlatformDensity,
        ),
        home: ProductScreen(),
      ),
    );
  }
}

```

## Step 8 :: State change when added product to cart

**File `product_item_widget.dart`**
* Consumer when clicked ADD button
```
Consumer<CartViewModel>(
            builder:
                (context, value, child) => InkWell(
                  key: Key("add"),
                  onTap: () {
                    value.add(image, itemName);
                  },
                  child: Padding(
                    padding: const EdgeInsets.all(2.0),
                    child: Container(
                      height: screenSize.height * 0.03,
                      width: screenSize.width * 0.15,
                      decoration: BoxDecoration(
                        borderRadius: BorderRadius.circular(15),
                        color: Colors.blue,
                      ),
                      child: Center(
                        child: Text(
                          "ADD",
                          style: TextStyle(
                            color: Colors.white,
                            fontSize: 11,
                            fontWeight: FontWeight.bold,
                          ),
                        ),
                      ),
                    ),
                  ),
                ),
          )
```

**File `product_list_screen.dart`**
* Consumer to display amount of products in cart

```
child: Consumer<CartViewModel>(
  builder:
      (context, value, child) =>
          CartCounter(count: value.count.toString()),
)
```

## Step 9 :: Manage state in cart
* Show all products in cart
* Delete product in cart


**File `cart_screen.dart`**
```
import 'package:flutter/material.dart';
import 'package:mycart/cart/view/widget/cart_item_widget.dart';
import 'package:mycart/cart/viewmodel/cart_viewmodel.dart';
import 'package:provider/provider.dart';

class CartScreen extends StatefulWidget {
  const CartScreen({super.key});

  @override
  CartScreenState createState() => CartScreenState();
}

class CartScreenState extends State<CartScreen> {
  @override
  Widget build(BuildContext context) {
    var screenSize = MediaQuery.of(context).size;
    return Scaffold(
      appBar: AppBar(
        title: Text(
          key: Key("cart_title"),
          "Cart",
          style: TextStyle(color: Colors.blue),
        ),
        backgroundColor: Colors.white,
      ),
      body: Consumer<CartViewModel>(
        builder:
            (context, value, child) => SafeArea(
              child: SizedBox(
                height: screenSize.height,
                width: double.infinity,
                child: ListView.builder(
                  key: Key("cart_list"),
                  scrollDirection: Axis.vertical,
                  itemCount: value.count,
                  itemBuilder: (context, index) {
                    return Dismissible(
                      key: UniqueKey(),
                      direction: DismissDirection.horizontal,
                      background: Container(
                        color: const Color.fromARGB(255, 240, 238, 238),
                      ),
                      onDismissed: (direction) {
                        value.del(index);
                      },
                      child: CartItem(
                        screenSize: screenSize,
                        image: value.get(index).image,
                        itemName: value.get(index).name,
                        del: value.del,
                      ),
                    );
                  },
                  shrinkWrap: true,
                ),
              ),
            ),
      ),
    );
  }
}

```

## Step 10 :: Save data of cart into shared preference (Persistence)
* [Shared preference](https://pub.dev/packages/shared_preferences)
* [Encrypt shared preference](https://pub.dev/packages/encrypt_shared_preferences)

**Install dependencies**
```
$flutter pub add shared_preferences
$flutter pub add encrypt_shared_preferences
```

**Create file `cart/service/cart_preferences.dart`**
```
import 'dart:convert';

import 'package:mycart/product/model/product_model.dart';
import 'package:shared_preferences/shared_preferences.dart';

class CartPreferences {
  // Save cart to shared preferences
  Future<void> saveCart(List<Product> products) async {
    SharedPreferences prefs = await SharedPreferences.getInstance();
    List<String> cartList = [];
    for (var element in products) {
      cartList.add(jsonEncode(element.toJson()));
    }
    await prefs.setStringList('cart', cartList);
  }

  // Clear cart from shared preferences
  Future<void> clearCart() async {
    SharedPreferences prefs = await SharedPreferences.getInstance();
    await prefs.remove('cart');
  }

  // Load cart from shared preferences
  Future<List<Product>> loadCart() async {
    SharedPreferences prefs = await SharedPreferences.getInstance();
    List<String>? cartList = prefs.getStringList('cart');
    return cartList
            ?.map((item) => Product.fromJson(jsonDecode(item)))
            .toList() ??
        [];
  }
}
```

**Edit file `product_model.dart`**
```
class Product {
  final String name;
  final String image;

  Product({required this.name, required this.image});

  Map<String, dynamic> toJson() => {"name": name, "image": image};

  static Product fromJson(Map<String, dynamic> json) {
    return Product(name: json['name'], image: json['image']);
  }
}
```

**Try to save/load data from shared preference in ViewModel**

```
import 'package:flutter/widgets.dart';
import 'package:mycart/cart/service/cart_preferences.dart';
import 'package:mycart/product/model/product_model.dart';

class CartViewModel with ChangeNotifier {
  List<Product> lists = List<Product>.empty(growable: true);

  CartViewModel() {
    CartPreferences().loadCart().then((value) {
      lists = value;
      notifyListeners();
    });
  }

  void add(String image, String name) {
    lists.add(Product(image: image, name: name));
    CartPreferences().saveCart(lists);
    notifyListeners();
  }

  void del(int index) {
    if (index >= 0 && index < lists.length) {
      lists.removeAt(index);
      CartPreferences().saveCart(lists);
      notifyListeners();
    }
  }

  void clear() {
    lists.clear();
    CartPreferences().clearCart();
    notifyListeners();
  }

  int get count => lists.length;

  Product get(int index) {
    return lists[index];
  }
}
```

## Step 11 :: Add test case for product listing
```
import 'package:flutter/material.dart';
import 'package:flutter_test/flutter_test.dart';
import 'package:mycart/cart/viewmodel/cart_viewmodel.dart';

import 'package:mycart/main.dart';
import 'package:mycart/product/view/widget/product_item_widget.dart';
import 'package:provider/provider.dart';

void main() {
  testWidgets('List of products in first page', (WidgetTester tester) async {
    // Initialize the cart view model.
    final cartViewModel = CartViewModel();
    await tester.pumpWidget(
      ChangeNotifierProvider<CartViewModel>(
        create: (_) => cartViewModel,
        child: const MaterialApp(home: MyApp()),
      ),
    );

    // Verify that the product list is displayed.
    expect(find.byType(ProductItem), findsWidgets);
    expect(find.byIcon(Icons.shopping_cart_rounded), findsOneWidget);

    // Verify that the product list is not empty.
    expect(find.text("Product Listing"), findsOneWidget);
    final productTitle = tester.widget<Text>(
      find.byKey(const Key("product_listing")),
    );
    expect(productTitle.data, "Product Listing");

    // Verify that the product list is not empty.
    expect(find.byType(ProductItem), findsNWidgets(4));

    // Verify that the cart icon is displayed.
    expect(find.byIcon(Icons.shopping_cart_rounded), findsOneWidget);
  });

  testWidgets(
    'Add more than one product to cart and check number of product in cart',
    (WidgetTester tester) async {
      // Initialize the cart view model.
      final cartViewModel = CartViewModel();
      await tester.pumpWidget(
        ChangeNotifierProvider<CartViewModel>(
          create: (_) => cartViewModel,
          child: const MaterialApp(home: MyApp()),
        ),
      );

      // Tap key="add" to add a product to cart
      await tester.tap(find.byKey(Key("add")).first);
      await tester.pump();

      // Tap key="add" in second position to add a product to cart
      await tester.tap(find.byKey(Key("add")).at(1));
      await tester.pump();

      // Verify that the product is added to cart
      expect(find.text("2"), findsOneWidget);

      final cartCounter = tester.widget<Text>(
        find.byKey(const Key("cart_counter")),
      );
      expect(cartCounter.data, "2", reason: "Cart counter is not 2");
    },
  );
}
```

## Step 12 :: Add test case for cart

```
import 'package:flutter/material.dart';

class CartCounter extends StatelessWidget {
  const CartCounter({super.key, required this.count});

  final String count;
  @override
  Widget build(BuildContext context) {
    return Container(
      height: 12,
      width: 12,
      decoration: BoxDecoration(color: Colors.red[800], shape: BoxShape.circle),
      child: Center(
        child: Text(
          key: const Key("cart_counter"),
          count.isNotEmpty ? count : "0",
          style: TextStyle(color: Colors.white, fontSize: 7),
        ),
      ),
    );
  }
}
```

## Step 13 :: Load product lists from network
* REST APIs from DummyJSON
  * https://dummyjson.com/products?limit=5

**Install dependencies**
* [http](https://pub.dev/packages/http)
* [dio](https://pub.dev/packages/dio)
```
$flutter pub add http
$flutter pub add dio
```

**Get data from API in file `product_remote_data.dart`**
```
import 'dart:convert';
import 'package:http/http.dart' as http;
import 'package:mycart/core/exceptions.dart';
import 'package:mycart/product/data/product_response_model.dart';

abstract class ProductRemoteDataSource {
  Future<ProductResponseModel> getProducts({required int limit});
}

class ProductRemoteDataSourceImpl implements ProductRemoteDataSource {
  final http.Client client;
  ProductRemoteDataSourceImpl({required this.client});

  @override
  Future<ProductResponseModel> getProducts({required int limit}) =>
      _getProductFromUrl('https://dummyjson.com/products?limit=$limit');

  Future<ProductResponseModel> _getProductFromUrl(String url) async {
    final response = await client.get(
      Uri.parse(url),
      headers: {'Content-Type': 'application/json'},
    );
    if (response.statusCode == 200) {
      return ProductResponseModel.fromJson(
        json.decode(response.body)['products'],
      );
    } else {
      throw ServerException();
    }
  }
}
```

**Data model of response in file `product_response_model.dart`**
```
import 'package:mycart/product/model/product_model.dart';

class ProductResponseModel {
  final List<Product> products;

  ProductResponseModel({required this.products});

  factory ProductResponseModel.fromJson(List<dynamic> json) {
    List<Product> productsList = [];
    for (var item in json) {
      productsList.add(Product(name: item['title'], image: item['thumbnail']));
    }
    return ProductResponseModel(products: productsList);
  }
}

```

## Step 14 :: Manage state in product listing with ViewModel

**Create file `product_viewmodel.dart`**
```
import 'package:flutter/widgets.dart';
import 'package:http/http.dart' as http;
import 'package:mycart/product/data/product_remote_data.dart';
import 'package:mycart/product/model/product_model.dart';

class ProductViewModel with ChangeNotifier {
  List<Product> lists = List<Product>.empty(growable: true);

  ProductViewModel() {
    _loadProducts();
  }

  Future<void> _loadProducts() async {
    final productResponse = await ProductRemoteDataSourceImpl(
      client: http.Client(),
    ).getProducts(limit: 5);
    lists = productResponse.products;
    notifyListeners();
  }

  List<Product> getAllProducts() {
    return lists;
  }
}
```

**Add consumer in file `product_listing_screen.dart`**
```
import 'package:flutter/material.dart';
import 'package:mycart/cart/viewmodel/cart_viewmodel.dart';
import 'package:mycart/product/view/widget/cart_counter_widget.dart';
import 'package:mycart/product/view/widget/product_item_widget.dart';
import 'package:mycart/product/viewmodel/product_viewmodel.dart';
import 'package:mycart/router.dart';
import 'package:provider/provider.dart';

class ProductScreen extends StatefulWidget {
  const ProductScreen({super.key});

  @override
  ProductScreenState createState() => ProductScreenState();
}

class ProductScreenState extends State<ProductScreen> {
  @override
  Widget build(BuildContext context) {
    var screenSize = MediaQuery.of(context).size;
    return Scaffold(
      appBar: AppBar(
        backgroundColor: Colors.white,
        toolbarHeight: 50,
        actions: [
          InkWell(
            key: Key("cart"),
            onTap: () {
              // Use app router to navigate to cart screen
              Navigator.push(
                context,
                AppRouter.generateRoute(
                  RouteSettings(name: AppRouter.cartRoute),
                ),
              );
            },
            child: Padding(
              padding: const EdgeInsets.only(
                left: 0,
                right: 15,
                top: 8,
                bottom: 8,
              ),
              child: Stack(
                children: [
                  Align(
                    alignment: Alignment.bottomCenter,
                    child: Icon(
                      Icons.shopping_cart_rounded,
                      color: Colors.blue,
                      size: 25,
                    ),
                  ),
                  Positioned(
                    top: 0,
                    left: 0,
                    right: 0,
                    child: Consumer<CartViewModel>(
                      builder:
                          (context, value, child) =>
                              CartCounter(count: value.count.toString()),
                    ), // Implement the CartCounter with state management
                  ),
                ],
              ),
            ),
          ),
        ],
        leading: Padding(
          padding: const EdgeInsets.all(8.0),
          child: Icon(Icons.menu_rounded, color: Colors.blue, size: 25),
        ),
        title: Center(
          child: Text(
            key: Key("product_listing"),
            "Product Listing",
            style: TextStyle(color: Colors.blue),
          ),
        ),
      ),
      body: SafeArea(
        child: SingleChildScrollView(
          child: Container(
            margin: EdgeInsets.symmetric(vertical: 10),
            height: 200,
            child: Consumer<ProductViewModel>(
              builder: (context, value, child) {
                final products = value.lists;
                return ListView.builder(
                  scrollDirection: Axis.horizontal,
                  itemCount: products.length,
                  itemBuilder:
                      (context, index) => ProductItem(
                        screenSize: screenSize,
                        image: products[index].image,
                        itemName: products[index].name,
                      ),
                );
              },
            ),
          ),
        ),
      ),
    );
  }
}
```

## Step 15 :: Initial Provider in main app
```
import 'package:flutter/material.dart';
import 'package:mycart/cart/viewmodel/cart_viewmodel.dart';
import 'package:mycart/product/view/screen/product_list_screen.dart';
import 'package:mycart/product/viewmodel/product_viewmodel.dart';
import 'package:provider/provider.dart';

void main() {
  runApp(MyApp());
}

class MyApp extends StatelessWidget {
  const MyApp({super.key});

  // This widget is the root of your application.
  @override
  Widget build(BuildContext context) {
    return MultiProvider(
      providers: [
        ChangeNotifierProvider(create: (context) => CartViewModel()),
        ChangeNotifierProvider(create: (context) => ProductViewModel()),
      ],
      child: MaterialApp(
        title: 'Demo with MVVM',
        debugShowCheckedModeBanner: false,
        theme: ThemeData(
          colorScheme: ColorScheme.fromSwatch().copyWith(
            secondary: Colors.blueGrey[100],
          ),
          primaryColor: Colors.blue[200],
          visualDensity: VisualDensity.adaptivePlatformDensity,
        ),
        home: ProductScreen(),
      ),
    );
  }
}

```

## Step 16 :: Test again !!
```
$flutter test -r expanded
```

Try to fix test !!

**Improve code of product_viewmodel.dart**
```
import 'package:flutter/widgets.dart';
import 'package:http/http.dart' as http;
import 'package:mycart/product/data/product_remote_data.dart';
import 'package:mycart/product/model/product_model.dart';

class ProductViewModel with ChangeNotifier {
  List<Product> lists = [];
  final ProductRemoteDataSource productRemoteDataSource;

  ProductViewModel({ProductRemoteDataSource? productRemoteDataSource})
    : productRemoteDataSource =
          productRemoteDataSource ??
          ProductRemoteDataSourceImpl(client: http.Client()) {
    _loadProducts();
  }

  Future<void> _loadProducts() async {
    final productResponse = await productRemoteDataSource.getProducts(limit: 5);
    lists = productResponse.products;
    notifyListeners();
  }

  List<Product> getAllProducts() {
    return lists;
  }
}
```

**Fix test cases**
```
import 'package:flutter/material.dart';
import 'package:flutter_test/flutter_test.dart';
import 'package:mycart/cart/viewmodel/cart_viewmodel.dart';

import 'package:mycart/product/data/product_remote_data.dart';
import 'package:mycart/product/data/product_response_model.dart';
import 'package:mycart/product/view/screen/product_list_screen.dart';
import 'package:mycart/product/view/widget/product_item_widget.dart';
import 'package:mycart/product/viewmodel/product_viewmodel.dart';
import 'package:provider/provider.dart';

class MockProductRemoteDataSource implements ProductRemoteDataSource {
  @override
  Future<ProductResponseModel> getProducts({required int limit}) async {
    return ProductResponseModel.fromJson([
      {
        "id": 1,
        "title": "Product 1",
        "price": 100,
        "description": "Description 1",
        "category": "Category 1",
        "thumbnail": "https://dummyimage.com/600x400/000/fff",
      },
      {
        "id": 2,
        "title": "Product 2",
        "price": 200,
        "description": "Description 2",
        "category": "Category 2",
        "thumbnail": "https://dummyimage.com/600x400/000/fff",
      },
      {
        "id": 3,
        "title": "Product 3",
        "price": 300,
        "description": "Description 3",
        "category": "Category 3",
        "thumbnail": "https://dummyimage.com/600x400/000/fff",
      },
      {
        "id": 4,
        "title": "Product 4",
        "price": 400,
        "description": "Description 4",
        "category": "Category 4",
        "thumbnail": "https://dummyimage.com/600x400/000/fff",
      },
    ]);
  }
}

void main() {
  testWidgets('List of products in first page', (WidgetTester tester) async {
    // Initialize the cart view model.
    final cartViewModel = CartViewModel();
    final productViewModel = ProductViewModel(
      productRemoteDataSource: MockProductRemoteDataSource(),
    );
    await tester.pumpWidget(
      MultiProvider(
        providers: [
          ChangeNotifierProvider<CartViewModel>(create: (_) => cartViewModel),
          ChangeNotifierProvider<ProductViewModel>(
            create: (_) => productViewModel,
          ),
        ],
        child: const MaterialApp(home: ProductScreen()),
      ),
    );

    // Verify that the product list is displayed.
    expect(find.byType(ProductItem), findsWidgets);
    expect(find.byIcon(Icons.shopping_cart_rounded), findsOneWidget);

    // Verify that the product list is not empty.
    expect(find.text("Product Listing"), findsOneWidget);
    final productTitle = tester.widget<Text>(
      find.byKey(const Key("product_listing")),
    );
    expect(productTitle.data, "Product Listing");

    // Verify that the product list is not empty.
    expect(find.byType(ProductItem), findsNWidgets(4));

    // Verify that the cart icon is displayed.
    expect(find.byIcon(Icons.shopping_cart_rounded), findsOneWidget);
  });

  testWidgets(
    'Add more than one product to cart and check number of product in cart',
    (WidgetTester tester) async {
      // Initialize the cart view model.
      final cartViewModel = CartViewModel();
      final productViewModel = ProductViewModel(
        productRemoteDataSource: MockProductRemoteDataSource(),
      );
      await tester.pumpWidget(
        MultiProvider(
          providers: [
            ChangeNotifierProvider<CartViewModel>(create: (_) => cartViewModel),
            ChangeNotifierProvider<ProductViewModel>(
              create: (_) => productViewModel,
            ),
          ],
          child: const MaterialApp(home: ProductScreen()),
        ),
      );

      // Tap key="add" to add a product to cart
      await tester.tap(find.byKey(Key("add")).first);
      await tester.pump();

      // Tap key="add" in second position to add a product to cart
      await tester.tap(find.byKey(Key("add")).at(1));
      await tester.pump();

      // Verify that the product is added to cart
      expect(find.text("2"), findsOneWidget);

      final cartCounter = tester.widget<Text>(
        find.byKey(const Key("cart_counter")),
      );
      expect(cartCounter.data, "2", reason: "Cart counter is not 2");
    },
  );
}
```
