# Workshop day 3
* Working with REST APIs
  * [Dummy JSON APIs](https://dummyjson.com/docs/products)
    * Login
    * List all products
    * Get product by id
* Working with SQLite database

## 1. Login

### 1.1 Create data model for request and response

user.dart
```
class User {
  int? id;
  String? username;
  String? email;
  String? firstName;
  String? lastName;
  String? gender;
  String? image;
  String? token;

  User(
      {this.id,
      this.username,
      this.email,
      this.firstName,
      this.lastName,
      this.gender,
      this.image,
      this.token});

  User.fromJson(Map<String, dynamic> json) {
    id = json['id'];
    username = json['username'];
    email = json['email'];
    firstName = json['firstName'];
    lastName = json['lastName'];
    gender = json['gender'];
    image = json['image'];
    token = json['token'];
  }
}
```

### 1.2 Call APIs with dio package
* POST https://dummyjson.com/auth/login
* Error handling

user_service.dart
```
import 'package:dio/dio.dart';

class UserService {
  final Dio _dio = Dio();

  Future<User> loginUser(String username, String password) async {
    try {
      final response = await _dio.post(
        'https://dummyjson.com/auth/login',
        data: {
          'username': 'kminchelle',
          'password': '0lelplR',
        },
      );

      if (response.statusCode == 200) {
        return User.fromJson(response.data);
      } else if (response.statusCode == 400) {
        throw Exception('Bad request');
      } else if (response.statusCode == 500) {
        throw Exception('Server error');
      } else {
        throw Exception('Unexpected error occurred');
      }
    } catch (e) {
      throw Exception('Failed to login: $e');
    }
  }
}
```

### 1.3 Manage state with GetX
* Manage state
  * User profile
  * Loading
* Call UserService to login with username and password
* Error handling
* Manage route

user_controller.dart
```
import 'package:get/get.dart';
import 'package:go_router/go_router.dart';
import 'package:hello/models/user.dart';
import 'package:hello/services/app_service.dart';
import 'package:hello/services/user_service.dart';

class UserController extends GetxController {
  final UserService _userService = UserService();
  final user = User().obs;
  final isLoading = false.obs;

  void loginUser(String username, String password) async {
    isLoading.value = true;
    try {
      // Call API
      final User userResponse =
          await _userService.loginUser(username, password);
      user.value = userResponse;

      // Save login
      AppService.instance.saveLogin();

      // Navigate to main page
      GoRouter.of(AppService.instance.navigatorKey.currentContext!)
          .replace('/main');
    } catch (e) {
      // TODO :: Handle the error
      print('Failed to login: $e');
    } finally {
      isLoading.value = false;
    }
  }
}
```

### 1.4 Use controller from login_widget
* Press login button
* Show loading
* TODO :: error message !!

```
UserController userController = Get.put(UserController());


ElevatedButton(
  onPressed: () => {
    // Working with navigation to product listing page
    // User go route
    if (_formLoginKey.currentState!.validate())
      {
        // Call login api
        userController.loginUser(
          usernameController.text,
          passwordController.text,
        )
      }
  },
  child: Obx(
    () => userController.isLoading.value
        ? const CircularProgressIndicator()
        : const Text('Login'),
  ),
)
```

### 1.5 Show data from state in Profile screen

profile_screen.dart
```
UserController userController = Get.put(UserController());


Obx(() => Text('Profile Screen with user =${userController.user.value.username}')),
```

## 2. User interface of Product listing and product detail screen
* Data model
* Product listing screen
* Product detail screen
* Load image from network
  * [Use Cached network image](https://pub.dev/packages/cached_network_image)

**product.dart**
```
class Product {
  final String name;
  final String description;
  final double price;
  final String imageUrl;

  Product(
      {required this.name,
      required this.description,
      required this.price,
      required this.imageUrl});
}
```

**product_listing_screen.dart**
```
import 'package:cached_network_image/cached_network_image.dart';
import 'package:flutter/material.dart';

class ProductListingScreen extends StatefulWidget {
  const ProductListingScreen({super.key});

  @override
  State<ProductListingScreen> createState() => ProductListingScreenState();
}

class ProductListingScreenState extends State<ProductListingScreen> {
  List<Product> products = [
    Product(
        name: "Prod name 01",
        description: "Prod desc 01",
        price: 10.00,
        imageUrl:
            'https://images.unsplash.com/photo-1606107557195-0e29a4b5b4aa?ixlib=rb-1.2.1&ixid=MnwxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8&auto=format&fit=crop&w=764&q=80'),
    Product(
        name: "Prod name 02",
        description: "Prod desc 01",
        price: 20.00,
        imageUrl:
            'https://images.unsplash.com/photo-1549298916-b41d501d3772?ixlib=rb-1.2.1&ixid=MnwxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8&auto=format&fit=crop&w=1624&q=80'),
    Product(
        name: "Prod name 03",
        description: "Prod desc 01",
        price: 30.00,
        imageUrl:
            'https://images.unsplash.com/photo-1604671801908-6f0c6a092c05?ixlib=rb-1.2.1&ixid=MnwxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8&auto=format&fit=crop&w=1170&q=80'),
    Product(
        name: "Prod name 04",
        description: "Prod desc 01",
        price: 40.00,
        imageUrl:
            'https://images.unsplash.com/photo-1595950653106-6c9ebd614d3a?ixlib=rb-1.2.1&ixid=MnwxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8&auto=format&fit=crop&w=687&q=80'),
  ];
  List<Product> searchedProducts = [];
  bool isSearchStarted = false;

  void searchProducts(String query) {
    searchedProducts = products
        .where((product) =>
            product.name.toLowerCase().contains(query.toLowerCase()))
        .toList();
    setState(() {
      isSearchStarted = true;
    });
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
          title: const Text('Product Listing'),
          centerTitle: true,
          titleTextStyle: const TextStyle(
            color: Colors.black,
            fontSize: 30,
            fontWeight: FontWeight.bold,
          )),
      body: Column(
        children: <Widget>[
          Padding(
            padding: const EdgeInsets.all(16.0),
            child: TextField(
              onChanged: (value) {
                searchProducts(value);
              },
              decoration: const InputDecoration(
                labelText: 'Search',
                suffixIcon: Icon(Icons.search),
              ),
            ),
          ),
          Expanded(
            child: GridView.builder(
              padding: const EdgeInsets.all(16),
              gridDelegate: SliverGridDelegateWithFixedCrossAxisCount(
                crossAxisCount: MediaQuery.of(context).size.width > 600 ? 4 : 2,
                childAspectRatio:
                    MediaQuery.of(context).size.width > 600 ? 0.8 : 0.9,
              ),
              itemCount:
                  isSearchStarted ? searchedProducts.length : products.length,
              itemBuilder: (context, index) {
                Product product =
                    isSearchStarted ? searchedProducts[index] : products[index];
                return InkWell(
                  //margin: const EdgeInsets.all(8),
                  onTap: () => Navigator.push(
                    context,
                    MaterialPageRoute(
                      builder: (context) => ProductDetailPage(
                        product: products[index],
                      ),
                    ),
                  ),
                  child: Column(
                    children: <Widget>[
                      const Padding(padding: EdgeInsets.all(5)),
                      CachedNetworkImage(
                        imageUrl: product.imageUrl,
                        width: 150,
                        height: 110,
                        fit: BoxFit.cover,
                      ),
                      Text(product.name),
                      Text(product.description),
                      Text('\$${product.price.toStringAsFixed(2)}'),
                    ],
                  ),
                );
              },
            ),
          ),
        ],
      ),
    );
  }
}
```

**product_detail_screen.dart**
```
import 'package:cached_network_image/cached_network_image.dart';
import 'package:flutter/material.dart';

class ProductDetailScreen extends StatefulWidget {
  const ProductDetailScreen({Key? key, required this.product}) : super(key: key);

  final Product product;

  @override
  State<ProductDetailScreen> createState() => ProductDetailScreenState();
}

class ProductDetailScreenState extends State<ProductDetailScreen> {
  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: const Text('Product Detail'),
        centerTitle: true,
        titleTextStyle: const TextStyle(
          color: Colors.black,
          fontSize: 30,
          fontWeight: FontWeight.bold,
        ),
        backgroundColor: Colors.white,
        elevation: 0,
        iconTheme: const IconThemeData(color: Colors.black),
        // Badge
        actions: [
          IconButton(
            onPressed: () {},
            icon: const Icon(Icons.shopping_cart_outlined),
          ),
        ],
      ),
      body: SingleChildScrollView(
        child: Column(
          children: [
            Hero(
              tag: widget.product.imageUrl,
              child: CachedNetworkImage(
                imageUrl: widget.product.imageUrl,
                height: 300,
                width: double.infinity,
                fit: BoxFit.cover,
                placeholder: (context, url) =>
                    const CircularProgressIndicator(),
                errorWidget: (context, url, error) => const Icon(Icons.error),
              ),
            ),
            const SizedBox(height: 20),
            Text(
              widget.product.name,
              style: const TextStyle(
                fontSize: 30,
                fontWeight: FontWeight.bold,
              ),
            ),
            const SizedBox(height: 20),
            Text(
              widget.product.description,
              style: const TextStyle(
                fontSize: 20,
              ),
            ),
            const SizedBox(height: 20),
            Text(
              '\$${widget.product.price}',
              style: const TextStyle(
                fontSize: 30,
                fontWeight: FontWeight.bold,
              ),
            ),
            const SizedBox(height: 20),
            Material(
              color: Colors.deepPurple,
              borderRadius: BorderRadius.circular(10),
              child: InkWell(
                onTap: () {},
                borderRadius: BorderRadius.circular(10),
                child: Container(
                  padding: const EdgeInsets.symmetric(
                    horizontal: 20,
                    vertical: 10,
                  ),
                  child: const Text(
                    'Add to Cart',
                    style: TextStyle(
                      color: Colors.white,
                      fontSize: 20,
                    ),
                  ),
                ),
              ),
            )
          ],
        ),
      ),
    );
  }
}
```


**Manage Error with cached image**
```
CachedNetworkImage(
  imageUrl: product.imageUrl,
  width: 150,
  height: 110,
  fit: BoxFit.cover,
  placeholder: (context, url) =>
      const CircularProgressIndicator(),
  errorWidget: (context, url, error) =>
      const Icon(Icons.error),
)
```

**Add pull-to-refresh**
* Use RefreshIndicator
```
Expanded(
  child: RefreshIndicator(
    onRefresh: () async {
      // Call your method to load products here
      await loadProducts();
    },
    child: GridView.builder(),
  ),
),
```


## 3. Workshop to get data from [REST API](https://dummyjson.com/docs/products)
* List of products
  * https://dummyjson.com/products
* Product detail by id
  * https://dummyjson.com/products/1

## 4. Manage data with database
* RDBMS with Sqlite
  * https://pub.dev/packages/sqflite
* Key-value database
  * https://pub.dev/packages/hive
* Firebase realtime database
  * https://firebase.google.com/docs/database/flutter/start

### 4.1 Design data model to store in database
* Product_favorite
  * product id
  * isFav
  * user id

product_fav.dart
```
class Product {
  final int productId;
  final int isFav;
  final int userId;

  Product({required this.productId, required this.isFav, required this.userId});

  Map<String, dynamic> toMap() {
    return {
      'productId': productId,
      'isFav': isFav,
      'userId': userId,
    };
  }

  static Product fromMap(Map<String, dynamic> map) {
    return Product(
      productId: map['productId'],
      isFav: map['isFav'],
      userId: map['userId'],
    );
  }
}
```

### 4.2 Create a DatabaseService class to handle database operations

database_service.dart
```
import 'package:path/path.dart';
import 'package:sqflite/sqflite.dart';

class DatabaseService {
  static Database? _database;

  Future<Database> get database async {
    if (_database != null) return _database!;
    _database = await initDB();
    return _database!;
  }

  initDB() async {
    String path = join(await getDatabasesPath(), 'product_database.db');
    return openDatabase(path, version: 1, onCreate: (Database db, int version) async {
      await db.execute(
        "CREATE TABLE products(productId INTEGER PRIMARY KEY, isFav INTEGER, userId INTEGER)",
      );
    });
  }

  Future<void> insertProduct(Product product) async {
    final db = await database;
    await db.insert('products', product.toMap(), conflictAlgorithm: ConflictAlgorithm.replace);
  }

  Future<List<Product>> getProducts() async {
    final db = await database;
    final List<Map<String, dynamic>> maps = await db.query('products');
    return List.generate(maps.length, (i) => Product.fromMap(maps[i]));
  }
}
```

### 4.3 Create a ProductController class to manage state with GetX


product_controller.dart
```
import 'package:get/get.dart';

class ProductController extends GetxController {
  final DatabaseService _databaseService = DatabaseService();
  final products = <Product>[].obs;

  @override
  void onInit() {
    super.onInit();
    fetchProducts();
  }

  void fetchProducts() async {
    final productList = await _databaseService.getProducts();
    if (productList != null) {
      products.value = productList;
    }
  }

  void addProduct(Product product) async {
    await _databaseService.insertProduct(product);
    fetchProducts();
  }
}
```

## 5. Localization (L10n)
* https://docs.flutter.dev/ui/accessibility-and-internationalization/internationalization
