# actionItem

| Property |  |  |  |
| --- | --- | --- | --- |
| event | `string` \| `string[]` | `optional` | * `EventListener`에 적용할 `event` <br><br> * 지정되지 않았을 경우 `data-eu-event`의 값 사용 |
| callback\<T extends Event, U extends HTMLElement> | `(ev: T, target: U \| EventTarget, common: Common) => void \| Promise<void>` | `require` | * `EventListener`에 적용할 `callback` |
| option | `EventListenerOptions` | `optional` | * `EventListener`에 적용할 `option` |
| flag | `boolean` | `optional` | * 지정되지 않았을 경우 `data-eu-event` `attribute`를 사용하여 `event`를 지정했는지 여부 |

---

# action

| Property |  |  |  |
| --- | --- | --- | --- |
| `[data_eu_action: string]` | `actionItem[]` | `require` |  |

---

# allAction

| Property |  |  |  |
| --- | --- | --- | --- |
| action | `action` | `require` |  |
| windowAction | `actionItem[]` | `require` |  |

---

# interceptor

| Property |  |  |  |
| --- | --- | --- | --- |
| common | `Common[]` | `optional` | * `Interceptor`를 적용할 `Common` <br><br> * 지정되지 않았을 경우 모든 `Common`에 적용 |
| action | `string[]` | `optional` | * `Interceptor`를 적용할 `action`명 <br><br> * 지정되지 않았을 경우 모든 `action`에 적용 |
| preHandle\<T extends Event, U extends HTMLElement> | `(ev: T, target: U \| EventTarget, common: Common) => boolean \| void` | `optional` | * `action`동작 전에 실행 할 `callback` <br><br> * `false` 반환 시 `action` 중단 |
| postHandle\<T extends Event, U extends HTMLElement> | `(ev: T, target: U \| EventTarget, common: Common) => void` | `optional` | * `action`동작 이후 실행 할 `callback` |

---

# plugin

| Property |  |  |  |
| --- | --- | --- | --- |
| common | `Common[]` | `optional` | * `Plugin`를 적용할 `Common` <br><br> * 지정되지 않았을 경우 모든 `Common`에 적용 |
| action | `action` | `optional` | * `Plugin`으로 추가할 `action` |
| windowAction | `actionItem[]` | `optional` | * `Plugin`으로 추가할 `windowAction` |