# Core Layer Base Templates

Use these templates when bootstrapping an empty Flutter project (`Workflow 1`). Replace `<app_name>` with the project's package name from `pubspec.yaml`.

---

## 1. `lib/core/errors/failures.dart`

```dart
import 'package:dio/dio.dart';

abstract class Failure {
  final String message;

  const Failure(this.message);
}

class ServerFailure extends Failure {
  const ServerFailure(super.message);

  factory ServerFailure.fromDioException(DioException dioException) {
    switch (dioException.type) {
      case DioExceptionType.connectionTimeout:
        return const ServerFailure('Connection timeout with the server.');
      case DioExceptionType.sendTimeout:
        return const ServerFailure('Send timeout with the server.');
      case DioExceptionType.receiveTimeout:
        return const ServerFailure('Receive timeout with the server.');
      case DioExceptionType.badCertificate:
        return const ServerFailure('Invalid security certificate.');
      case DioExceptionType.badResponse:
        return ServerFailure.fromBadResponse(
          dioException.response?.statusCode ?? 0,
          dioException.response?.data,
        );
      case DioExceptionType.cancel:
        return const ServerFailure('Request was cancelled.');
      case DioExceptionType.connectionError:
        return const ServerFailure('No internet connection.');
      case DioExceptionType.unknown:
        return const ServerFailure('Unexpected error, please try again later.');
    }
  }

  factory ServerFailure.fromBadResponse(int statusCode, dynamic response) {
    if (statusCode == 400 || statusCode == 401 || statusCode == 403) {
      final serverMessage = response is Map<String, dynamic>
          ? (response['message'] ?? response['error']?['message'])?.toString()
          : null;
      return ServerFailure(serverMessage ?? 'Unauthorized or invalid request.');
    } else if (statusCode == 404) {
      return const ServerFailure('Your request was not found, please try later.');
    } else if (statusCode >= 500) {
      return const ServerFailure('Internal server error, please try later.');
    }
    return const ServerFailure('Something went wrong, please try again later.');
  }
}

class CacheFailure extends Failure {
  const CacheFailure(super.message);
}
```

---

## 2. `lib/core/errors/exceptions.dart`

```dart
class CustomException implements Exception {
  final String message;

  const CustomException({required this.message});

  @override
  String toString() => message;
}
```

---

## 3. `lib/core/use_cases/use_case.dart`

```dart
import 'package:fpdart/fpdart.dart';
import 'package:equatable/equatable.dart';
import 'package:<app_name>/core/errors/failures.dart';

abstract class UseCase<ResultType, Params> {
  Future<Either<Failure, ResultType>> call(Params params);
}

class NoParams extends Equatable {
  const NoParams();

  @override
  List<Object?> get props => const [];
}
```

---

## 4. `lib/core/services/get_it_service.dart`

```dart
import 'package:dio/dio.dart';
import 'package:get_it/get_it.dart';

final getIt = GetIt.instance;

void setupGetit() {
  // Core Services
  getIt.registerLazySingleton<Dio>(() => Dio());
  // getIt.registerLazySingleton<ApiService>(() => ApiService(getIt<Dio>()));

  // Register Features below:
  // DataSources -> Repos -> UseCases -> Cubits (registerFactory)
}
```

---

## 5. `lib/core/services/custom_bloc_observer.dart`

```dart
import 'dart:developer' as developer;
import 'package:flutter/foundation.dart';
import 'package:flutter_bloc/flutter_bloc.dart';

class CustomBlocObserver extends BlocObserver {
  @override
  void onChange(BlocBase<dynamic> bloc, Change<dynamic> change) {
    super.onChange(bloc, change);
    if (kDebugMode) {
      developer.log('${bloc.runtimeType} $change', name: 'BlocObserver');
    }
  }

  @override
  void onError(BlocBase<dynamic> bloc, Object error, StackTrace stackTrace) {
    if (kDebugMode) {
      developer.log(
        'Error in ${bloc.runtimeType}: $error',
        name: 'BlocObserver',
        error: error,
        stackTrace: stackTrace,
      );
    }
    super.onError(bloc, error, stackTrace);
  }
}
```

---

## 6. `lib/core/services/shared_preference_singlton.dart`

```dart
import 'package:shared_preferences/shared_preferences.dart';

class Prefes {
  static late SharedPreferences _instance;

  static Future<void> init() async {
    _instance = await SharedPreferences.getInstance();
  }

  static Future<void> setBool(String key, bool value) =>
      _instance.setBool(key, value);

  static bool getBool(String key) => _instance.getBool(key) ?? false;

  static Future<void> setString(String key, String value) =>
      _instance.setString(key, value);

  static String getString(String key) => _instance.getString(key) ?? '';

  static Future<void> remove(String key) => _instance.remove(key);
}
```

---

## 7. `lib/core/helper_functions/on_generate_route.dart`

```dart
import 'package:flutter/material.dart';

Route<dynamic> onGenerateRoute(RouteSettings settings) {
  switch (settings.name) {
    // case SplashView.routeName:
    //   return MaterialPageRoute(builder: (_) => const SplashView());
    default:
      return MaterialPageRoute(
        builder: (_) => const Scaffold(
          body: Center(child: Text('Route not found!')),
        ),
      );
  }
}
```

> **Optional RBAC Route Guard:** For multi-role apps, declare `const Map<String, Set<UserRole>> _routeRoles = {...};` and wrap protected routes with `_guarded(settings, (_) => const TargetView())`, returning `UnauthorizedView` when the active user's role is missing or disallowed.

---

## 8. `lib/core/utils/app_colors.dart`, `app_text_styles.dart`, `app_decorations.dart`

```dart
// app_colors.dart
import 'package:flutter/material.dart';

abstract class AppColors {
  static const Color primaryColor = Color(0xFF0E73C5);
  static const Color secondaryColor = Color(0xFF22B14C);
  static const Color bgLight = Color(0xFFF8FAFC);
  static const Color cardWhite = Color(0xFFFFFFFF);
  static const Color textPrimary = Color(0xFF0F172A);
  static const Color textMuted = Color(0xFF64748B);
  static const Color borderSubtle = Color(0xFFE2E8F0);
  static const Color errorColor = Color(0xFFE11D48);
}
```

```dart
// app_text_styles.dart
import 'package:flutter/material.dart';

abstract class TextStyles {
  static const TextStyle bold24 = TextStyle(fontWeight: FontWeight.bold, fontSize: 24);
  static const TextStyle bold20 = TextStyle(fontWeight: FontWeight.bold, fontSize: 20);
  static const TextStyle bold18 = TextStyle(fontWeight: FontWeight.bold, fontSize: 18);
  static const TextStyle bold16 = TextStyle(fontWeight: FontWeight.bold, fontSize: 16);
  static const TextStyle bold14 = TextStyle(fontWeight: FontWeight.bold, fontSize: 14);

  static const TextStyle semiBold16 = TextStyle(fontWeight: FontWeight.w600, fontSize: 16);
  static const TextStyle semiBold14 = TextStyle(fontWeight: FontWeight.w600, fontSize: 14);
  static const TextStyle semiBold12 = TextStyle(fontWeight: FontWeight.w600, fontSize: 12);

  static const TextStyle regular16 = TextStyle(fontWeight: FontWeight.normal, fontSize: 16);
  static const TextStyle regular14 = TextStyle(fontWeight: FontWeight.normal, fontSize: 14);
  static const TextStyle regular12 = TextStyle(fontWeight: FontWeight.normal, fontSize: 12);
}
```

```dart
// app_decorations.dart
import 'package:flutter/material.dart';
import 'app_colors.dart';

abstract class AppDecorations {
  static const double radiusSm = 8.0;
  static const double radiusMd = 12.0;
  static const double radiusLg = 16.0;

  static BoxDecoration cardDecoration({
    Color color = AppColors.cardWhite,
    Color borderColor = AppColors.borderSubtle,
    double radius = radiusLg,
    bool hasShadow = true,
  }) {
    return BoxDecoration(
      color: color,
      borderRadius: BorderRadius.circular(radius),
      border: Border.all(color: borderColor, width: 1.0),
      boxShadow: hasShadow
          ? const [
              BoxShadow(
                color: Color(0x0A000000),
                blurRadius: 12,
                offset: Offset(0, 4),
              ),
            ]
          : null,
    );
  }
}
```

---

## 9. `lib/core/widgets/custom_button.dart`

```dart
import 'package:flutter/material.dart';
import 'package:<app_name>/core/utils/app_colors.dart';
import 'package:<app_name>/core/utils/app_text_styles.dart';

class CustomButton extends StatelessWidget {
  final String text;
  final VoidCallback? onPressed;
  final Color? backgroundColor;
  final Color? textColor;
  final Widget? icon;
  final bool isLoading;
  final double? width;
  final double height;
  final double borderRadius;
  final TextStyle? textStyle;

  const CustomButton({
    super.key,
    required this.text,
    required this.onPressed,
    this.backgroundColor,
    this.textColor,
    this.icon,
    this.isLoading = false,
    this.width = double.infinity,
    this.height = 52,
    this.borderRadius = 14,
    this.textStyle,
  });

  @override
  Widget build(BuildContext context) {
    final bg = backgroundColor ?? AppColors.primaryColor;
    final fg = textColor ?? Colors.white;

    return SizedBox(
      width: width,
      height: height,
      child: ElevatedButton(
        style: ElevatedButton.styleFrom(
          backgroundColor: bg,
          foregroundColor: fg,
          disabledBackgroundColor: bg.withValues(alpha: 0.55),
          elevation: 0,
          shape: RoundedRectangleBorder(
            borderRadius: BorderRadius.circular(borderRadius),
          ),
        ),
        onPressed: isLoading ? null : onPressed,
        child: isLoading
            ? SizedBox(
                width: 22,
                height: 22,
                child: CircularProgressIndicator(
                  color: fg,
                  strokeWidth: 2.4,
                ),
              )
            : Row(
                mainAxisAlignment: MainAxisAlignment.center,
                mainAxisSize: MainAxisSize.min,
                children: [
                  if (icon != null) ...[
                    icon!,
                    const SizedBox(width: 8),
                  ],
                  Text(
                    text,
                    style: textStyle ?? TextStyles.bold16.copyWith(color: fg),
                  ),
                ],
              ),
      ),
    );
  }
}
```

---

## 10. `lib/main.dart`

```dart
import 'package:flutter/material.dart';
import 'package:flutter_bloc/flutter_bloc.dart';
import 'package:flutter_localizations/flutter_localizations.dart';
import 'core/helper_functions/on_generate_route.dart';
import 'core/services/custom_bloc_observer.dart';
import 'core/services/get_it_service.dart';
import 'core/services/shared_preference_singlton.dart';
import 'core/utils/app_colors.dart';

final GlobalKey<NavigatorState> navigatorKey = GlobalKey<NavigatorState>();

Future<void> main() async {
  WidgetsFlutterBinding.ensureInitialized();
  Bloc.observer = CustomBlocObserver();
  await Prefes.init();
  setupGetit();
  runApp(const MyApp());
}

class MyApp extends StatelessWidget {
  const MyApp({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      navigatorKey: navigatorKey,
      debugShowCheckedModeBanner: false,
      theme: ThemeData(
        useMaterial3: true,
        fontFamily: 'Cairo',
        scaffoldBackgroundColor: AppColors.bgLight,
        colorScheme: ColorScheme.fromSeed(seedColor: AppColors.primaryColor),
      ),
      localizationsDelegates: const [
        // S.delegate,
        GlobalMaterialLocalizations.delegate,
        GlobalWidgetsLocalizations.delegate,
        GlobalCupertinoLocalizations.delegate,
      ],
      supportedLocales: const [Locale('ar'), Locale('en')],
      locale: const Locale('ar'),
      onGenerateRoute: onGenerateRoute,
      // initialRoute: SplashView.routeName,
    );
  }
}
```
