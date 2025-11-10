# Common

## Instance properties

| Property |  |  |  |
| --- | --- | --- | --- |
| isInit | `boolean` | `readonly` | * `init` 실행 여부 |
| action | `action` | `readonly` | * `EventListener`에 할당 할 `data-eu-action`을 정의한 `action` |
| windowAction | `actionItem[]` | `readonly` | * `window`객체의 `EventListener`에 할당 할 `actionCallback` |
| allAction | `allAction` | `readonly` | * `Common`에서 사용할 모든 `action` |

## Instance methods

| Method |  |  |  |  |
| --- | --- | --- | --- | --- |
| init |  | `void` |  | * `Common`객체 초기화. |
| updateEvent |  | `void` |  | * `Common`객체의 `action`에 정의한 이벤트들의 `EventListener`를 갱신한다. <br><br> * `removeEventListener` -> `addEventListener` <br><br> * `EventListener`를 갱신 후 실행할 `callback` 정의. |
| addEvent |  | `void` |  | * `Common`객체의 `action`에 정의한 이벤트를 `addEventListener`에 적용할 시 실행할 `callback`. |
| removeEvent |  | `void` |  | * `Common`객체의 `action`에 정의한 이벤트를 `removeEventListener`에 적용할 시 실행할 `callback`. |

---

# Interceptor

## Static properties

| Property |  |  |  |
| --- | --- | --- | --- |
| interceptor | `interceptor[]` | `readonly` | * `Common`에 사용할 `interceptor` 배열 객체 |

## Static methods

| Method |  |  |  |  |
| --- | --- | --- | --- | --- |
| append |  | `void` |  | * `Common`에 사용할 `interceptor`을 추가 한다. |
|  | interceptor | `interceptor` \| `interceptor[]` | `require` |  |

---

# Plugin

## Static properties

| Property |  |  |  |
| --- | --- | --- | --- |
| plugin | `plugin[]` | `readonly` | * `Common`에 사용할 `plugin` 배열 객체 |

## Static methods

| Method |  |  |  |  |
| --- | --- | --- | --- | --- |
| append |  | `void` |  | * `Common`에 사용할 `plugin`을 추가 한다. |
|  | plugin | `plugin` \| `plugin[]` | `require` |  |