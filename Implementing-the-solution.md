<h1 dir="rtl">تطبيق الحل على قائمة الأفلام الخاصة</h1>

<h2 dir="rtl">
تطبيق البرنامج الوسيط:
</h2>

```javascript
import { createStore, applyMiddleware } from "redux";
import createSagaMiddleware from "redux-saga";
import rootReducer from "./reducers";
import rootSagas from "./sagas";  // <- استيراد مجموعة دالات الساجا

const sagaMiddleware = createSagaMiddleware();
const store = createStore(
  rootReducer,
  applyMiddleware(sagaMiddleware) // <- أضف البرنامج الوسيط إلى إعدادات المخزن 
);

sagaMiddleware.run(rootSagas); // <- تنفيذ البرنامج الوسيط بمجموعة الدالات الخاصة بالتطبيق

export default store;
```

```javascript
import { all } from "redux-saga/effects";
import { watcher as watcherWatcher } from "movies/sagas";

export default function* rootSagas() {
  yield all([...watcherWatcher() ]); <- إضافة دالات الساجا الخاصة بجلب الأفلام وتخزينها
}
```

<h2 dir="rtl">
إنشاء دالات الساجا للأفلام
</h2>

```javascript
import { call, put, takeLatest } from "redux-saga/effects";
import { types, saveMovies } from "../actions";
import axios from "axios";


export function* fetchMoviesSaga({ purpose, searchKeyword }) {
  const result = yield call(axios.get, `http://omdbapi.com?apiKey=${API_KEY}&type=${type}&s=${searchKeyword}`);
  try {
    if (!result.data.Search) {
      throw new Error(`Unexpected data structure`);
    }
    yield put(saveMovies(result.data.Search, purpose)); // purpose = الهدف - إن كان للتخزين الدائم أو المؤقت
  } catch (error) {
    console.warn("An error occurred, could not fetch movies", error);
  }
}

export const watcher = () => {
  return [takeLatest(types.FETCH_MOVIES, fetchMoviesSaga)];
};
```

<h2 dir="rtl">
ازالة المنطق البرمجي من المكوِّنات التفاعلية واستبدالها بطلب إيفاد دالة الساجا
</h2>

```javascript
class MovieList extends React.Component {
   // ...
  componentDidMount() {
    this.props.dispatch({type: 'FETCH_MOVIES', {purpose: 'initial', 'One'}}); // One -> ستجلب ١٠ أفلام تحتوي على هذه الكلمة فقط من أجل البدء، قد تكون أي شيء.
  }
```

```javascript
class AddMovie extends React.Component {
  state = {
    searchValue: "",
  };
   // ...
  handleChange = event => {
    this.setState({ searchValue: event.target.value }, () => {
      if (this.state.searchValue.length > 2) {
        this.props.dispatch({type: 'FETCH_MOVIES', {purpose: 'lookup', this.state.searchValue}}); 
      }
    }
  }
 
  <input
     placeholder="ابدأ بكتابة عنوان الفلم"
     onChange={this.handleChange}
     value={this.state.searchValue}
   />
}
```
