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

````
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
