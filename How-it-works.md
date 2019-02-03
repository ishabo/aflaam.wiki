<h1 dir="rtl">
كيف تعمل الساجا
</h1>

<p dir="rtl">
برنامج الساجا برنامج وسيط لمخزن Redux ...اي أنه يقع بين الواجهات وبين الدالات التراكمية (Reducers) في اتجاه طلب الحالة State وليس في اتجاه استقبالها. أي، أن المكوّنات التفاعلية للواجهة تتصل بمخزن Redux بشكل مباشر لاستقبال الحالة المخزّنة، ولكن في حالة إيفاد طلب معين action dispatching فإن الإيفاد قد يكون مُعَد ليتّصل بدالات الساجا قبل الدالات التراكمية، حيث تستطيع كتابة المنطق البرمجي كالاتصالات بواجهات التطبيقات البرمجية ومعالجة البيانات بشكل تسلسلي  والإيفاد إلى الدالات التراكمية لتخزين الحالة في دالات الساجا وكل هذا بعيداً عن المكوّنات التفاعلية.
</p>

<p dir="rtl">
من المعتاد في إطار استخدام الدالات التراكمية عمل دالات لخلق الإجرائات للإيفادالمعروفة باسم actionCreators. 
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
// 
export function* fetchAndSaveMoviesSaga() {
  const result = yield call(fetchMovies); 
  // منطق تسلسلي إضافي
  yield put(saveMoviesAction, result.data) // ستقوم بإيفاد الطلب إلى الدالات التراكمية reducer 
}

// Our watcher Saga: spawn a new incrementAsync task on each INCREMENT_ASYNC
export function* watcher() { // هذه الدالة سيتم استخدامها أثناء إنشاء المخزن 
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
