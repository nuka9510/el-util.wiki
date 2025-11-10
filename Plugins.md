# Interfaces

## ChildCloseEvent

* [CustomEvent](https://developer.mozilla.org/ko/docs/Web/API/CustomEvent)
* [CustomEvent\<ChildCloseEventDetail>](https://docs.deno.com/api/web/~/CustomEvent)

---

## ChildCloseEventOption

* [CustomEvent](https://developer.mozilla.org/ko/docs/Web/API/CustomEvent)
* [ChildCloseEventOption\<ChildCloseEventDetail>](https://docs.deno.com/api/web/~/CustomEventInit)

---

## ChildCloseEventDetail

| Property |  |  |  |
| --- | --- | --- | --- |
| reload | `boolean` | `optional` |  |
| callback | `string` | `optional` |  |

---

## plugin

| Property |  |  |  |
| --- | --- | --- | --- |
| common | `Common[]` |  |  |
| action | `action` |  |  |

---

# Classes

## UtilAction

### Static Methods

| Method |  |  |  |  |
| --- | --- | --- | --- | --- |
| plugin |  | `plugin` |  |  |
|  | common | `Common` \| `Common[]` | `require` |  |
| childCloseEvent |  | `ChildCloseEvent` |  | * `ChildCloseEvent`객체를 반환 한다. |
|  | opt | `ChildCloseEventOption` | `require` |  |

---

# Actions

## sub-select

* 메인 `select`의 값 변경 시 해당값을 부모 값으로 가지고 있는 하위 `select`의 옵션 목록 표시 변경
  * `data-eu-target`: 하위 `select`의 `data-eu-name` 값
  * `data-eu-name`: 하위 `select`의 구분값
  * `data-eu-main`: 메인 `select`의 `option`에 연결 할`value`
* 이벤트
  * `change`

```html
<select data-eu-action="sub-select" data-eu-target="{target-select}">
    <option value="{main-value-a}">A</option>
    <option value="{main-value-b}">B</option>
</select>
<select data-eu-name="{target-select}">
    <option style="display: none" data-eu-main="{main-value-a}" value="1">1</option>
    <option style="display: none" data-eu-main="{main-value-a}" value="2">2</option>
    <option style="display: none" data-eu-main="{main-value-b}" value="3">3</option>
    <option style="display: none" data-eu-main="{main-value-a}" value="4">4</option>
    <option style="display: none" data-eu-main="{main-value-b}" value="5">5</option>
    <option style="display: none" data-eu-main="{main-value-b}" value="6">6</option>
</select>
```

---

## check-all

* 메인 `input:checkbox`의 `check`상태를 변경 시 해당 `input:checkbox`의 모든 하위 `input:checkbox`의 `check`상태 변경
  * `data-eu-target`: 하위 `input:checkbox`의 `data-eu-name` 값
  * `data-eu-name`: 하위 `input:checkbox`의 구분값
* 이벤트
  * `click`

```html
<input type="checkbox" data-eu-action="check-all" data-eu-target="{target-input}">
<input type="checkbox" data-eu-name="{target-input}">
<input type="checkbox" data-eu-name="{target-input}">
```

---

## win-open

* `script[data-eu-name="win-open"][data-eu-id="{target-option}"]`을 옵션으로 하여 `window.open`을 실행 한다.
  * `data-eu-option`: 옵션으로 사용 할 `script[data-eu-name="win-open"][data-eu-id="{target-option}"]`의 `data-eu-id` 값
  * `data-eu-url`: `window.open`으로 열 페이지의 url
  * `data-eu-form`: `window.open` 실행 시 `queryString`을 붙여줄 값을 가지고 있는 `form`의 `id` 속성 값
    * `optional`
  * `data-eu-name="win-open"`: `[data-eu-action="win-open"]`의 `option`임을 구분해주는 속성
    * 해당 속성이 없으면 `win-eu-id` 속성이 있어도 옵션으로 사용하지 않음
  * `data-eu-id`: 옵션으로 사용할 `script[data-eu-name="win-open"][data-eu-id="{target-option}"]`의 구분값
* 이벤트
  * `click`

```html
<button type="button" data-eu-action="win-open" data-eu-option="{target-option}" data-eu-url="{open-url}" [ data-eu-form="{form-id}" ]> 버튼 </button>
<script type="application/json" data-eu-name="win-open" data-eu-id="{target-option}">
  {"name": "{window-name}", "pos": "center", "width": 1700, "height": 800, "scrollbars": "yes", "resizable": "yes"}
</script>
```

---

## win-close

* `window.close`를 실행 한다.
* 이벤트
  * `click`

```html
<button type="button" data-eu-action="win-close"> 버튼 </button>
```

---

## number-only

* `input:text`의 입력을 숫자만 허용하도록 한다.
* `data-eu-type`
  * `A`: 숫자만 허용
  * `B`: 소숫점 및 음수 허용
  * `C`: `#,###.#` 형식으로 변환
  * `optional`
  * defalut: `A`
* `data-eu-min`: 최소값
  * `optional`
* `data-eu-max`: 최대값
  * `optional`
* `data-eu-decimals`: 소숫점 아래 자리 수
  * `optional`
  * defalut: `0`
* 이벤트
  * `keydown`
  * `input`
  * `blur`

```html
<input type="text" data-eu-action="number-only" [ data-eu-type="{( A | B | C )}" ] [ data-eu-min="{min-value}" ] [ data-eu-max="{max-value}" ] [ data-eu-decimal="{decimal-value}" ]>
```

---

## clipboard

* `clipboard`에 문자열을 복사한다.
* `data-eu-value`: 복사할 문자열
* 이벤트
  * `click`

```html
<button type="button" data-eu-action="clipboard" data-eu-value="{copy-value}">복사</button>
```

---

## check

* `input:check`의 `check` 상태에 따라 하위 `input`의 값을 변경 한다.
* `data-eu-target`: 하위 `input`의 `data-eu-name` 값
* `data-eu-name`: 하위 `input`의 구분값
* `data-eu-true`: `input:check`의 `check` 상태가 `true` 일 경우 `value`
* `data-eu-false`: `input:check`의 `check` 상태가 `false` 일 경우 `value`
* 이벤트
  * `click`

```html
<input type="checkbox" data-eu-action="check" data-eu-target="{target-input}">
<input type="hidden" value="{false-value}" data-eu-name="{target-input}" data-eu-true="{true-value}" data-eu-false="{false-value}">
```