<h1 dir="rtl">
شرح المشكلة
</h1>
<p dir="rtl">
لاحظ ان التطبيق يقوم بعمليتين متشابهتين: الأولى جلب اللائحة الأولية، والثانية جلب اللائحة المقترحة أثناء إضافة فيلم. الكثير من المبرمجين سيقومون بالآتي:
</p>
<p dir="rtl">
باعتبار ان مخزن Redux مصمم بالهيكلية التالية:
</p>

```
movies: {
  items: [{imdbID: '...', Title: '...'}, {imdbID: '...', Title: '...'}], // شيئيات الأفلام المخزّنة للمستخدم
  search: [{imdbID: '...', Title: '...'}, {imdbID: '...', Title: '...'}] // شيئيات الأفلام المؤقتة للاختيار والاضافة
}
```

<p dir="rtl">
أولاً: لجلب الأفلام المبدأية ستم كتابة الأكواد التالية في مكوّن الحاوي في بداية العرض
</p>

```javascript
import axios from "axios"; 
class MovieList extends React.Component {
  componentDidMount() {
    // الاتصال 
    axios
      .get(`http://www.omdbapi.com/?apikey=${API_KEY}&type=movie&s=one`)
      .then(result => {
        if (!result.data.Search) {
          console.warn("Unexpected data structure");
        } else {
          // حفظ البيانات
          this.props.dispatch({
            type: "SAVE_MOVIES",
            movies: result.data.Search
            purpose: 'initial' // سيتم حفظ البيانات في movies.items
          });
        }
      })
      .catch(error => {
        // ارسال تقرير عن الخطأ
      });
  }
  ...
}
```

<p dir="rtl">
ثانيا: لجلب الأفلام أثناء البحث عن فيلم قبل إضافته
</p>

```javascript
import axios from "axios"; 
class SearchField extends React.Component {
  handleChange(event) {
    // الاتصال 
    axios
      .get(`http://www.omdbapi.com/?apikey=${API_KEY}&type=movie&s=${event.target.value}`)
      .then(result => {
        if (!result.data.Search) {
          console.warn("Unexpected data structure");
        } else {
          // حفظ البيانات
          this.props.dispatch({
            type: "SAVE_MOVIES",
            movies: result.data.Search
            purpose: 'lookup' // سيتم حفظ البيانات في movies.search
          });
        }
      })
      .catch(error => {
        // ارسال تقرير عن الخطأ
      });
  }

  render() {
    return(
      // ...
        <input onChange={this.handleChange} placeholder="ابدأ بكتابة اسم الفيلم" />
      // ...
    )
  }
  ...
}
```

<p dir="rtl">
لاحظ التطابقات بين الأكواد السابقة. بالطبع تستطيع استئصال الكود الخاص بالاتصال بموقع الافلام ليكون دالة قائمة بذاتها و دالة الإيفاد dispatch الخاصة بمخزن Redux من الأفضل أن تكون دالة action ...
ومع انك ستختصر بعض الأكواد إلى أن الإجراءات لا تزال بنفس العدد وهي: الاتصال بالموقع، ومن ثم تفقّد سلامة الإستجابة ومن ثم إيفاد البيانات للمخزن. وهذه الاجراءات قد تطول في حال كنت تحتاج لعمل اتصالات أكثر بمواقع أخرى ومعالجة البيانات وتفقد الاستجابات لكل من الاتصالات ... إلخ، ولذا هذه الاجراءات قد تطول بشكل كبير.
</p>

<p dir="rtl">
في القسم التالي سنرى كيف نستطيع تنصيب وإعداد واستخدام الـساجا لحل هذه المشكلة.
</p>