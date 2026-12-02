<!--
# Data fetching with resources

IMPORTANT: Route resources are in [developer preview](reference/releases#developer-preview).

The Angular Router integrates with Angular signals through the `resources` route configuration. This allows you to fetch data reactively using `Resource` APIs.
-->

<a id="data-fetching-with-resources"></a>

# 리소스로 데이터 가져오기

중요: 라우팅 규칙의 리소스는 [개발자 미리보기](reference/releases#developer-preview) 단계입니다.

Angular 라우터는 라우팅 규칙의 `resources` 설정을 통해 Angular 시그널과 통합됩니다. `Resource` API로 데이터를 반응형으로 가져올 수 있습니다.

<!--
## Why use route resources?

Route resources offer several advantages over traditional [data resolvers](/guide/routing/data-resolvers):

- **Parallel execution**: Route resources across all matched routes load concurrently instead of one route at a time.
- **Non-blocking data loading**: Use `nonBlocking()` to activate the route immediately and render loading skeletons or UI states while data loads in the background.
- **Reload without renavigation**: Call `.reload()` on individual resources or update signal parameters to refresh data without rerunning guards or rematching routes.
- **Reactive data fetching**: Resources integrate directly with Angular signals, automatically re-evaluating when signal dependencies change and exposing reactive status signals like `isLoading()` and `error()`.
-->

<a id="why-use-route-resources"></a>

## 라우팅 규칙 리소스를 사용하는 이유

라우팅 규칙 리소스는 기존 [데이터 리졸버](/guide/routing/data-resolvers)보다 다음과 같은 장점이 있습니다:

- **병렬 실행**: 매칭된 모든 라우팅 규칙의 리소스를 하나씩 차례로 로드하지 않고 동시에 로드합니다.
- **논블로킹 데이터 로딩**: `nonBlocking()`을 사용하면 라우팅 규칙을 즉시 활성화하고, 백그라운드에서 데이터를 로드하는 동안 스켈레톤 화면이나 로딩 상태를 표시할 수 있습니다.
- **내비게이션 없이 다시 로드**: 개별 리소스의 `.reload()`를 실행하거나 시그널 파라미터를 갱신하면 가드를 다시 실행하거나 라우팅 규칙을 다시 매칭하지 않고도 데이터를 갱신할 수 있습니다.
- **반응형 데이터 요청**: 리소스는 Angular 시그널과 직접 통합됩니다. 의존하는 시그널이 변경되면 자동으로 다시 평가하며, `isLoading()`, `error()` 같은 반응형 상태 시그널을 제공합니다.

<!--
## Enabling route resources

To enable route resources, provide `withRouterResources()` to your router configuration:

```ts
import {provideRouter, withComponentInputBinding, withRouterResources} from '@angular/router';
import {bootstrapApplication} from '@angular/platform-browser';

bootstrapApplication(App, {
  providers: [provideRouter(routes, withComponentInputBinding(), withRouterResources())],
});
```

TIP: Enable `withComponentInputBinding()` so the router can bind resolved resources directly to component inputs.
-->

<a id="enabling-route-resources"></a>

## 라우팅 규칙 리소스 활성화하기

라우팅 규칙 리소스를 활성화하려면 라우터 설정에 `withRouterResources()`를 추가하세요:

```ts
import {provideRouter, withComponentInputBinding, withRouterResources} from '@angular/router';
import {bootstrapApplication} from '@angular/platform-browser';

bootstrapApplication(App, {
  providers: [provideRouter(routes, withComponentInputBinding(), withRouterResources())],
});
```

TIP: 라우터가 리소스의 결과를 컴포넌트 입력 프로퍼티에 직접 바인딩할 수 있도록 `withComponentInputBinding()`을 활성화하세요.

<!--
## Defining route resources

You define resources on a route with the `resources` function. The function runs in an injection context, so you can use `inject()` to access services, API clients, or stores directly inside the route definition.

```angular-ts
import {Component, inject, input, resource} from '@angular/core';
import {Routes} from '@angular/router';
import {UserService} from './user.service';

const routes: Routes = [
  {
    path: 'user/:id',
    component: UserProfile,
    resources: (ctx) => {
      const userService = inject(UserService);
      return {
        user: resource({
          params: () => ctx.params()['id'],
          loader: ({params: id}) => userService.getUser(id),
        }),
      };
    },
  },
];

@Component({
  template: `<p>User: {{ user().name }}</p>`,
})
export class UserProfile {
  // The router binds only the value for blocking resources.
  user = input.required<User>();
}
```
-->

<a id="defining-route-resources"></a>

## 라우팅 규칙 리소스 정의하기

라우팅 규칙의 `resources` 함수로 리소스를 정의합니다. 이 함수는 주입 컨텍스트에서 실행되므로 라우팅 규칙 정의 안에서 `inject()`로 서비스, API 클라이언트, 스토어에 직접 접근할 수 있습니다.

```angular-ts
import {Component, inject, input, resource} from '@angular/core';
import {Routes} from '@angular/router';
import {UserService} from './user.service';

const routes: Routes = [
  {
    path: 'user/:id',
    component: UserProfile,
    resources: (ctx) => {
      const userService = inject(UserService);
      return {
        user: resource({
          params: () => ctx.params()['id'],
          loader: ({params: id}) => userService.getUser(id),
        }),
      };
    },
  },
];

@Component({
  template: `<p>사용자: {{ user().name }}</p>`,
})
export class UserProfile {
  // 블로킹 리소스는 라우터가 값만 바인딩합니다.
  user = input.required<User>();
}
```

<!--
### The `ResourceContext` object

The `resources` function receives a `ResourceContext` that provides:

- Route signals: `params`, `queryParams`, `fragment`, and `data`.
- `resources`: a signal of the resources inherited from ancestor routes. See [Resource inheritance](#resource-inheritance).
-->

<a id="the-resourcecontext-object"></a>

### `ResourceContext` 객체

`resources` 함수는 다음 정보를 제공하는 `ResourceContext`를 인자로 받습니다.

- 라우팅 규칙 시그널: `params`, `queryParams`, `fragment`, `data`.
- `resources`: 상위 라우팅 규칙에서 상속한 리소스의 시그널입니다. [리소스 상속](#resource-inheritance)을 참고하세요.

<!--
### Supported resource implementations

The `resources` function can return any Angular `Resource` implementation, such as `resource()`, `rxResource()`, or a custom resource.

```ts
import {Routes} from '@angular/router';
import {rxResource} from '@angular/core/rxjs-interop';

const routes: Routes = [
  {
    path: 'user/:id',
    component: UserProfile,
    resources: (ctx) => ({
      user: rxResource({
        params: () => ctx.params()['id'],
        stream: ({params: id}) => fetchUserObservable(id),
      }),
    }),
  },
];
```

NOTE: `rxResource` uses the `stream` property instead of `loader` to accept a function that returns an Observable.

The `resources` function can also be `async` and return a `Promise` if you need to perform asynchronous setup or dynamic imports before configuring resources:

```ts
resources: async (ctx) => {
  const injector = inject(Injector);
  const {fetchUserData} = await import('./user-api');
  return {
    user: resource({
      params: () => ctx.params()['id'],
      loader: ({params: id}) => fetchUserData(id),
      injector,
    }),
  };
},
```
-->

<a id="supported-resource-implementations"></a>

### 지원하는 리소스 구현

`resources` 함수는 `resource()`, `rxResource()`, 커스텀 리소스 등 Angular의 `Resource`를 구현한 객체를 반환할 수 있습니다.

```ts
import {Routes} from '@angular/router';
import {rxResource} from '@angular/core/rxjs-interop';

const routes: Routes = [
  {
    path: 'user/:id',
    component: UserProfile,
    resources: (ctx) => ({
      user: rxResource({
        params: () => ctx.params()['id'],
        stream: ({params: id}) => fetchUserObservable(id),
      }),
    }),
  },
];
```

참고: `rxResource`는 `loader` 대신 `stream` 프로퍼티로 옵저버블을 반환하는 함수를 받습니다.

리소스를 설정하기 전에 비동기 초기화나 동적 import가 필요하다면 `resources` 함수를 `async`로 선언하고 `Promise`를 반환할 수도 있습니다:

```ts
resources: async (ctx) => {
  const injector = inject(Injector);
  const {fetchUserData} = await import('./user-api');
  return {
    user: resource({
      params: () => ctx.params()['id'],
      loader: ({params: id}) => fetchUserData(id),
      injector,
    }),
  };
},
```

<!--
## Fine-grained change tracking with signals

A resource tracks the signals that its `params` function reads. Read the exact value you need so that the resource refetches only when that value changes:

```ts
resources: (ctx) => ({
  products: resource({
    // Tracks only the 'category' query parameter
    params: () => ctx.queryParams()['category'],
    loader: ({params: category}) => fetchProducts(category),
  }),
}),
```

A navigation that changes an unrelated query parameter, such as `?sort=desc` or `?page=2`, leaves `category` unchanged, so the resource does not refetch.

TIP: Read specific properties, such as `ctx.params()['id']`, instead of returning an entire parameters object, such as `ctx.params()`. The router creates a new object on every navigation, so returning the whole object refetches the resource even when the individual values are unchanged.
-->

<a id="fine-grained-change-tracking-with-signals"></a>

## 시그널로 변경을 세밀하게 추적하기

리소스는 `params` 함수가 읽는 시그널을 추적합니다. 필요한 값만 읽으면 해당 값이 바뀔 때만 데이터를 다시 가져옵니다:

```ts
resources: (ctx) => ({
  products: resource({
    // 'category' 쿼리 파라미터만 추적합니다.
    params: () => ctx.queryParams()['category'],
    loader: ({params: category}) => fetchProducts(category),
  }),
}),
```

내비게이션 중 `?sort=desc`나 `?page=2`처럼 관련 없는 쿼리 파라미터가 바뀌어도 `category`가 그대로라면 리소스는 데이터를 다시 가져오지 않습니다.

TIP: `ctx.params()`처럼 파라미터 객체 전체를 반환하지 말고 `ctx.params()['id']`처럼 특정 프로퍼티를 읽으세요. 라우터는 내비게이션마다 새 객체를 만들기 때문에 객체 전체를 반환하면 개별 값이 그대로여도 리소스가 데이터를 다시 가져옵니다.

<!--
## Parallel execution

Data resolvers execute sequentially from parent route to child route. If a parent route resolver takes 200ms, a child route resolver takes 300ms, and a grandchild route resolver takes 200ms, the navigation is blocked for 700ms.

Route resources across the matched route hierarchy run concurrently, so the same navigation completes in 300ms, the time of the slowest resource. Resources that depend on data from an ancestor route also set up immediately instead of waiting; see [Chaining a resource off an ancestor resource](#chaining-a-resource-off-an-ancestor-resource).

```mermaid
---
displayMode: compact
config:
  gantt:
    useWidth: 860
    leftPadding: 195
    rightPadding: 40
    barHeight: 34
    barGap: 4
    fontSize: 14
    sectionFontSize: 14
---
gantt
  dateFormat x
  axisFormat %Lms
  tickInterval 100millisecond
  todayMarker off
  section Data resolvers (700ms)
    Parent (200ms)     : 0, 200
    Child (300ms)      : active, 200, 500
    Grandchild (200ms) : done, 500, 700
    Route activates    : milestone, 699, 699
  section Route resources (300ms)
    Parent (200ms)     : 0, 200
    Child (300ms)      : active, 0, 300
    Grandchild (200ms) : done, 0, 200
    Route activates    : milestone, 300, 300
```
-->

<a id="parallel-execution"></a>

## 병렬 실행

데이터 리졸버는 부모 라우팅 규칙에서 자식 라우팅 규칙으로 순차 실행됩니다. 부모, 자식, 손자 라우팅 규칙의 리졸버에 각각 200ms, 300ms, 200ms가 걸리면 내비게이션은 700ms 동안 대기합니다.

매칭된 라우팅 규칙 계층의 리소스는 동시에 실행되므로, 같은 내비게이션을 가장 느린 리소스의 실행 시간인 300ms에 완료할 수 있습니다. 상위 라우팅 규칙의 데이터에 의존하는 리소스도 기다리지 않고 바로 초기화됩니다. [상위 리소스에 연결하기](#chaining-a-resource-off-an-ancestor-resource)를 참고하세요.

```mermaid
---
displayMode: compact
config:
  gantt:
    useWidth: 860
    leftPadding: 195
    rightPadding: 40
    barHeight: 34
    barGap: 4
    fontSize: 14
    sectionFontSize: 14
---
gantt
  dateFormat x
  axisFormat %Lms
  tickInterval 100millisecond
  todayMarker off
  section 데이터 리졸버 (700ms)
    부모 (200ms)     : 0, 200
    자식 (300ms)      : active, 200, 500
    손자 (200ms) : done, 500, 700
    라우팅 규칙 활성화    : milestone, 699, 699
  section 라우팅 규칙의 리소스 (300ms)
    부모 (200ms)     : 0, 200
    자식 (300ms)      : active, 0, 300
    손자 (200ms) : done, 0, 200
    라우팅 규칙 활성화    : milestone, 300, 300
```

<!--
## Resource inheritance

Every route inherits the resources of its ancestor routes. Angular exposes those inherited resources in two forms:

| API                                                               | Contains                                         | Behavior                                                                                        | Use it to                                                          |
| :---------------------------------------------------------------- | :----------------------------------------------- | :---------------------------------------------------------------------------------------------- | :----------------------------------------------------------------- |
| `ctx.resources()` inside a `resources` function                   | Ancestor resources only                          | The raw resources returned by ancestor `resources` functions. Their state is always live.       | Chain a resource off an ancestor resource                          |
| `ActivatedRoute.resources` and `ActivatedRouteSnapshot.resources` | The route's own resources and ancestor resources | Read-only resources managed by the router. Their state is frozen while a navigation is pending. | Read data or call `reload()` from a component, directive, or guard |

If a route defines a resource with the same name as an ancestor resource, the route's own resource shadows the inherited one.

### Binding inherited resources to component inputs

With `withComponentInputBinding()`, the router binds both inherited resources and the route's own resources to matching component inputs:

```angular-ts
import {Component, input, resource} from '@angular/core';
import {Routes} from '@angular/router';

interface Project {
  id: string;
  name: string;
}

interface Task {
  id: string;
  title: string;
}

const routes: Routes = [
  {
    path: 'projects/:projectId',
    resources: (ctx) => ({
      project: resource({
        params: () => ctx.params()['projectId'],
        loader: ({params: id}) => fetchProject(id),
      }),
    }),
    children: [
      {
        path: 'tasks/:taskId',
        component: TaskDetail,
        resources: (ctx) => ({
          task: resource({
            params: () => ctx.params()['taskId'],
            loader: ({params: id}) => fetchTask(id),
          }),
        }),
      },
    ],
  },
];

@Component({
  template: `
    <h1>Project: {{ project().name }}</h1>
    <h2>Task: {{ task().title }}</h2>
  `,
})
export class TaskDetail {
  // Inherited from the parent 'projects/:projectId' route
  project = input.required<Project>();

  // Bound from the route's own resource
  task = input.required<Task>();
}
```

NOTE: When the router binds route state to component inputs, resource names take precedence over route `data` (including resolved values), path parameters, and query parameters.

### Chaining a resource off an ancestor resource

A child route frequently needs data from an ancestor route before it can load its own data. Instead of waiting for the ancestor route to finish loading, chain the child's `params` function off the ancestor resource with [`chain()`](/guide/signals/resource#chaining-resources). Angular passes a context object that contains `chain` to every `params` function:

```ts
import {Resource, resource} from '@angular/core';
import {Routes} from '@angular/router';

interface User {
  id: string;
  role: string;
}

const routes: Routes = [
  {
    path: 'user/:id',
    resources: (ctx) => ({
      user: resource({
        params: () => ctx.params()['id'],
        loader: ({params: id}) => fetchUser(id),
      }),
    }),
    children: [
      {
        path: 'details',
        component: UserDetails,
        resources: (ctx) => ({
          details: resource({
            // Retains the loading state until the inherited 'user' resource resolves
            params: ({chain}) => chain(ctx.resources()['user'] as Resource<User>).role,
            loader: ({params: role}) => fetchRoleDetails(role),
          }),
        }),
      },
    ],
  },
];
```

IMPORTANT: Never destructure or invoke `ctx.resources()` directly in the outer `resources` function body (for example, `const {user} = ctx.resources()`). Because ancestor routes initialize in parallel and can do so asynchronously, ancestor resources are not available during route setup. Calling `ctx.resources()` synchronously outside a reactive context throws an error and fails the navigation. Always read `ctx.resources()` reactively inside a resource's `params` function.

NOTE: Because `ctx.resources()` is typed as a record of `Resource<unknown>`, cast the inherited resource to its value type (such as `as Resource<User>`) when reading it.

`chain()` also propagates the state of the ancestor resource. If the ancestor errors, the chained resource errors with a `ResourceDependencyError`, and the router cancels the navigation when that chained resource is blocking. If the ancestor is `idle`, the chained resource becomes `idle`.
-->

<a id="resource-inheritance"></a>

## 리소스 상속

모든 라우팅 규칙은 상위 라우팅 규칙의 리소스를 상속합니다. Angular는 상속된 리소스를 두 가지 방식으로 제공합니다.

| API | 포함하는 리소스 | 동작 | 용도 |
| :-- | :-- | :-- | :-- |
| `resources` 함수 안의 `ctx.resources()` | 상위 리소스만 | 상위 `resources` 함수가 반환한 원본 리소스입니다. 항상 실시간 상태를 반영합니다. | 상위 리소스에 연결하기 |
| `ActivatedRoute.resources`와 `ActivatedRouteSnapshot.resources` | 현재 규칙의 리소스와 상위 리소스 | 라우터가 관리하는 읽기 전용 리소스입니다. 내비게이션 대기 중에는 상태가 고정됩니다. | 컴포넌트, 디렉티브 또는 가드에서 데이터를 읽거나 `reload()` 호출하기 |

현재 라우팅 규칙이 상위 리소스와 같은 이름의 리소스를 정의하면, 현재 규칙의 리소스가 우선합니다.

<a id="binding-inherited-resources-to-component-inputs"></a>

### 상속된 리소스를 컴포넌트 입력에 바인딩하기

`withComponentInputBinding()`을 사용하면 라우터가 상속된 리소스와 현재 라우팅 규칙의 리소스를 이름이 일치하는 컴포넌트 입력에 바인딩합니다.

```angular-ts
import {Component, input, resource} from '@angular/core';
import {Routes} from '@angular/router';

interface Project {
  id: string;
  name: string;
}

interface Task {
  id: string;
  title: string;
}

const routes: Routes = [
  {
    path: 'projects/:projectId',
    resources: (ctx) => ({
      project: resource({
        params: () => ctx.params()['projectId'],
        loader: ({params: id}) => fetchProject(id),
      }),
    }),
    children: [
      {
        path: 'tasks/:taskId',
        component: TaskDetail,
        resources: (ctx) => ({
          task: resource({
            params: () => ctx.params()['taskId'],
            loader: ({params: id}) => fetchTask(id),
          }),
        }),
      },
    ],
  },
];

@Component({
  template: `
    <h1>Project: {{ project().name }}</h1>
    <h2>Task: {{ task().title }}</h2>
  `,
})
export class TaskDetail {
  // 상위 'projects/:projectId' 라우팅 규칙에서 상속
  project = input.required<Project>();

  // 현재 라우팅 규칙의 리소스에 바인딩
  task = input.required<Task>();
}
```

참고: 라우터가 라우팅 상태를 컴포넌트 입력에 바인딩할 때 같은 이름이 있으면 리소스가 라우팅 규칙의 `data`(리졸버가 반환한 값 포함), 경로 파라미터, 쿼리 파라미터보다 우선합니다.

<a id="chaining-a-resource-off-an-ancestor-resource"></a>

### 상위 리소스에 연결하기

하위 라우팅 규칙은 자체 데이터를 로드하기 전에 상위 라우팅 규칙의 데이터가 필요한 경우가 많습니다. 상위 규칙의 로딩이 끝날 때까지 기다리는 대신, [`chain()`](/guide/signals/resource#chaining-resources)으로 하위 리소스의 `params` 함수를 상위 리소스에 연결하세요. Angular는 모든 `params` 함수에 `chain`이 포함된 컨텍스트 객체를 전달합니다.

```ts
import {Resource, resource} from '@angular/core';
import {Routes} from '@angular/router';

interface User {
  id: string;
  role: string;
}

const routes: Routes = [
  {
    path: 'user/:id',
    resources: (ctx) => ({
      user: resource({
        params: () => ctx.params()['id'],
        loader: ({params: id}) => fetchUser(id),
      }),
    }),
    children: [
      {
        path: 'details',
        component: UserDetails,
        resources: (ctx) => ({
          details: resource({
            // 상속된 'user' 리소스의 데이터가 준비될 때까지 로딩 상태 유지
            params: ({chain}) => chain(ctx.resources()['user'] as Resource<User>).role,
            loader: ({params: role}) => fetchRoleDetails(role),
          }),
        }),
      },
    ],
  },
];
```

중요: 바깥쪽 `resources` 함수 본문에서 `ctx.resources()`를 직접 호출하거나 구조 분해하지 마세요(예: `const {user} = ctx.resources()`). 상위 라우팅 규칙은 병렬로 초기화되며 비동기적으로 초기화될 수 있으므로, 라우팅 규칙을 설정할 때는 상위 리소스를 사용할 수 없습니다. 반응형 컨텍스트 밖에서 `ctx.resources()`를 동기적으로 호출하면 오류가 발생하고 내비게이션이 실패합니다. 항상 리소스의 `params` 함수 안에서 `ctx.resources()`를 반응형으로 읽으세요.

참고: `ctx.resources()`의 타입은 `Resource<unknown>`의 레코드이므로 상속된 리소스를 읽을 때 해당 값의 타입으로 단언하세요(예: `as Resource<User>`).

`chain()`은 상위 리소스의 상태도 전달합니다. 상위 리소스에 오류가 발생하면 연결된 리소스에도 `ResourceDependencyError`가 발생하고, 그 리소스가 블로킹 리소스라면 라우터가 내비게이션을 취소합니다. 상위 리소스가 `idle` 상태라면 연결된 리소스도 `idle`이 됩니다.

<!--
## Blocking and non-blocking resources

By default, every resource returned from `resources` is blocking: the router waits until the data is fully loaded before it activates the route and the component.

For a blocking resource, the router binds the resolved value to the component input, so the input type is `T` instead of `Resource<T>`. The component never observes a `loading` state because the router blocks navigation until the resource loads, and it never observes an `error` state because the router cancels the navigation when the resource errors.

To handle loading states in the UI instead, wrap the resource in `nonBlocking()`. The router activates the component immediately and binds the full `Resource<T>` object to the component input, which gives you access to `isLoading()`, `error()`, and the other resource signals.

```angular-ts
import {Component, input, Resource, resource} from '@angular/core';
import {Routes, nonBlocking} from '@angular/router';

const routes: Routes = [
  {
    path: 'reports',
    component: Reports,
    resources: () => ({
      reportData: nonBlocking(
        resource({
          loader: () => fetchHeavyReportData(),
        }),
      ),
    }),
  },
];

@Component({
  template: `
    @if (reportData().isLoading()) {
      <p>Loading...</p>
    } @else if (reportData().error()) {
      <p>Error loading report.</p>
    } @else if (reportData().hasValue()) {
      <report-view [data]="reportData().value()" />
    }
  `,
})
export class Reports {
  reportData = input.required<Resource<ReportData>>();
}
```

NOTE: If a blocking resource errors, the router cancels the navigation and emits a `NavigationError` event. A resource wrapped in `nonBlocking()` completes the navigation and exposes the failure through its `error()` signal.
-->

<a id="blocking-and-non-blocking-resources"></a>

## 블로킹 리소스와 논블로킹 리소스

기본적으로 `resources`가 반환하는 모든 리소스는 블로킹 방식입니다. 라우터는 데이터를 모두 로드할 때까지 기다린 후 라우팅 규칙과 컴포넌트를 활성화합니다.

블로킹 리소스는 라우터가 결과 값을 컴포넌트 입력 프로퍼티에 바인딩하므로 입력 타입은 `Resource<T>`가 아닌 `T`입니다. 라우터가 리소스를 로드할 때까지 내비게이션을 대기시키므로 컴포넌트는 `loading` 상태를 관찰하지 않습니다. 리소스에서 오류가 발생하면 라우터가 내비게이션을 취소하므로 `error` 상태도 관찰하지 않습니다.

UI에서 로딩 상태를 직접 처리하려면 리소스를 `nonBlocking()`으로 감싸세요. 라우터가 컴포넌트를 즉시 활성화하고 `Resource<T>` 객체 전체를 입력 프로퍼티에 바인딩하므로 `isLoading()`, `error()` 등 리소스 시그널에 접근할 수 있습니다.

```angular-ts
import {Component, input, Resource, resource} from '@angular/core';
import {Routes, nonBlocking} from '@angular/router';

const routes: Routes = [
  {
    path: 'reports',
    component: Reports,
    resources: () => ({
      reportData: nonBlocking(
        resource({
          loader: () => fetchHeavyReportData(),
        }),
      ),
    }),
  },
];

@Component({
  template: `
    @if (reportData().isLoading()) {
      <p>불러오는 중...</p>
    } @else if (reportData().error()) {
      <p>보고서를 불러오는 중 에러가 발생했습니다.</p>
    } @else if (reportData().hasValue()) {
      <report-view [data]="reportData().value()" />
    }
  `,
})
export class Reports {
  reportData = input.required<Resource<ReportData>>();
}
```

참고: 블로킹 리소스에서 오류가 발생하면 라우터는 내비게이션을 취소하고 `NavigationError` 이벤트를 발생시킵니다. `nonBlocking()`으로 감싼 리소스는 내비게이션을 완료하고 `error()` 시그널로 실패를 알립니다.

<!--
### Redirecting from a resource

If a blocking resource needs to redirect the user (for example, if an item is not found), throw a `RedirectCommand` inside the resource loader. The router cancels the current navigation and redirects to the specified URL:

```ts
import {inject, resource} from '@angular/core';
import {RedirectCommand, Router, Routes} from '@angular/router';

const routes: Routes = [
  {
    path: 'user/:id',
    component: UserProfile,
    resources: (ctx) => {
      const router = inject(Router);

      return {
        user: resource({
          params: () => ctx.params()['id'],
          loader: async ({params: id}) => {
            const user = await fetchUser(id);
            if (!user) {
              throw new RedirectCommand(router.parseUrl('/not-found'));
            }
            return user;
          },
        }),
      };
    },
  },
];
```
-->

<a id="redirecting-from-a-resource"></a>

### 리소스에서 리다이렉트하기

항목을 찾지 못한 경우처럼 블로킹 리소스에서 사용자를 리다이렉트해야 한다면 리소스 로더 안에서 `RedirectCommand`를 던지세요. 라우터가 현재 내비게이션을 취소하고 지정한 URL로 리다이렉트합니다:

```ts
import {inject, resource} from '@angular/core';
import {RedirectCommand, Router, Routes} from '@angular/router';

const routes: Routes = [
  {
    path: 'user/:id',
    component: UserProfile,
    resources: (ctx) => {
      const router = inject(Router);

      return {
        user: resource({
          params: () => ctx.params()['id'],
          loader: async ({params: id}) => {
            const user = await fetchUser(id);
            if (!user) {
              throw new RedirectCommand(router.parseUrl('/not-found'));
            }
            return user;
          },
        }),
      };
    },
  },
];
```

<!--
## Reloading resources without renavigation

With data resolvers, refetching data requires a route navigation (for example, navigating with `onSameUrlNavigation: 'reload'`), which rematches routes and reruns guards and resolvers.

Route resources support two ways to refresh data in place:

1. **Programmatic reload**: Call `.reload()` on the `Resource` instance.
2. **Reactive reload**: Update a signal that the resource's `params` function reads, such as an application filter or state signal, which reruns the loader.

Because the router binds only the value of a blocking resource to a component input, read the `Resource` instance from `ActivatedRoute` or `ActivatedRouteSnapshot` when you need to call `.reload()` or inspect status signals:

```angular-ts
import {Component, inject, input} from '@angular/core';
import {ActivatedRoute} from '@angular/router';

@Component({
  template: `
    <p>User: {{ user().name }}</p>
    <button (click)="refreshUser()">Refresh</button>
  `,
})
export class UserProfile {
  user = input.required<User>();
  private userResource = inject(ActivatedRoute).resources?.['user'];

  refreshUser() {
    // Reloads only this specific resource without renavigating the route
    this.userResource?.reload();
  }
}
```
-->

<a id="reloading-resources-without-renavigation"></a>

## 내비게이션 없이 리소스 다시 로드하기

데이터 리졸버로 데이터를 다시 가져오려면 `onSameUrlNavigation: 'reload'`를 사용해 이동하는 것처럼 라우터 내비게이션이 필요합니다. 이 과정에서 라우팅 규칙을 다시 매칭하고 가드와 리졸버를 다시 실행합니다.

라우팅 규칙 리소스는 현재 화면에서 데이터를 갱신하는 두 가지 방법을 지원합니다:

1. **코드로 다시 로드하기**: `Resource` 인스턴스의 `.reload()`를 실행합니다.
2. **반응형으로 다시 로드하기**: 애플리케이션의 필터나 상태 시그널처럼 리소스의 `params` 함수가 읽는 시그널을 갱신해서 로더를 다시 실행합니다.

라우터는 블로킹 리소스의 값만 컴포넌트 입력 프로퍼티에 바인딩합니다. 따라서 `.reload()`를 실행하거나 상태 시그널을 확인하려면 `ActivatedRoute`나 `ActivatedRouteSnapshot`에서 `Resource` 인스턴스를 읽으세요:

```angular-ts
import {Component, inject, input} from '@angular/core';
import {ActivatedRoute} from '@angular/router';

@Component({
  template: `
    <p>사용자: {{ user().name }}</p>
    <button (click)="refreshUser()">새로고침</button>
  `,
})
export class UserProfile {
  user = input.required<User>();
  private userResource = inject(ActivatedRoute).resources?.['user'];

  refreshUser() {
    // 라우터 내비게이션 없이 이 리소스만 다시 로드합니다.
    this.userResource?.reload();
  }
}
```

<!--
## Transitional states during pending navigations

While a navigation is pending, the router freezes the resources that it exposes on `ActivatedRoute`, which masks intermediate `loading` and `reloading` states.

If you navigate from `/user/1` to `/user/2` and the router reuses the `UserProfile` component, the component keeps rendering the data from `/user/1` until `/user/2` resolves. The router then unfreezes the resources and the UI transitions directly to the new data with no loading flash.

The router exposes these resources as read-only, even when the `resources` function returns a writable resource such as `resource()`. You can read the resource signals and call `reload()`, but not `set()` or `update()`. A `reload()` call during an active navigation or during rollback recovery returns `false` so that it cannot interrupt the router's transition tracking.

NOTE: Freezing applies only to the resources that the router exposes on `ActivatedRoute`. The raw resources available through `ctx.resources()` always report their live state, which is what allows a chained resource to react to an ancestor resource during a navigation.
-->

<a id="transitional-states-during-pending-navigations"></a>

## 내비게이션 대기 중 전환 상태

내비게이션이 대기 중일 때 라우터는 `ActivatedRoute`로 제공하는 리소스 상태를 고정해서 중간의 `loading`, `reloading` 상태가 표시되지 않게 합니다.

`/user/1`에서 `/user/2`로 이동할 때 라우터가 `UserProfile` 컴포넌트를 재사용하면, 컴포넌트는 `/user/2`의 데이터가 준비될 때까지 `/user/1`의 데이터를 계속 렌더링합니다. 이후 라우터가 리소스 상태 고정을 해제하면 로딩 화면이 잠깐 나타나는 현상 없이 UI가 새 데이터로 바로 전환됩니다.

`resources` 함수가 `resource()`처럼 쓰기 가능한 리소스를 반환하더라도 라우터는 읽기 전용으로 제공합니다. 리소스 시그널을 읽거나 `reload()`를 실행할 수는 있지만 `set()`, `update()`는 사용할 수 없습니다. 내비게이션이나 롤백 복구가 진행 중일 때 `reload()`를 실행하면 라우터의 전환 추적을 방해하지 않도록 `false`를 반환합니다.

참고: 상태 고정은 라우터가 `ActivatedRoute`로 제공하는 리소스에만 적용됩니다. `ctx.resources()`를 통해 접근하는 원본 리소스는 항상 실시간 상태를 반환하므로, 연결된 리소스가 내비게이션 중에도 상위 리소스의 변화에 반응할 수 있습니다.

<!--
### Rollback recovery on cancellation

If a navigation is cancelled (for example, by a guard), the router reverts the state tree to the previous state. This reversion can cause the resource's signal dependencies, such as route parameters, to revert to their previous values.

Because the parameters changed back, the resource might automatically trigger a new load to fetch data for the old parameters. To prevent flashing a loading state for data that was already visible, the router retains the previous resource snapshot in the UI until the resource has settled in the reverted state.

TIP: Forward the `abortSignal` provided by the resource loader to your asynchronous calls (like `fetch`). When the router rolls back parameters or supersedes navigations, the pending request is cleanly aborted: `loader: ({params: id, abortSignal}) => fetchUser(id, {signal: abortSignal})`.
-->

<a id="rollback-recovery-on-cancellation"></a>

### 취소 시 롤백 복구

가드 등으로 내비게이션이 취소되면 라우터는 상태 트리를 이전 상태로 되돌립니다. 이 과정에서 라우팅 규칙 파라미터 등 리소스가 의존하는 시그널도 이전 값으로 돌아갈 수 있습니다.

파라미터가 이전 값으로 바뀌었기 때문에 리소스가 해당 파라미터의 데이터를 가져오려고 자동으로 새 로딩을 시작할 수 있습니다. 이미 표시했던 데이터에 로딩 상태가 잠깐 나타나는 것을 막기 위해, 라우터는 리소스가 되돌린 상태에서 안정될 때까지 UI에 이전 리소스 스냅샷을 유지합니다.

TIP: 리소스 로더가 제공하는 `abortSignal`을 `fetch` 같은 비동기 호출에 전달하세요. 라우터가 파라미터를 되돌리거나 새 내비게이션으로 전환하면 대기 중인 요청을 취소할 수 있습니다: `loader: ({params: id, abortSignal}) => fetchUser(id, {signal: abortSignal})`.
