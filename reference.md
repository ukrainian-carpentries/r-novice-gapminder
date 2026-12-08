---
title: 'Довідка'
---

## Довідка

## [Вступ до R та RStudio] (episodes/01-rstudio-intro.Rmd)

- Використовуйте клавішу escape, щоб скасувати незавершені команди або запустити код
  (Ctrl+C), якщо ви використовуєте R з Shell.
- Арифметичні операції дотримуються стандартного порядку пріоритету:
  - Дужки: `(`, `)`
  - Показники степеня: `^` або `**`
  - Ділення: `/`
  - Множення: `*`
  - Додавання: `+`
  - Віднімання: `-`
- Доступний експоненційний запис, наприклад: `2e-3`
- Все, що знаходиться праворуч від `#`, є коментарем, R ігнорує це!
- Функції позначають `function_name()`. Вирази всередині
  дужок оцінюватимуться до переходу до функції, а функції
  можуть бути вбудовані.
- Математичні функції: `exp`, `sin`, `log`, `log10`, `log2` тощо.
- Оператори порівняння: `<`, `<=`, `>`, `>=`, `==`, `! =`
- Використовуйте "all.equal", щоб порівняти числа!
- `<-` це оператор призначення. Все, що знаходиться праворуч, оцінюється, потім
  зберігається у змінній, названої зліва.
- `ls` перелічує всі створені вами змінні та функції
- `rm` може бути використаний, щоб їх видалити
- При встановленні значень для аргументів функції, ви _маєте_ використовувати `=`.

## [Управління проєктами за допомогою RStudio] (episodes/02-project-intro.Rmd)

- Щоб створити новий проєкт, перейдіть до файлу -> Новий проєкт
- Встановіть пакет `packrat`, щоб створити незалежні проєкти
- `install.packages` для встановлення пакетів від CRAN
- `library` для завантаження пакету в R
- `packrat::status`, щоб перевірити, чи були встановлені всі пакети,  які згадані у ваших скриптах.

## [Пошук допомоги](episodes/03-seeking-help.Rmd)

- Щоб отримати доступ до довідки для типу функції `?function_name` або `help (function_name) `
- Використовуйте лапки для спеціальних операторів, наприклад `?» +"`
- Використовуйте нечіткий пошук, якщо ви не можете запам'ятати ім'я '??search\_term'
- [Перегляди завдань CRAN] (https://cran.at.r-project.org/web/views) є гарним початком.
- [Переповнення стека] (https://stackoverflow.com/) - це гарне місце, щоб отримати допомогу з кодом.
  - `?dput` вивантажить дані, з якими ви зараз працюєте, щоб інші могли легко їх завантажити.
  - `sessionInfo()` дає детальну інформацію про ваші налаштування, які можуть знадобитися іншим для налагодження програм.

## [Структури даних] (episodes/04-data-structures-part1.Rmd)

Індивідуальні значення в R мають належати до одного із 5 **типів даних**, кілька значень можна згрупувати в **структурах даних**.

**Типи даних**

- `typeof (object) `дає інформацію про тип даних елементів.

- Існує 5 основних типів даних:

  - `?numeric` дійсні (десяткові) числа
  - `?integer` лише цілі числа
  - `?character` текст
  - `?complex` комплексні числа
  - `?logical` значення TRUE або FALSE

  **Особливі типи:**

  - `?NA` відсутні значення
  - `?NaN` "не є числом" для невизначених значень (наприклад, `0/0`).
  - `?Inf`, `-Inf` infinity.
  - `?NULL` a data structure that doesn't exist

  `NA` can occur in any atomic vector. `NaN`, and `Inf` can only
  occur in complex, integer or numeric type vectors. Atomic vectors
  are the building blocks for all other data structures. A `NULL` value
  will occur in place of an entire data structure (but can occur as list
  elements).

**Basic data structures in R:**

- atomic `?vector` (can only contain one type)
- `?list` (containers for other objects)
- `?data.frame` two dimensional objects whose columns can contain different types of data
- `?matrix` two dimensional objects that can contain only one type of data.
- `?factor` vectors that contain predefined categorical data.
- `?array` multi-dimensional objects that can only contain one type of data

Remember that matrices are really atomic vectors underneath the hood, and that
data.frames are really lists underneath the hood (this explains some of the weirder
behaviour of R).

**[Vectors](episodes/04-data-structures-part1.Rmd)**

- `?vector()` All items in a vector must be the same type.
- Items can be converted from one type to another using _coercion_.
- The concatenate function 'c()' will append items to a vector.
- `seq(from=0, to=1, by=1)` will create a sequence of numbers.
- Items in a vector can be named using the `names()` function.

**[Factors](episodes/04-data-structures-part1.Rmd)**

- `?factor()` Factors are a data structure designed to store categorical data.
- `levels()` shows the valid values that can be stored in a vector of type factor.

**[Lists](episodes/04-data-structures-part1.Rmd)**

- `?list()` Lists are a data structure designed to store data of different types.

**[Matrices](episodes/04-data-structures-part1.Rmd)**

- `?matrix()` Matrices are a data structure designed to store 2-dimensional data.

**[Data Frames](episodes/05-data-structures-part2.Rmd)**

- `?data.frame` is a key data structure. It is a `list` of `vectors`.
- `cbind()` will add a column (vector) to a data.frame.
- `rbind()` will add a row (list) to a data.frame.

**Useful functions for querying data structures:**

- `?str` structure, prints out a summary of the whole data structure
- `?typeof` tells you the type inside an atomic vector
- `?class` what is the data structure?
- `?head` print the first `n` elements (rows for two-dimensional objects)
- `?tail` print the last `n` elements (rows for two-dimensional objects)
- `?rownames`, `?colnames`, `?dimnames` retrieve or modify the row names
  and column names of an object.
- `?names` retrieve or modify the names of an atomic vector or list (or
  columns of a data.frame).
- `?length` get the number of elements in an atomic vector
- `?nrow`, `?ncol`, `?dim` get the dimensions of a n-dimensional object
  (Won't work on atomic vectors or lists).

## [Exploring Data Frames](episodes/05-data-structures-part2.Rmd)

- `read.csv` to read in data in a regular structure
  - `sep` argument to specify the separator
    - "," for comma separated
    - "\\t" for tab separated
  - Other arguments:
    - `header=TRUE` if there is a header row

## [Subsetting data](episodes/06-data-subsetting.Rmd)

- Доступ до елементів можна отримати за допомогою:

  - Індексу
  - Імені
  - Логічних векторів

- `[` поодинокі квадратні дужки:

  - _отримання_ окремих елементів або _вибірки_ векторів
  - наприклад: `x [1] `витягує перший елемент з вектора x.
  - _отримання_ окремих елементів списку. Повернуте значення буде іншим списком `list()`.
  - _отримання стовпців_ з data.frame

- `[` з двома аргументами:

  - _отримання_ рядків та/або стовпців
    - матриці
    - фрейми даних
    - e.g. `x[1,2]` will extract the value in row 1, column 2.
    - e.g. `x[2,:]` will extract the entire second column of values.

- `[[` double square brackets to extract items from lists.

- `$` to access columns or list elements by name

- negative indices skip elements

## [Control flow](episodes/07-control-flow.Rmd)

- Use `if` condition to start a conditional statement, `else if` condition to provide
  additional tests, and `else` to provide a default
- The bodies of the branches of conditional statements must be indented.
- Use `==` to test for equality.
- `%in%` will return a `TRUE`/`FALSE` indicating if there is a match between an element and a vector.
- `X && Y` is only true if both X and Y are `TRUE`.
- `X || Y` is true if either X or Y, or both, are `TRUE`.
- Zero is considered `FALSE`; all other numbers are considered `TRUE`
- Nest loops to operate on multi-dimensional data.

## [Creating publication quality graphics](episodes/08-plot-ggplot2.Rmd)

- figures can be created with the grammar of graphics:
  - `library(ggplot2)`
  - `ggplot` to create the base figure
  - `aes`thetics specify the data axes, shape, color, and data size
  - `geom`etry functions specify the type of plot, e.g. `point`, `line`, `density`, `box`
  - `geom`etry functions also add statistical transforms, e.g. `geom_smooth`
  - `scale` functions change the mapping from data to aesthetics
  - `facet` functions stratify the figure into panels
  - `aes`thetics apply to individual layers, or can be set for the whole plot
    inside `ggplot`.
  - `theme` functions change the overall look of the plot
  - order of layers matters!
  - `ggsave` to save a figure.

## [Vectorization](episodes/09-vectorization.Rmd)

- Most functions and operations apply to each element of a vector
- `*` applies element-wise to matrices
- `%*%` for true matrix multiplication
- `any()` will return `TRUE` if any element of a vector is `TRUE`
- `all()` will return `TRUE` if _all_ elements of a vector are `TRUE`

## [Functions explained](episodes/10-functions.Rmd)

- `?"function"`
- Put code whose parameters change frequently in a function, then call it with
  different parameter values to customize its behavior.
- The last line of a function is returned, or you can use `return` explicitly
- Any code written in the body of the function will preferably look for variables defined inside the function.
- Document Why, then What, then lastly How (if the code isn't self explanatory)

## [Writing data](episodes/11-writing-data.Rmd)

- `write.table` to write out objects in regular format
- set `quote=FALSE` so that text isn't wrapped in `"` marks

## [Dataframe manipulation with dplyr](episodes/12-dplyr.Rmd)

- `library(dplyr)`
- `?select` to extract variables by name.
- `?filter` return rows with matching conditions.
- `?group_by` group data by one of more variables.
- `?summarize` summarize multiple values to a single value.
- `?mutate` add new variables to a data.frame.
- Combine operations using the `?"%>%"` pipe operator.

## [Dataframe manipulation with tidyr](episodes/13-tidyr.Rmd)

- `library(tidyr)`
- `?pivot_longer` convert data from _wide_ to _long_ format.
- `?pivot_wider` convert data from _long_ to _wide_ format.
- `?separate` split a single value into multiple values.
- `?unite` merge multiple values into a single value.

## [Producing reports with knitr](episodes/14-knitr-markdown.Rmd)

- Value of reproducible reports
- Basics of Markdown
- R code chunks
- Chunk options
- Inline R code
- Other output formats

## [Best practices for writing good code](episodes/15-wrap-up.Rmd)

- Program defensively, i.e., assume that errors are going to arise, and write code to detect them when they do.
- Write tests before writing code in order to help determine exactly what that code is supposed to do.
- Know what code is supposed to do before trying to debug it.
- Make it fail every time.
- Make it fail fast.
- Change one thing at a time, and for a reason.
- Keep track of what you've done.
- Be humble

## Glossary

[argument]{#argument}
:   A value given to a function or program when it runs.
The term is often used interchangeably (and inconsistently) with [parameter](#parameter).

[assign]{#assign}
:   To give a value a name by associating a variable with it.

[body]{#body}
:   (of a function): the statements that are executed when a function runs.

[comment]{#comment}
:   A remark in a program that is intended to help human readers understand what is going on,
but is ignored by the computer.
Comments in Python, R, and the Unix shell start with a `#` character and run to the end of the line;
comments in SQL start with `--`,
and other languages have other conventions.

[comma-separated values]{#comma-separated-values}
:   (CSV) A common textual representation for tables
in which the values in each row are separated by commas.

[delimiter]{#delimiter}
:   A character or characters used to separate individual values,
such as the commas between columns in a [CSV](#comma-separated-values) file.

[documentation]{#documentation}
:   Human-language text written to explain what software does,
how it works, or how to use it.

[floating-point number]{#floating-point-number}
:   A number containing a fractional part and an exponent.
See also: [integer](#integer).

[for loop]{#for-loop}
:   A loop that is executed once for each value in some kind of set, list, or range.
See also: [while loop](#while-loop).

[index]{#index}
:   A subscript that specifies the location of a single value in a collection,
such as a single pixel in an image.

[integer]{#integer}
:   A whole number, such as -12343. See also: [floating-point number](#floating-point-number).

[library]{#library}
:   In R, the directory(ies) where [packages](#package) are stored.

[package]{#package}
:   A collection of R functions, data and compiled code in a well-defined format. Packages are stored in a [library](#library) and loaded using the library() function.

[parameter]{#parameter}
:   A variable named in the function's declaration that is used to hold a value passed into the call.
The term is often used interchangeably (and inconsistently) with [argument](#argument).

[return statement]{#return-statement}
:   A statement that causes a function to stop executing and return a value to its caller immediately.

[sequence]{#sequence}
:   A collection of information that is presented in a specific order.

[shape]{#shape}
:   An array's dimensions, represented as a vector.
For example, a 5×3 array's shape is `(5,3)`.

[string]{#string}
:   Short for "character string",
a [sequence](#sequence) of zero or more characters.

[syntax error]{#syntax-error}
:   A programming error that occurs when statements are in an order or contain characters
not expected by the programming language.

[type]{#type}
:   The classification of something in a program (for example, the contents of a variable)
as a kind of number (e.g. [floating-point number](#floating-point-number), [integer](#integer)), [string](#string),
or something else. In R the command typeof() is used to query a variables type.

[while loop]{#while-loop}
:   A loop that keeps executing as long as some condition is true.
See also: [for loop](#for-loop).


