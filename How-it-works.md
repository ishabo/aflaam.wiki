<h1 dir="rtl">
كيف تعمل الساجا
</h1>

<p dir="rtl">
برنامج الساجا برنامج وسيط لمخزن Redux ...اي أنه يقع بين الواجهات وبين الدالات التراكمية (Reducers) في اتجاه طلب الحالة State وليس في اتجاه استقبالها. أي، أن المكوّنات التفاعلية للواجهة تتصل بمخزن Redux بشكل مباشر لاستقبال الحالة المخزّنة، ولكن في حالة إيفاد طلب معين action dispatching فإن الإيفاد قد يكون مُعَد ليتّصل بدالات الساجا بدل الدالات التراكمية بشكل مباشر، حيث تستطيع كتابة المنطق البرمجي كالاتصالات بواجهات التطبيقات البرمجية ومعالجة البيانات بشكل تسلسلي والإيفاد إلى الدالات التراكمية لتخزين الحالة في دالات الساجا وكل هذا بعيداً عن المكوّنات التفاعلية.
</p>

<p dir="rtl">
من المعتاد في إطار استخدام الدالات التراكمية عمل دالات لخلق الإجرائات للإيفاد المعروفة باسم actionCreators. 
ففي حالة استخدام دالات موّلدة للساجا، فإن الوضع لن يختلف من ناحية عمل الدالات الاجرائية التي تنفذ دالات الساجا. مثال: 
</p>

```javascript
// acionCreators.js

// دالة إجرائية للإيفاد المباشر بواسطة الدالات التراكمية
const saveMoviesAction = (movies) => ({
  movies,
  type: 'SAVE_MOVIES'
});

// دالة إجرائية للإيفاد الغير مباشر عن طريق دالات الساجا
const fetchAndSaveMoviesAction = () => ({
  type: 'FETCH_AND_SAVE_MOVIES'
});
```

<p dir="rtl">
يُفضّل خلق الدالات المولّدة للساجا في ملف خاص يحتوي على الاتصال بواجهات التطبيقات البرمجية وعمل الإيفاد لتخزين الحالة عند الاحتياج.
</p>

```javascript
// sagas.js
import { put, takeEvery } from 'redux-saga/effects';
import { fetchMovies } from './api';
import { saveMoviesAction } from './actionCreators';
// ...

// دالة موّلدة - Generator Saga function 
function* fetchAndSaveMoviesSaga() {
  const result = yield call(fetchMovies); 
  // منطق تسلسلي إضافي
  yield put(saveMoviesAction, result.data) // ستقوم بإيفاد الطلب إلى الدالات التراكمية reducer 
}

// هذه الدالة سيتم استخدامها أثناء إنشاء المخزن 
export function* watcher() {
  yield takeEvery('FETCH_AND_SAVE_MOVIES', fetchAndSaveMoviesSaga);
}
```

<p dir="rtl">
الدالات التراكمية لا تحتاج إلى أي تغيير، ووظيفتها تبقى في تحديث حالة المخزن.
</p>

```javascript
// reducers.js

const reducer = (state = { items: [] }, action) => {
  switch(action.type) {
    case 'SAVE_MOVIES':
      return { ...state, items: action.movies }
    default:
      return state;
  }
}
```

<p dir="rtl">
ويبقى أن نُعِدَّ المخزن لتلقّي طلبات الإيفاد من الساجا. في الكود التالي اجراء معتاد لخلق المخزن بالاضافة إلى حقنه بالبرنامج الوسيط الساجا.
</p>

```javascript
import { createStore, applyMiddleware } from 'redux';
import createSagaMiddleware from 'redux-saga';
import { all } from 'redux-saga/effects';
import { watcher as moviesWatcher } from './sagas'
import { rootReducers } '/reducers';

function* rootSaga() {
  yield all([
    moviesWatcher(),
  ]);
}

const sagaMiddleware = createSagaMiddleware();

const store = createStore(
  rootReducers,
  applyMiddleware(sagaMiddleware)
);
sagaMiddleware.run(rootSaga);
```

<p dir="rtl">
وأخيراً تستطيع تنفيذ طلب الإيفاد لدالة الساجا من أي مُكوِّن تفاعلي
</p>

```jsx
<Button onClick={this.props.dispatch({type: 'FETCH_AND_SAVE_MOVIES'})} />
```

<p dir="rtl">
وبذلك فإنك تفوّض الساجا بعمل جميع اجراءات المنطق البرمجي دون دمجها مع ملفات المكوّنات التفاعلية الخاصة بالواجهة.
</p>


<h2 dir="rtl">
بعض الدالات الخاصة للساجا
</h2>

<h3>
takeEvery()
</h3>

<p dir="rtl">
 في حال تم تنفيذ العديد من طلبات الإيفاد المرتبطة بالساجا في ذات الوقت، فإن الساجا ستنفذ جميعها.
هذه الدالة يتم استخدامها بعد إنشاء دالات الساجة الخاصة بالتطبيق وربطها بالمخزن.
</p>

```javascript
export function* watcher() {
  yield takeEvery('SOME_ACTION_TYPE', function* () { ... });
}
```

<h3>
takeLatest()
</h3>
<p dir="rtl">
في حال تم تنفيذ العديد من طلبات الإيفاد المرتبطة بالساجا في ذات الوقت، فإن الساجا ستنفذ الأخيرة فقط.
هذه الدالة يتم استخدامها بعد إنشاء دالات الساجة الخاصة بالتطبيق وربطها بالمخزن.
</p>

```javascript
export function* watcher() {
  yield takeLatest('SOME_ACTION_TYPE', function* () { ... });
}
```

<h3>
put()
</h3>
<p dir="rtl">
: هذه الدالة الخاصة تقوم بالإيفاد المباشر إلى Redux
مثلاُ:
</p>

```javascript
yield put({type: 'SAVE_SOMETHING'});
```

<p dir="rtl">
هي ذات طلب الإيفاد من داخل مكوّن تفاعلي معين:
</p>

```javascript
this.props.dispatch({type: 'SAVE_SOMETHING'});
```


<h3>
call()
</h3>
<p dir="rtl">
هذه الدالة هي لطلب دالات أخرى ناتجها هو وعد Promise
مثلاُ:
</p>

```javascript
try {
  yield call(getListFromApi);
} catch (error) {
  ...
}
```

<p dir="rtl">
هي ذات تنفيذ لدالة axios أو fetch أو أي دالة ناتجها وعد:
</p>

```javascript
getListFromApi().then(...).catch(...);
```

<h3>
all()
</h3>
<p dir="rtl">
- all: في حال كنت تريد تنفيذ العديد من الدالات الغير متزامنة داخل دالة ساجا معينة، فتستطيع جميعهم عن طريق مصفوفة معطاة لهذه الدالة.
</p>


```javascript
yield all([put(...), call(...), put(...)])
```

<p dir="rtl">
هذه ليست الدالات الخاصة الوحيدة للساجا، فهناك الكثير، ولكنها الأكثر استخداماً. 
</p>