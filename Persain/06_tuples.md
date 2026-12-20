<div align="center">
  <h1> ۳۰ روز با پایتون: روز ششم - تاپل‌ها</h1>
  <a class="header-badge" target="_blank" href="https://www.linkedin.com/in/asabeneh/">
  <img src="https://img.shields.io/badge/style--5eba00.svg?label=LinkedIn&logo=linkedin&style=social">
  </a>
  <a class="header-badge" target="_blank" href="https://twitter.com/Asabeneh">
  <img alt="دنبال کردن در توییتر" src="https://img.shields.io/twitter/follow/asabeneh?style=social">
  </a>

<sub>نویسنده:
<a href="https://www.linkedin.com/in/asabeneh/" target="_blank">Asabeneh Yetayeh</a><br>
<small> ویرایش دوم: ژوئیه ۲۰۲۱</small>
</sub>

</div>

[<< روز پنجم](./05_lists.md) | [روز هفتم >>](./07_sets.md)

![30DaysOfPython](../images/30DaysOfPython_banner3@2x.png)

- [روز ششم:](#روز-ششم)
  - [تاپل‌ها](#تاپل‌ها)
    - [ایجاد یک تاپل](#ایجاد-یک-تاپل)
    - [طول تاپل](#طول-تاپل)
    - [دسترسی به آیتم‌های تاپل](#دسترسی-به-آیتم‌های-تاپل)
    - [برش زدن تاپل‌ها](#برش-زدن-تاپل‌ها)
    - [تبدیل تاپل‌ها به لیست‌ها](#تبدیل-تاپل‌ها-به-لیست‌ها)
    - [بررسی یک آیتم در یک تاپل](#بررسی-یک-آیتم-در-یک-تاپل)
    - [پیوستن تاپل‌ها](#پیوستن-تاپل‌ها)
    - [حذف تاپل‌ها](#حذف-تاپل‌ها)
  - [💻 تمرینات: روز ششم](#-تمرینات-روز-ششم)
    - [تمرینات: سطح ۱](#تمرینات-سطح-۱)
    - [تمرینات: سطح ۲](#تمرینات-سطح-۲)

# روز ششم:

## تاپل‌ها

تاپل مجموعه‌ای از انواع داده‌های مختلف است که مرتب و غیرقابل تغییر (immutable) است. تاپل‌ها با پرانتز گرد () نوشته می‌شوند. هنگامی که یک تاپل ایجاد می‌شود، نمی‌توانیم مقادیر آن را تغییر دهیم. ما نمی‌توانیم از متدهای `add`, `insert`, `remove` در یک تاپل استفاده کنیم زیرا قابل تغییر (mutable) نیست. برخلاف لیست، تاپل متدهای کمی دارد. متدهای مربوط به تاپل‌ها:

  - `tuple()`: برای ایجاد یک تاپل خالی
  - `count()`: برای شمارش تعداد یک آیتم مشخص در یک تاپل
  - `index()`: برای یافتن اندیس یک آیتم مشخص در یک تاپل
  - عملگر `+`: برای پیوستن دو یا چند تاپل و ایجاد یک تاپل جدید

### ایجاد یک تاپل

  - تاپل خالی: ایجاد یک تاپل خالی

    ```py
    # سینتکس
    empty_tuple = ()
    # یا با استفاده از سازنده (constructor) تاپل
    empty_tuple = tuple()
    ```

  - تاپل با مقادیر اولیه

    ```py
    # سینتکس
    tpl = ('item1', 'item2','item3')
    ```

    ```py
    fruits = ('banana', 'orange', 'mango', 'lemon')
    ```

### طول تاپل

ما از متد `_len()` برای به دست آوردن طول یک تاپل استفاده می‌کنیم.

```py
# سینتکس
tpl = ('item1', 'item2', 'item3')
len(tpl)
```

### دسترسی به آیتم‌های تاپل

  - اندیس‌گذاری مثبت
    مشابه نوع داده لیست، از اندیس‌گذاری مثبت یا منفی برای دسترسی به آیتم‌های تاپل استفاده می‌کنیم.

    ```py
    # سینتکس
    tpl = ('item1', 'item2', 'item3')
    first_item = tpl[0]
    second_item = tpl[1]
    ```

    ```py
    fruits = ('banana', 'orange', 'mango', 'lemon')
    first_fruit = fruits[0]
    second_fruit = fruits[1]
    last_index =len(fruits) - 1
    last_fruit = fruits[last_index]
    ```

  - اندیس‌گذاری منفی
    اندیس‌گذاری منفی به معنای شروع از انتها است، 1- به آخرین آیتم، 2- به دومین آیتم از آخر اشاره دارد و منفی طول لیست/تاپل به اولین آیتم اشاره دارد.

    ```py
    # سینتکس
    tpl = ('item1', 'item2', 'item3','item4')
    first_item = tpl[-4]
    second_item = tpl[-3]
    ```

    ```py
    fruits = ('banana', 'orange', 'mango', 'lemon')
    first_fruit = fruits[-4]
    second_fruit = fruits[-3]
    last_fruit = fruits[-1]
    ```

### برش زدن تاپل‌ها

ما می‌توانیم با مشخص کردن محدوده‌ای از اندیس‌ها برای شروع و پایان در تاپل، یک زیر-تاپل را برش دهیم، مقدار بازگشتی یک تاپل جدید با آیتم‌های مشخص شده خواهد بود.

  - محدوده اندیس‌های مثبت

    ```py
    # سینتکس
    tpl = ('item1', 'item2', 'item3','item4')
    all_items = tpl[0:4]         # تمام آیتم‌ها
    all_items = tpl[0:]         # تمام آیتم‌ها
    middle_two_items = tpl[1:3]  # شامل آیتم در اندیس ۳ نمی‌شود
    ```

    ```py
    fruits = ('banana', 'orange', 'mango', 'lemon')
    all_fruits = fruits[0:4]    # تمام آیتم‌ها
    all_fruits= fruits[0:]      # تمام آیتم‌ها
    orange_mango = fruits[1:3]  # شامل آیتم در اندیس ۳ نمی‌شود
    orange_to_the_rest = fruits[1:]
    ```

### تبدیل تاپل‌ها به لیست‌ها

ما می‌توانیم تاپل‌ها را به لیست و لیست‌ها را به تاپل تبدیل کنیم. تاپل غیرقابل تغییر است، اگر بخواهیم یک تاپل را تغییر دهیم باید آن را به لیست تبدیل کنیم.

```py
# سینتکس
tpl = ('item1', 'item2', 'item3','item4')
lst = list(tpl)
```

```py
fruits = ('banana', 'orange', 'mango', 'lemon')
fruits = list(fruits)
fruits[0] = 'apple'
print(fruits)     # ['apple', 'orange', 'mango', 'lemon']
fruits = tuple(fruits)
print(fruits)     # ('apple', 'orange', 'mango', 'lemon')
```

### بررسی یک آیتم در یک تاپل

ما می‌توانیم با استفاده از `_in_` بررسی کنیم که آیا یک آیتم در یک تاپل وجود دارد یا خیر. با این حال، متد `_discard()_` هیچ خطایی ایجاد نمی‌کند.

```py
# syntax
st = {'item1', 'item2', 'item3', 'item4'}
print("Does set st contain item3? ", 'item3' in st) # Does set st contain item3? True
```

**مثال:**

```py
fruits = {'banana', 'orange', 'mango', 'lemon'}
print('mango' in fruits ) # True
```

### افزودن آیتم به یک مجموعه

هنگامی که یک مجموعه ایجاد شد، نمی‌توانیم هیچ آیتمی را تغییر دهیم اما می‌توانیم آیتم‌های اضافی به آن اضافه کنیم.

  - افزودن یک آیتم با استفاده از `_add()_`

<!-- end list -->

```py
# syntax
st = {'item1', 'item2', 'item3', 'item4'}
st.add('item5')
```

**مثال:**

```py
fruits = {'banana', 'orange', 'mango', 'lemon'}
fruits.add('lime')
```

  - افزودن چندین آیتم با استفاده از `_update()_`
    متد `_update()_` اجازه می‌دهد چندین آیتم به یک مجموعه اضافه کنیم. `_update()_` یک آرگومان از نوع لیست می‌گیرد.

<!-- end list -->

```py
# syntax
st = {'item1', 'item2', 'item3', 'item4'}
st.update(['item5','item6','item7'])
```

**مثال:**

```py
fruits = {'banana', 'orange', 'mango', 'lemon'}
vegetables = ('tomato', 'potato', 'cabbage','onion', 'carrot')
fruits.apdate(vegetables)
```

### حذف آیتم‌ها از یک مجموعه

ما می‌توانیم با استفاده از متد `_remove()_` یک آیتم را از مجموعه حذف کنیم. اگر آیتم پیدا نشود، متد `_remove()_` خطا ایجاد می‌کند.

```py
# syntax
st = {'item1', 'item2', 'item3', 'item4'}
st.remove('item2')
```

متد `pop()` یک آیتم تصادفی را از مجموعه حذف می‌کند

```py
fruits = {"banana", 'orange', 'mango', 'lemon'}
fruits.pop()  # یک خید مجموعه حذف می‌کند

```

اگر به آیتم حذف شده علاقه داریم.

```py
fruits = {'banana', 'orange', 'mango', 'lemon'}
removed_item = fruits.pop() 
```

### پاک کردن آیتم‌ها در یک مجموعه

اگر بخواهیم مجموعه را پاک یا خالی کنیم از متد `_clear_` استفاده می‌کنیم.

```py
# syntax
st = {'item1', 'item2', 'item3', 'item4'}
st.clear()
```

**مثال:**

```py
fruits = {'banana', 'orange', 'mango', 'lemon'}
fruits.clear()
print(fruits) # set()
```

### حذف یک مجموعه

اگر بخواهیم خود مجموعه را حذف کنیم از عملگر `_del_` استفاده می‌کنیم.

```py
# syntax
st = {'item1', 'item2', 'item3', 'item4'}
del st
```

**مثال:**

```py
fruits = {'banana', 'orange', 'mango', 'lemon'}
del fruits
```

### تبدیل لیست به مجموعه

ما می‌توانیم لیست را به مجموعه و مجموعه را به لیست تبدیل کنیم. تبدیل لیست به مجموعه موارد تکراری را حذف می‌کند و فقط آیتم‌های منحصر به فرد حفظ می‌شوند.

```py
# syntax
lst = ['item1', 'item2', 'item3', 'item4', 'item1']
st = set(lst)  # {'item2', 'item4', 'item1', 'item3'} - ترتیب تصادفی است، زیرا مجموعه‌ها به طور کلی نامرتب هستند
```

**مثال:**

```py
fruits = ['banana', 'orange', 'mango', 'lemon','orange', 'banana']
fruits = set(fruits) # {'mango', 'lemon', 'banana', 'orange'}
```

### ادغام مجموعه‌ها

ما می‌توانیم دو مجموعه را با استفاده از متد `_union(_) _ یا _update()_ یا نماد _|_ برای این کار استفاده کرد.
z
  - Union (اجتماع)
    این متد یک مجموعه جدید را برمی‌گرداند.

<!-- end list -->

```py
# syntax
st1 = {'item1', 'item2', 'item3', 'item4'}
st2 = {'item5', 'item6', 'item7', 'item8'}
st3 = st1.union(st2) #st3 = st1 | st2
```

**مثال:**

```py
fruits = {'banana', 'orange', 'mango', 'lemon'}
vegetables = {'tomato', 'potato', 'cabbage','onion', 'carrot'}
print(fruits.union(vegetables)) # {'lemon', 'carrot', 'tomato', 'banana', 'mango', 'orange', 'cabbage', 'potato', 'onion'}
# یا با استفاده از این
print(fruits | vegetables)
```

  - Update
    این متد یک مجموعه را در مجموعه داده شده درج می‌کند.

<!-- end list -->

```py
# syntax
st1 = {'item1', 'item2', 'item3', 'item4'}
st2 = {'item5', 'item6', 'item7', 'item8'}
st1.update(st2) # محتویات st2 به st1 اضافه می‌شود
```

**مثال:**

```py
fruits = {'banana', 'orange', 'mango', 'lemon'}
vegetables = {'tomato', 'potato', 'cabbage','onion', 'carrot'}
fruits.update(vegetables)
print(fruits) # {'lemon', 'carrot', 'tomato', 'banana', 'mango', 'orange', 'cabbage', 'potato', 'onion'}
```

### پیدا کردن آیتم‌های اشتراک

اشتراک (Intersection) یک مجموعه شامل آیتم‌هایی که در هر دو مجموعه وجود دارند را برمی‌گرداند یا می‌توان از نماد _&_ استفاده کرد. به مثال زیر توجه کنید

```py
# syntax
st1 = {'item1', 'item2', 'item3', 'item4'}
st2 = {'item3', 'item2'}
st1.intersection(st2) # {'item3', 'item2'}
# یا با استفاده از این: st1 & st2
```

**مثال:**

```py
whole_numbers = {0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10}
even_numbers = {0, 2, 4, 6, 8, 10}
whole_numbers.intersection(even_numbers) # {0, 2, 4, 6, 8, 10}

python = {'p', 'y', 't', 'h', 'o','n'}
dragon = {'d', 'r', 'a', 'g', 'o','n'}
python.intersection(dragon)     # {'o', 'n'}
# python & dragon
```

### بررسی زیرمجموعه و ابرمجموعه

یک مجموعه می‌تواند زیرمجموعه یا ابرمجموعه مجموعه‌های دیگر باشد:

  - زیرمجموعه: `_issubset()_`
  - ابرمجموعه: `_issuperset_`

<!-- end list -->

```py
# syntax
st1 = {'item1', 'item2', 'item3', 'item4'}
st2 = {'item2', 'item3'}
st2.issubset(st1) # True
st1.issuperset(st2) # True
```

**مثال:**

```py
whole_numbers = {0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10}
even_numbers = {0, 2, 4, 6, 8, 10}
whole_numbers.issubset(even_numbers) # False, زیرا یک ابرمجموعه است
whole_numbers.issuperset(even_numbers) # True

python = {'p', 'y', 't', 'h', 'o','n'}
dragon = {'d', 'r', 'a', 'g', 'o','n'}
python.issubset(dragon)     # False
```

### بررسی تفاضل بین دو مجموعه

این متد تفاضل بین دو مجموعه را برمی‌گرداند یا می‌توان از نماد _-_ برای این کار استفاده کرد.

    ```py
# syntax
st1 = {'item1', 'item2', 'item3', 'item4'}
st2 = {'item2', 'item3'}
st2.difference(st1) # set() : st2 - st1
st1.difference(st2) # {'square', 'circle'} => st1\st2 : st2 - st1
```

**مثال:**

```py
whole_numbers = {0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10}
even_numbers = {0, 2, 4, 6, 8, 10}
whole_numbers.difference(even_numbers) # {1, 3, 5, 7, 9}

python = {'p', 'y', 't', 'o','n'}
dragon = {'d', 'r', 'a', 'g', 'o','n'}
python.difference(dragon)     # {'p', 'y', 't'}  - نتیجه نامرتب است (ویژگی مجموعه‌ها)
# python - dragon
dragon.difference(python)     # {'d', 'r', 'a', 'g'}
# dragon - python
```

### یافتن تفاضل متقارن بین دو مجموعه

این متد تفاضل متقارن بین دو مجموعه را برمی‌گرداند. این بدان معناست که مجموعه‌ای را برمی‌گرداند که شامل تمام آیتم‌های هر دو مجموعه است، به جز آیتم‌هایی که در هر دو مجموعه وجود دارند، به زبان ریاضی: (A\\B) ∪ (B\\A)

    ```py
# syntax
st1 = {'item1', 'item2', 'item3', 'item4'}
st2 = {'item2', 'item3'}
# تمام زیر (A\B)∪(B\A) است
st2.symmetric_difference(st1) # {'item1', 'item4'} : st2 ^ st1
```

**مثال:**

```py
whole_numbers = {0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10}
some_numbers = {1, 2, 3, 4, 5}
whole_numbers.symmetric_difference(some_numbers) # {0, 6, 7, 8, 9, 10}

python = {'p', 'y', 't', 'h', 'o','n'}
dragon = {'d', 'r', 'a', 'g', 'o','n'}
python.symmetric_difference(dragon)  # {'r', 't', 'p', 'y', 'g', 'a', 'd', 'h'}
# python ^ dragon
```

### مجموعه‌های مجزا

اگر دو مجموعه آیتم یا آیتم‌های مشترکی نداشته باشند، ما آنها را مجموعه‌های مجزا (disjoint sets) می‌نامیم. ما می‌توانیم با استفاده از متد `_isdisjoint()_` بررسی کنیم که آیا دو مجموعه مشترک هستند یا مجزا.

```py
# syntax
st1 = {'item1', 'item2', 'item3', 'item4'}
st2 = {'item2', 'item3'}
st2.isdisjoint(st1) # False
```

**مثال:**

```py
even_numbers = {0, 2, 4 ,6, 8}
odd_numbers = {1, 3, 5, 7, 9}
even_numbers.isdisjoint(odd_numbers) # True, چون هیچ آیتم مشترکی وجود ندارد

python = {'p', 'y', 't', 'h', 'o','n'}
dragon = {'d', 'r', 'a', 'g', 'o','n'}
python.isdisjoint(dragon)  # False, آیتم‌های مشترک وجود دارد {'o', 'n'}
```

🌕 شما یک ستاره در حال طلوع هستید. شما به تازگی چالش‌های روز ۷ را به پایان رسانده‌اید و ۷ قدم در مسیر خود به سوی عظمت جلوتر هستید. اکنون برای مغز و عضلات خود چند تمریل انجام دهید.

## 💻 تمرینات: روز ۷

```py
# sets
it_companies = {'Facebook', 'Google', 'Microsoft', 'Apple', 'IBM', 'Oracle', 'Amazon'}
A = {19, 22, 24, 20, 25, 26}
B = {19, 22, 20, 25, 26, 24, 28, 27}
age = [22, 19, 24, 25, 26, 24, 25, 24]
```

### تمرینات: سطح ۱

۱. طول مجموعه it\_companies را پیدا کنید.
۲. 'Twitter' را به it\_companies اضافه کنید.
۳. چندین شرکت IT را به طور همزمان به مجموعه it\_companies اضافه کنید.
۴. یکی از شرکت‌ها را از مجموعه it\_companies حذف کنید.
۵. تفاوت بین `remove` و `discard` چیست؟

### تمرینات: سطح ۲

۱. A و B را ادغام کنید (Join).
۲. اشتراک A و B را پیدا کنید.
۳. آیا A زیرمجموعه B است؟
۴. آیا A و B مجموعه‌های مجزا هستند؟
۵. A را با B و B را با A ادغام کنید.
۶. تفاضل متقارن بین A و B چیست؟
۷. مجموعه‌ها را به طور کامل حذف کنید.

### تمرینات: سطح ۳

۱. لیست سنین (ages) را به یک مجموعه تبدیل کنید و طول لیست و مجموعه را مقایسه کنید، کدام یک بزرگتر است؟
۲. تفاوت بین انواع داده‌های زیر را توضیح دهید: رشته (String)، لیست (list)، تاپل (tuple) و مجموعه (set).
۳. *I am a teacher and I love to inspire and teach people.* در این جمله چند کلمه منحصر به فرد استفاده شده استفاده کنید.

🎉 تبریک می‌گویم\! 🎉

[\<\< روز ۶](./06_tuples.md) | [روز ۸ \>\>](./08_dictionaries.md)
