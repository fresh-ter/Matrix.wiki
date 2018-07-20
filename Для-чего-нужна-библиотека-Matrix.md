
Данная библиотека избавляет вас от написания длинного кода для подключения семисегментного индикатора (или матрицы) и дальнейшей работы с ним (ней).


***

Пример программы для Arduino с использованием `Matrix`, выводящей четырёхзначное число на 7-сегментную матрицу 3641AS:

```c++
#include <Matrix.h>

int matrix_pinDigits[4] = {8,11,12,2};
int matrix_pinSegments[8] = {9,13,4,6,7,10,3,5};
Matrix m(matrix_pinDigits, matrix_pinSegments);

void setup()
{

}
void loop()
{
    m.showIntNumber(1024);
}
```

#### Как просто!