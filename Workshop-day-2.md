# Workshop day 2

## 1. Login screen

login_screen.dart
```
class LoginScreen extends StatefulWidget {
  const LoginScreen({super.key});

  @override
  State<LoginScreen> createState() => _LoginScreenState();
}

class _LoginScreenState extends State<LoginScreen> {
  bool _passwordVisible = false;

  @override
  void initState() {
    _passwordVisible = false;
    super.initState();
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
        appBar: AppBar(
          backgroundColor: Theme.of(context).colorScheme.inversePrimary,
          title: const Text('Login'),
          centerTitle: true,
        ),
        body: LoginWidget(
          passwordVisible: _passwordVisible,
          onPasswordVisibilityToggle: () {
            setState(() {
              _passwordVisible = !_passwordVisible;
            });
          },
        ));
  }
}
```

login_widget.dart
```
class LoginWidget extends StatelessWidget {
  const LoginWidget(
      {super.key,
      required Null Function() onPasswordVisibilityToggle,
      required bool passwordVisible});

  @override
  Widget build(BuildContext context) {
    return Padding(
      padding: const EdgeInsets.all(16),
      child: Column(
        mainAxisAlignment: MainAxisAlignment.center,
        children: <Widget>[
          TextFormField(
            decoration: const InputDecoration(
              labelText: 'Username',
              border: OutlineInputBorder(),
            ),
          ),
          const SizedBox(height: 16.0),
          TextFormField(
            decoration: const InputDecoration(
              labelText: 'Password',
              border: OutlineInputBorder(),
            ),
            obscureText: true,
          ),
          const SizedBox(height: 16.0),
          ElevatedButton(
            onPressed: () => {
              // Use go route to home page
            },
            child: const Text('Login'),
          ),
        ],
      ),
    );
  }
}
```

## 2. Home Screen
```
class HomeScreen extends StatefulWidget {
  const HomeScreen({Key? key}) : super(key: key);

  static const routeName = '/home-screen';

  @override
  State<HomeScreen> createState() => _HomeScreenState();
}

class _HomeScreenState extends State<HomeScreen> {
  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        backgroundColor: Theme.of(context).colorScheme.inversePrimary,
        title: const Text('Home Screen'),
        centerTitle: true,
      ),
      body: const Center(
        child: Text('Home Screen'),
      ),
    );
  }
}
```

## 3. Product listing screen

product_listing_screen.dart
```
class ProductListingScreen extends StatefulWidget {
  const ProductListingScreen({Key? key}) : super(key: key);

  @override
  State<ProductListingScreen> createState() => _ProductListingScreenState();
}

class _ProductListingScreenState extends State<ProductListingScreen> {
  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        backgroundColor: Theme.of(context).colorScheme.inversePrimary,
        title: const Text('Product Listing'),
        centerTitle: true,
      ),
      body: const ProductListingWidget(),
    );
  }
}

```

product_listing_widget.dart
```
class ProductListingWidget extends StatelessWidget {
  const ProductListingWidget({Key? key}) : super(key: key);

  @override
  Widget build(BuildContext context) {
    return ListView.builder(
      itemCount: 10,
      itemBuilder: (BuildContext context, int index) => ListTile(
          leading: const FlutterLogo(),
          title: Text('Product $index'),
          subtitle: Text('Description of product $index'),
          trailing: const Icon(Icons.chevron_right),
          onTap: () => {
                //Go route to detail page with /product/:id
              }),
    );
  }
}

```

## 4. Product detail screen

product_detail_screen.dart
```
class ProductDetailScreen extends StatefulWidget {
  const ProductDetailScreen({Key? key, required this.productId})
      : super(key: key);

  final String productId;

  @override
  State<ProductDetailScreen> createState() => _ProductDetailScreenState();
}

class _ProductDetailScreenState extends State<ProductDetailScreen> {
  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        backgroundColor: Theme.of(context).colorScheme.inversePrimary,
        title: const Text('Product Detail'),
        centerTitle: true,
      ),
      body: ProductDetailWidget(productId: widget.productId),
    );
  }
}

```

product_detail_widget.dart
```
class ProductDetailWidget extends StatelessWidget {
  const ProductDetailWidget({Key? key, required this.productId})
      : super(key: key);

  final String productId;

  @override
  Widget build(BuildContext context) {
    return Center(
      child: Text('Product Detail $productId'),
    );
  }
}
```

## 5. Profile screen

profile_screen.dart
```
class ProfileScreen extends StatelessWidget {
  const ProfileScreen({super.key});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
        appBar: AppBar(
          backgroundColor: Theme.of(context).colorScheme.inversePrimary,
          title: const Text('Profile Screen'),
          centerTitle: true,
        ),
        body: Center(
          child: Column(
            mainAxisAlignment: MainAxisAlignment.center,
            children: [
              const Text('Profile Screen'),
              const SizedBox(height: 20),
              ElevatedButton(
                onPressed: () => {
                  // Go back to login screen
                },
                child: const Text('Log out'),
              ),
            ],
          ),
        ));
  }
}
```

## 6. Main screen :: Main layout of app
* Home screen
* Product listing screen
* Profile screen

main_screen.dart
```
class MainScreen extends StatefulWidget {
  const MainScreen({Key? key}) : super(key: key);

  @override
  State<MainScreen> createState() => _MainScreenState();
}

class _MainScreenState extends State<MainScreen> {
  int _currentIndex = 0;
  final List<Widget> _children = [
    const HomeScreen(),
    const ProductListingScreen(),
    const ProfileScreen(),
  ];

  @override
  Widget build(BuildContext context) {
    return Scaffold(
        body: _children[_currentIndex],
        bottomNavigationBar: BottomNavigationBar(
          selectedItemColor: Colors.blue,
          unselectedItemColor: Colors.grey,
          currentIndex: _currentIndex,
          onTap: (index) => {
            setState(() {
              _currentIndex = index;
            }),
          },
          items: const <BottomNavigationBarItem>[
            BottomNavigationBarItem(
              icon: Icon(Icons.home),
              label: 'Home',
            ),
            BottomNavigationBarItem(
              icon: Icon(Icons.search),
              label: 'Product',
            ),
            BottomNavigationBarItem(
              icon: Icon(Icons.person),
              label: 'Profile',
            ),
          ],
        ));
  }
}
```

## 7. Working with Router
* [go_router](https://pub.dev/packages/go_router)

### 7.1 Initial route
```
final GoRouter _router = GoRouter(
  routes: <RouteBase>[
    GoRoute(
      path: '/',
      builder: (BuildContext context, GoRouterState state) {
        return const LoginScreen();
      },
      routes: <RouteBase>[
        GoRoute(
          path: 'main',
          builder: (BuildContext context, GoRouterState state) {
            return const MainScreen();
          },
        ),
        GoRoute(
          path: 'home',
          builder: (BuildContext context, GoRouterState state) {
            return const HomeScreen();
          },
        ),
        GoRoute(
          path: 'product_listing',
          builder: (BuildContext context, GoRouterState state) {
            return const ProductListingScreen();
          },
        ),
        GoRoute(
          path: 'product/:id',
          builder: (BuildContext context, GoRouterState state) {
            // get value from path or query string
            var id = state.pathParameters['id'] ?? '';
            return ProductDetailScreen(productId: id);
          },
        ),
      ],
    ),
  ],
);
```

### 7.2 Add router to main context of app
```
class MyApp extends StatelessWidget {
  const MyApp({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp.router(
      routerConfig: _router,
    );
  }
}
```

### 7.3 Use go route from widget
```
// Replace current screen with new screen (can't go back)
context.replace('home'),

// Call with parameter and add current page to `back stack` (can go back)
context.push('/product/$index'),

```

## 8. Workshop with Login Screen
* Inputs validations
* Store login status

### 8.1 Inputs validations
* Using form
* Change from Stateless to Stateful

login_widget.dart
```
class LoginWidget extends StatefulWidget {
  const LoginWidget({super.key});

  @override
  State<StatefulWidget> createState() => _LoginWidgetState();
}

class _LoginWidgetState extends State<LoginWidget> {
   
  // Create Global key
  final _formLoginKey = GlobalKey<FormState>();

  @override
  Widget build(BuildContext context) {
    return Padding(
      padding: const EdgeInsets.all(16),
      child: Form(
          key: _formLoginKey,
          child: Column(
            mainAxisAlignment: MainAxisAlignment.center,
            children: <Widget>[
              TextFormField(
                // Add validator
                validator: (value) => value!.isEmpty ? 'Enter username' : null,
                decoration: const InputDecoration(
                  labelText: 'Username',
                  border: OutlineInputBorder(),
                ),
              ),
              const SizedBox(height: 16.0),
              TextFormField(
                // Add validator
                validator: (value) => value!.isEmpty ? 'Enter password' : null,
                decoration: const InputDecoration(
                  labelText: 'Password',
                  border: OutlineInputBorder(),
                ),
                obscureText: true,
              ),
              const SizedBox(height: 16.0),
              ElevatedButton(
                onPressed: () => {
                  
                  // Check state of validators
                  if (_formLoginKey.currentState!.validate())
                    {
                      context.replace('/main'),
                    }
                },
                child: const Text('Login'),
              ),
            ],
          )),
    );
  }
}
```

### 8.2 Get data from textfields
```
// Create controller
class _LoginWidgetState extends State<LoginWidget> {
  final _formLoginKey = GlobalKey<FormState>();
  final usernameController = TextEditingController();
  final passwordController = TextEditingController();

// Set controller
TextFormField(
   controller: usernameController,
)

// Get value
usernameController.text

```

## 9. Store login status
- [Shared preferences](https://pub.dev/packages/shared_preferences)
- [Secure storage](https://pub.dev/packages/flutter_secure_storage)
- Database
- External APIs

### 9.1 Working with shared preference
```
// Store user login status in shared preference
SharedPreferences.getInstance().then((prefs) {
  prefs.setBool('isLogin', true);
}),

// Remove user login status from shared preference
SharedPreferences.getInstance().then((prefs) {
  prefs.remove('isLogin');
}),
```

### 9.2 Create App Service to manage state of user/app

app_service.dart
```
import 'package:flutter/material.dart';
import 'package:shared_preferences/shared_preferences.dart';

class AppService extends ChangeNotifier {
  bool isLogged = false;

  // Singleton class
  AppService._();
  static final AppService instance = AppService._();
  final navigatorKey = GlobalKey<NavigatorState>();
  BuildContext get context => navigatorKey.currentContext!;

  void checkLoggedIn() async {
    SharedPreferences prefs = await SharedPreferences.getInstance();
    bool result = ((prefs.getBool('isLogin') ?? false));
    isLogged = result;
    notifyListeners();
  }

  void removeLogin() async {
    SharedPreferences prefs = await SharedPreferences.getInstance();
    prefs.remove('isLogin');
    isLogged = false;
    notifyListeners();
  }

  void saveLogin() async {
    SharedPreferences prefs = await SharedPreferences.getInstance();
    prefs.setBool('isLogin', true);
    isLogged = true;
    notifyListeners();
  }
}
```

### 9.3 Try to edit Router
```
final GoRouter _router = GoRouter(
  redirect: _redirect,
  refreshListenable: AppService.instance,
  navigatorKey: AppService.instance.navigatorKey,
  routes: <RouteBase>[
    ...
    ),
  ],
);
```

### 9.4 Create _redirect function to manage state of app's 
```
String? _redirect(BuildContext context, GoRouterState state) {
  final isLoggedIn = AppService.instance.isLogged;

  if (!isLoggedIn && state.matchedLocation != '/') {
    return '/';
  } else if (isLoggedIn && state.matchedLocation == '/') {
    return '/main';
  }
  return null;
}
```

### 9.5 Create data when login success
```
saveLogin(String username) async {
    AppService.instance.saveLogin();
}
```

### 9.5 Remove data when logout
```
removeLogin() async {
  AppService.instance.removeLogin();
}
```




