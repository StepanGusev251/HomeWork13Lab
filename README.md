# Домашняя работа Работа 13
Вариант 6: Составить программу, которая во введенной пользователем
строке: определяет, сколько в заданном предложении слов,
начинающихся с буквы, заданной пользователем.
## Код
    #include <stdio.h>
    #include <stdlib.h>
    #define _USE_MATH_DEFINES
    #include <math.h>
    #include <locale.h>
    #include <string.h>
    #define N 200
    
    int main() // вариант 6 
    {
        system("chcp 1251"); // меняет кодовую страницу (начинает работать нормально ввод символов)
        system("cls");
        setlocale(LC_ALL, "RUS");
    
        char str[N], bykva;
        int count = 0;
    
        puts("Введите строку:");
        fgets(str, N, stdin);
    
        puts("Введите букву:");
        scanf("%c", &bykva);
    
        char* ptr = str; // указатель на начало строки
    
        while (*ptr) {
            // Проверяем, является ли текущий символ первой буквой слова и совпадает ли с искомой буквой
            if ((ptr == str || *(ptr - 1) == ' ') && *ptr == bykva) {
                count++;
            }
            ptr++; // перемещаем указатель на следующий символ
        }
    
        printf("%d", count);
        return 0;
    }
## Разработчик
Гусев Степан, бИЦ-251.
