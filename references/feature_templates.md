# Feature Layer Base Templates (Strict Clean Architecture)

Use these templates when scaffolding a feature under `lib/features/<feature>/` (`Workflow 2`). Example below uses `<feature>` = `items` and entity `Item`.

---

## 1. Domain Layer

### `domain/entities/item_entity.dart`
```dart
import 'package:equatable/equatable.dart';

class ItemEntity extends Equatable {
  final String id;
  final String title;

  const ItemEntity({
    required this.id,
    required this.title,
  });

  @override
  List<Object?> get props => [id, title];
}
```

### `domain/repos/items_repo.dart`
```dart
import 'package:fpdart/fpdart.dart';
import 'package:<app_name>/core/errors/failures.dart';
import 'package:<app_name>/features/items/domain/entities/item_entity.dart';

abstract class ItemsRepo {
  Future<Either<Failure, List<ItemEntity>>> fetchItems({int pageNumber = 0});
}
```

### `domain/use_cases/fetch_items_use_case.dart`
```dart
import 'package:fpdart/fpdart.dart';
import 'package:<app_name>/core/errors/failures.dart';
import 'package:<app_name>/core/use_cases/use_case.dart';
import 'package:<app_name>/features/items/domain/entities/item_entity.dart';
import 'package:<app_name>/features/items/domain/repos/items_repo.dart';

class FetchItemsUseCase extends UseCase<List<ItemEntity>, int> {
  final ItemsRepo _repo;

  FetchItemsUseCase(this._repo);

  @override
  Future<Either<Failure, List<ItemEntity>>> call(int pageNumber) {
    return _repo.fetchItems(pageNumber: pageNumber);
  }
}
```

---

## 2. Data Layer

### `data/models/item_model.dart`
```dart
import 'package:<app_name>/features/items/domain/entities/item_entity.dart';

class ItemModel extends ItemEntity {
  const ItemModel({
    required super.id,
    required super.title,
  });

  factory ItemModel.fromJson(Map<String, dynamic> json) {
    return ItemModel(
      id: (json['id'] ?? '').toString(),
      title: (json['title'] ?? '').toString(),
    );
  }

  Map<String, dynamic> toJson() => {
        'id': id,
        'title': title,
      };
}
```

### `data/data_sources/items_remote_data_source.dart`
```dart
import 'package:<app_name>/core/services/api_service.dart';
import 'package:<app_name>/features/items/data/models/item_model.dart';

abstract class ItemsRemoteDataSource {
  Future<List<ItemModel>> fetchItems({int pageNumber = 0});
}

class ItemsRemoteDataSourceImpl implements ItemsRemoteDataSource {
  final ApiService _apiService;

  ItemsRemoteDataSourceImpl(this._apiService);

  @override
  Future<List<ItemModel>> fetchItems({int pageNumber = 0}) async {
    final data = await _apiService.get(endPoint: 'items?page=$pageNumber');
    final rawList = (data['items'] as List<dynamic>?) ?? const [];
    return rawList
        .whereType<Map<String, dynamic>>()
        .map(ItemModel.fromJson)
        .toList();
  }
}
```

### `data/data_sources/items_local_data_source.dart` *(include when caching/offline/pagination/drafts apply)*
```dart
import 'package:<app_name>/features/items/domain/entities/item_entity.dart';

abstract class ItemsLocalDataSource {
  List<ItemEntity> fetchItems({int pageNumber = 0});
  Future<void> cacheItems(List<ItemEntity> items);
}

class ItemsLocalDataSourceImpl implements ItemsLocalDataSource {
  static const int _pageSize = 10;

  // Inject Hive Box / SharedPreferences / SQLite DAO here
  @override
  List<ItemEntity> fetchItems({int pageNumber = 0}) {
    final startIndex = pageNumber * _pageSize;
    final endIndex = (pageNumber + 1) * _pageSize;
    final cached = <ItemEntity>[]; // Read from Hive/DB
    if (startIndex >= cached.length) return const [];
    final safeEnd = endIndex > cached.length ? cached.length : endIndex;
    return cached.sublist(startIndex, safeEnd);
  }

  @override
  Future<void> cacheItems(List<ItemEntity> items) async {
    // Save to Hive / DB
  }
}
```

### `data/repos/items_repo_impl.dart`
```dart
import 'package:dio/dio.dart';
import 'package:fpdart/fpdart.dart';
import 'package:<app_name>/core/errors/exceptions.dart';
import 'package:<app_name>/core/errors/failures.dart';
import 'package:<app_name>/features/items/data/data_sources/items_local_data_source.dart';
import 'package:<app_name>/features/items/data/data_sources/items_remote_data_source.dart';
import 'package:<app_name>/features/items/domain/entities/item_entity.dart';
import 'package:<app_name>/features/items/domain/repos/items_repo.dart';

class ItemsRepoImpl implements ItemsRepo {
  final ItemsRemoteDataSource _remoteDataSource;
  final ItemsLocalDataSource? _localDataSource;

  ItemsRepoImpl({
    required ItemsRemoteDataSource remoteDataSource,
    ItemsLocalDataSource? localDataSource,
  })  : _remoteDataSource = remoteDataSource,
        _localDataSource = localDataSource;

  @override
  Future<Either<Failure, List<ItemEntity>>> fetchItems({int pageNumber = 0}) async {
    try {
      if (_localDataSource != null) {
        final cached = _localDataSource.fetchItems(pageNumber: pageNumber);
        if (cached.isNotEmpty) {
          return Right(cached);
        }
      }

      final remoteItems = await _remoteDataSource.fetchItems(pageNumber: pageNumber);
      if (_localDataSource != null && remoteItems.isNotEmpty) {
        await _localDataSource.cacheItems(remoteItems);
      }
      return Right(remoteItems);
    } on DioException catch (e) {
      return Left(ServerFailure.fromDioException(e));
    } on CustomException catch (e) {
      return Left(ServerFailure(e.message));
    } catch (e) {
      return Left(ServerFailure(e.toString()));
    }
  }
}
```

---

## 3. Presentation Layer

### `presentation/manager/items_cubit/items_state.dart`
```dart
import 'package:flutter/foundation.dart';
import 'package:<app_name>/features/items/domain/entities/item_entity.dart';

@immutable
sealed class ItemsState {}

final class ItemsInitial extends ItemsState {}

final class ItemsLoading extends ItemsState {}

final class ItemsPaginationLoading extends ItemsState {}

final class ItemsSuccess extends ItemsState {
  final List<ItemEntity> items;
  ItemsSuccess(this.items);
}

final class ItemsFailure extends ItemsState {
  final String message;
  ItemsFailure(this.message);
}

final class ItemsPaginationFailure extends ItemsState {
  final String message;
  ItemsPaginationFailure(this.message);
}
```

### `presentation/manager/items_cubit/items_cubit.dart`
```dart
import 'package:flutter_bloc/flutter_bloc.dart';
import 'package:<app_name>/features/items/domain/use_cases/fetch_items_use_case.dart';
import 'package:<app_name>/features/items/presentation/manager/items_cubit/items_state.dart';

class ItemsCubit extends Cubit<ItemsState> {
  final FetchItemsUseCase _fetchItemsUseCase;

  ItemsCubit(this._fetchItemsUseCase) : super(ItemsInitial());

  Future<void> fetchItems({int pageNumber = 0}) async {
    emit(pageNumber == 0 ? ItemsLoading() : ItemsPaginationLoading());

    final result = await _fetchItemsUseCase(pageNumber);
    result.fold(
      (failure) => emit(
        pageNumber == 0
            ? ItemsFailure(failure.message)
            : ItemsPaginationFailure(failure.message),
      ),
      (items) => emit(ItemsSuccess(items)),
    );
  }
}
```

### `presentation/views/items_view.dart`
```dart
import 'package:flutter/material.dart';
import 'package:flutter_bloc/flutter_bloc.dart';
import 'package:<app_name>/core/services/get_it_service.dart';
import 'package:<app_name>/core/widgets/custom_app_bar.dart';
import 'package:<app_name>/features/items/presentation/manager/items_cubit/items_cubit.dart';
import 'package:<app_name>/features/items/presentation/views/widgets/items_view_body.dart';

class ItemsView extends StatelessWidget {
  static const String routeName = '/items';

  const ItemsView({super.key});

  @override
  Widget build(BuildContext context) {
    return BlocProvider(
      create: (_) => getIt<ItemsCubit>()..fetchItems(),
      child: const Scaffold(
        appBar: CustomAppBar(title: 'Items'),
        body: SafeArea(child: ItemsViewBody()),
      ),
    );
  }
}
```

### `presentation/views/widgets/items_view_body.dart` + `items_list_bloc_consumer.dart`
```dart
// items_view_body.dart
import 'package:flutter/material.dart';
import 'items_list_bloc_consumer.dart';

class ItemsViewBody extends StatelessWidget {
  const ItemsViewBody({super.key});

  @override
  Widget build(BuildContext context) {
    return const Padding(
      padding: EdgeInsets.symmetric(horizontal: 16),
      child: Column(
        children: [
          Expanded(child: ItemsListBlocConsumer()),
        ],
      ),
    );
  }
}
```

```dart
// items_list_bloc_consumer.dart
import 'package:flutter/material.dart';
import 'package:flutter_bloc/flutter_bloc.dart';
import 'package:<app_name>/core/helper_functions/custom_toast.dart';
import 'package:<app_name>/features/items/domain/entities/item_entity.dart';
import 'package:<app_name>/features/items/presentation/manager/items_cubit/items_cubit.dart';
import 'package:<app_name>/features/items/presentation/manager/items_cubit/items_state.dart';

class ItemsListBlocConsumer extends StatefulWidget {
  const ItemsListBlocConsumer({super.key});

  @override
  State<ItemsListBlocConsumer> createState() => _ItemsListBlocConsumerState();
}

class _ItemsListBlocConsumerState extends State<ItemsListBlocConsumer> {
  final List<ItemEntity> _items = [];

  @override
  Widget build(BuildContext context) {
    return BlocConsumer<ItemsCubit, ItemsState>(
      listener: (context, state) {
        if (state is ItemsSuccess) {
          _items.addAll(state.items);
        } else if (state is ItemsPaginationFailure) {
          CustomToast.show(context: context, message: state.message, type: ToastType.error);
        }
      },
      builder: (context, state) {
        if (state is ItemsSuccess ||
            state is ItemsPaginationLoading ||
            state is ItemsPaginationFailure) {
          return ListView.builder(
            itemCount: _items.length,
            itemBuilder: (_, index) => ListTile(title: Text(_items[index].title)),
          );
        } else if (state is ItemsFailure) {
          return Center(child: Text(state.message));
        }
        return const Center(child: CircularProgressIndicator());
      },
    );
  }
}
```

---

## 4. Wiring into `get_it_service.dart` & `on_generate_route.dart`

```dart
// In setupGetit():
getIt.registerLazySingleton<ItemsRemoteDataSource>(
  () => ItemsRemoteDataSourceImpl(getIt<ApiService>()),
);
getIt.registerLazySingleton<ItemsLocalDataSource>(
  () => ItemsLocalDataSourceImpl(),
);
getIt.registerLazySingleton<ItemsRepo>(
  () => ItemsRepoImpl(
    remoteDataSource: getIt<ItemsRemoteDataSource>(),
    localDataSource: getIt<ItemsLocalDataSource>(),
  ),
);
getIt.registerLazySingleton<FetchItemsUseCase>(
  () => FetchItemsUseCase(getIt<ItemsRepo>()),
);
getIt.registerFactory<ItemsCubit>(
  () => ItemsCubit(getIt<FetchItemsUseCase>()),
);
```

```dart
// In onGenerateRoute():
case ItemsView.routeName:
  return MaterialPageRoute(builder: (_) => const ItemsView());
```
