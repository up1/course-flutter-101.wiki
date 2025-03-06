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
  * view => screen/product_screen.dart
  * view => widget/product_item_widget.dart
  * view => widget/cart_counter_widget.dart
  * model => product.dart

**File `product_screen.dart`**
```
import 'package:flutter/material.dart';
import 'package:provider/provider.dart';
import 'package:demo02/view/screen/cart_screen.dart';
import 'package:demo02/view/widget/cart_counter.dart';
import 'package:demo02/view/widget/product_item.dart';
import 'package:demo02/viewmodel/products_viewmodel.dart';

class ProductScreen extends StatefulWidget {
  const ProductScreen({super.key});

  @override
  ProductScreenState createState() => ProductScreenState();
}

class ProductScreenState extends State<ProductScreen> {
  // Create list of widgets
  final List<Widget> widgetOptions = const [ProductScreen(), CartScreen()];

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
              Navigator.push(
                context,
                MaterialPageRoute(builder: (context) => CartScreen()),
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
                    child: Consumer<ProductsViewModel>(
                      builder:
                          (context, value, child) =>
                              CartCounter(count: value.count.toString()),
                    ),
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
          child: Text("Demo of Products", style: TextStyle(color: Colors.blue)),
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
      bottomNavigationBar: BottomNavigationBar(
        items: const <BottomNavigationBarItem>[
          BottomNavigationBarItem(icon: Icon(Icons.home), label: 'Home'),
          BottomNavigationBarItem(
            icon: Icon(Icons.shopping_cart),
            label: 'Cart',
          ),
          BottomNavigationBarItem(icon: Icon(Icons.person), label: 'Profile'),
        ],
        currentIndex: 0,
        selectedItemColor: Colors.blue,
        onTap: (index) {
          if (index == 1) {
            Navigator.push(
              context,
              MaterialPageRoute(builder: (context) => CartScreen()),
            );
          }
        },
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

## Step 3 :: Create AppRouter

**File `router.dart`**
```
import 'package:flutter/material.dart';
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
        return MaterialPageRoute(builder: (_) => ProductScreen());
      default:
        return MaterialPageRoute(builder: (_) => ProductScreen());
    }
  }
}
```





