### React-Router 2.4.x (and react-router-redux 4.x) [via](https://github.com/Lokiedu/libertysoil-site/issues/464)
* исправить код отвечающий за интеграцию (API значительно поменялся)
* заменить все попытки работы с переадресацией в проекте (`window.location`) на работу через объект history (запись) или r-r-redux (чтение)

---

### change "superagent" to "fetch" [via](https://github.com/Lokiedu/libertysoil-site/issues/465)
* Поставить зависимость isomorphic-fetch
* Удалить зависимость superagent
* Переделать код использующий superagent на использование fetch

___

### ESLint rules [via](https://github.com/Lokiedu/libertysoil-site/issues/466)

Нужно перейти вот к этому файлу настроек eslint: https://gist.github.com/indeyets/812e97e58646021ae7e4734d29a2daca
​
Процедура перехода выглядит так: берём одну из строк этого файла и вставляем в .eslintrc в репозитории. Прогоняем проверки. Если есть ошибки, то исправляем их и делаем коммит. То есть в коммите оказывается ОДНА новая строчка-правило и соответствующие ей правки кода.
​
Также можно коммитить несколько строчек с правилами в одном коммите, но только в том случае, если ни одно из этих правил не потребовало правок кода.

---

### Separate Controller into parts [via](https://github.com/Lokiedu/libertysoil-site/issues/467)

Controller разросся, стал слишком большим и с ним неудобно работать. Нужно разделить его на отдельные файлы/классы по типу объектов. Методы про пользователей — UserController, методы про теги — TagsController, и т.п.

---

### Separate actions into parts [via](https://github.com/Lokiedu/libertysoil-site/issues/468)

Сейчас в actions/index.js у нас свалено всё подряд и читать это не слишком удобно. Нужно разделить его на несколько логичных частей. При этом (необязательно) можно по прежнему ре-экспортировать это всё через единый index.js

---

### PropTypes: project level [via](https://github.com/Lokiedu/libertysoil-site/issues/494)

PropTypes validation is the same for most of components.
We need to write common propTypes object that'll have validation for all used props and then we'll able to refer to its props every time when we write any component's propTypes.

---

### Move dev server out the main server [via](https://github.com/Lokiedu/libertysoil-site/issues/503)

It'll allow us to use nodemon to automatically reload server on code change. Potentially, It might solve the issue with the startup/reload time of the server.

---

### Actions: naming [via](https://github.com/Lokiedu/libertysoil-site/issues/522)

#After [separating the actions into multiple files](https://trello.com/c/ZCPsJJwX/660-issue-468-separate-actions-into-parts) I suggest to change the titles of some actions in order to simplify the code.
___
_Example_

**Before:**

```javascript
// declaration: src/actions/river.js
const CLEAR_RIVER = 'CLEAR_RIVER';

export function clearRiver() {
  return {
    type: CLEAR_RIVER
  };
}

// use
import * as a from '../actions';

a.river.clearRiver();
```

**After:**

```javascript
// declaration: src/actions/river.js
const CLEAR = 'RIVER__CLEAR';

export function clear() {
  return {
    type: CLEAR
  };
}

// use
import * as a from '../actions';

a.river.clear();
```

Note that action titles constants (strings) should be edited with BEM-like style to avoid ambiguity.

---

### SideSuggestedUsers server rendering

---

### store.current_user stores whole objects instead of ids via #617


Following collections in the `current_user` store should be changed to store only ids/names/url_names of tags:
```
hashtags
geotags
schools
followed_hashtags
followed_schools
followed_geotags
liked_hashtags
liked_schools
liked_geotags
suggested_users
recent_tags:
  hashtags
  schools
  geotags
```
In the current state, all components depending on the collections listed above are prone to all kinds of synchronization bugs.

