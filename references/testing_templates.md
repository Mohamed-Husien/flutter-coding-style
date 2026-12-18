# Unit Testing Templates (`mocktail` + `bloc_test`)

Use these templates whenever generating `test/features/<feature>/` alongside a Strict Clean Architecture feature.

---

## Recommended `dev_dependencies` (`pubspec.yaml`)

```yaml
dev_dependencies:
  flutter_test:
    sdk: flutter
  bloc_test: ^10.0.0
  mocktail: ^1.0.4
```

---

## 1. UseCase Unit Test (`test/features/items/domain/use_cases/fetch_items_use_case_test.dart`)

```dart
import 'package:flutter_test/flutter_test.dart';
import 'package:fpdart/fpdart.dart';
import 'package:mocktail/mocktail.dart';
import 'package:<app_name>/core/errors/failures.dart';
import 'package:<app_name>/features/items/domain/entities/item_entity.dart';
import 'package:<app_name>/features/items/domain/repos/items_repo.dart';
import 'package:<app_name>/features/items/domain/use_cases/fetch_items_use_case.dart';

class MockItemsRepo extends Mock implements ItemsRepo {}

void main() {
  late MockItemsRepo mockRepo;
  late FetchItemsUseCase useCase;

  setUp(() {
    mockRepo = MockItemsRepo();
    useCase = FetchItemsUseCase(mockRepo);
  });

  const tItems = [ItemEntity(id: '1', title: 'Test Item')];

  test('returns Right(List<ItemEntity>) when repo succeeds', () async {
    when(() => mockRepo.fetchItems(pageNumber: 0))
        .thenAnswer((_) async => const Right(tItems));

    final result = await useCase(0);

    expect(result, const Right<Failure, List<ItemEntity>>(tItems));
    verify(() => mockRepo.fetchItems(pageNumber: 0)).called(1);
    verifyNoMoreInteractions(mockRepo);
  });

  test('returns Left(ServerFailure) when repo fails', () async {
    const failure = ServerFailure('Network error');
    when(() => mockRepo.fetchItems(pageNumber: 0))
        .thenAnswer((_) async => const Left(failure));

    final result = await useCase(0);

    expect(result, const Left<Failure, List<ItemEntity>>(failure));
  });
}
```

---

## 2. Repository Implementation Test (`test/features/items/data/repos/items_repo_impl_test.dart`)

Tests both **cache-hit**, **cache-miss -> remote -> cache-write**, and **exception -> Failure** mapping.

```dart
import 'package:dio/dio.dart';
import 'package:flutter_test/flutter_test.dart';
import 'package:mocktail/mocktail.dart';
import 'package:<app_name>/core/errors/failures.dart';
import 'package:<app_name>/features/items/data/data_sources/items_local_data_source.dart';
import 'package:<app_name>/features/items/data/data_sources/items_remote_data_source.dart';
import 'package:<app_name>/features/items/data/models/item_model.dart';
import 'package:<app_name>/features/items/data/repos/items_repo_impl.dart';

class MockRemoteDataSource extends Mock implements ItemsRemoteDataSource {}
class MockLocalDataSource extends Mock implements ItemsLocalDataSource {}

void main() {
  late MockRemoteDataSource remote;
  late MockLocalDataSource local;
  late ItemsRepoImpl repo;

  setUp(() {
    remote = MockRemoteDataSource();
    local = MockLocalDataSource();
    repo = ItemsRepoImpl(remoteDataSource: remote, localDataSource: local);
  });

  const tModels = [ItemModel(id: '1', title: 'Cached')];

  test('returns cached items without calling remote when cache is non-empty', () async {
    when(() => local.fetchItems(pageNumber: 0)).thenReturn(tModels);

    final result = await repo.fetchItems(pageNumber: 0);

    expect(result.isRight(), isTrue);
    verify(() => local.fetchItems(pageNumber: 0)).called(1);
    verifyNever(() => remote.fetchItems(pageNumber: any(named: 'pageNumber')));
  });

  test('fetches remote and caches when local cache is empty', () async {
    when(() => local.fetchItems(pageNumber: 0)).thenReturn(const []);
    when(() => remote.fetchItems(pageNumber: 0)).thenAnswer((_) async => tModels);
    when(() => local.cacheItems(tModels)).thenAnswer((_) async {});

    final result = await repo.fetchItems(pageNumber: 0);

    expect(result.isRight(), isTrue);
    verify(() => remote.fetchItems(pageNumber: 0)).called(1);
    verify(() => local.cacheItems(tModels)).called(1);
  });

  test('maps DioException to Left(ServerFailure)', () async {
    when(() => local.fetchItems(pageNumber: 0)).thenReturn(const []);
    when(() => remote.fetchItems(pageNumber: 0)).thenThrow(
      DioException(
        requestOptions: RequestOptions(path: '/items'),
        type: DioExceptionType.connectionError,
      ),
    );

    final result = await repo.fetchItems(pageNumber: 0);

    expect(result.isLeft(), isTrue);
    result.fold(
      (failure) => expect(failure, isA<ServerFailure>()),
      (_) => fail('Expected failure'),
    );
  });
}
```

---

## 3. Cubit Test (`test/features/items/presentation/manager/items_cubit_test.dart`)

```dart
import 'package:bloc_test/bloc_test.dart';
import 'package:flutter_test/flutter_test.dart';
import 'package:fpdart/fpdart.dart';
import 'package:mocktail/mocktail.dart';
import 'package:<app_name>/core/errors/failures.dart';
import 'package:<app_name>/features/items/domain/entities/item_entity.dart';
import 'package:<app_name>/features/items/domain/use_cases/fetch_items_use_case.dart';
import 'package:<app_name>/features/items/presentation/manager/items_cubit/items_cubit.dart';
import 'package:<app_name>/features/items/presentation/manager/items_cubit/items_state.dart';

class MockFetchItemsUseCase extends Mock implements FetchItemsUseCase {}

void main() {
  late MockFetchItemsUseCase mockUseCase;

  setUp(() {
    mockUseCase = MockFetchItemsUseCase();
  });

  const tItems = [ItemEntity(id: '1', title: 'Item 1')];

  blocTest<ItemsCubit, ItemsState>(
    'emits [ItemsLoading, ItemsSuccess] when fetchItems(pageNumber: 0) succeeds',
    build: () {
      when(() => mockUseCase(0)).thenAnswer((_) async => const Right(tItems));
      return ItemsCubit(mockUseCase);
    },
    act: (cubit) => cubit.fetchItems(),
    expect: () => [
      isA<ItemsLoading>(),
      isA<ItemsSuccess>().having((s) => s.items, 'items', tItems),
    ],
  );

  blocTest<ItemsCubit, ItemsState>(
    'emits [ItemsLoading, ItemsFailure] when fetchItems(pageNumber: 0) fails',
    build: () {
      when(() => mockUseCase(0))
          .thenAnswer((_) async => const Left(ServerFailure('Server error')));
      return ItemsCubit(mockUseCase);
    },
    act: (cubit) => cubit.fetchItems(),
    expect: () => [
      isA<ItemsLoading>(),
      isA<ItemsFailure>().having((s) => s.message, 'message', 'Server error'),
    ],
  );
}
```

---

## 4. Widget Test (`test/features/items/presentation/views/items_view_test.dart`)

```dart
import 'package:bloc_test/bloc_test.dart';
import 'package:flutter/material.dart';
import 'package:flutter_bloc/flutter_bloc.dart';
import 'package:flutter_test/flutter_test.dart';
import 'package:mocktail/mocktail.dart';
import 'package:<app_name>/features/items/domain/entities/item_entity.dart';
import 'package:<app_name>/features/items/presentation/manager/items_cubit/items_cubit.dart';
import 'package:<app_name>/features/items/presentation/manager/items_cubit/items_state.dart';
import 'package:<app_name>/features/items/presentation/views/widgets/items_view_body.dart';

class MockItemsCubit extends MockCubit<ItemsState> implements ItemsCubit {}

void main() {
  late MockItemsCubit mockCubit;

  setUp(() {
    mockCubit = MockItemsCubit();
  });

  Widget createWidgetUnderTest() {
    return MaterialApp(
      home: BlocProvider<ItemsCubit>.value(
        value: mockCubit,
        child: const Scaffold(body: ItemsViewBody()),
      ),
    );
  }

  testWidgets('renders items list when state is ItemsSuccess', (tester) async {
    when(() => mockCubit.state).thenReturn(
      ItemsSuccess(const [ItemEntity(id: '1', title: 'Sample Item')]),
    );

    await tester.pumpWidget(createWidgetUnderTest());

    expect(find.text('Sample Item'), findsOneWidget);
  });
}
```
