# Workshop day 2

## Login screen
```
```

## Main screen
```
```


## Home screen
```
```


## Product listing screen
```
```

## Product detail screen
```
```

## User screen
```
```


## Working with Router
* go_route

### 1. Initial route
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

### 2. Add router to main context of app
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

### 3. Use go route from widget
```
// Replace current screen with new screen (can't go back)
context.replace('home'),

// Call with parameter and add current page to `back stack` (can go back)
context.push('/product/$index'),

```