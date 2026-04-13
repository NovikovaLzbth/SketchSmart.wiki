## Цель

Основная цель мобильного приложения "SketchSmart" — в увлекательной и доступной форме познакомить детей с основами графического дизайна. Приложение даёт ребёнку понятную теорию, закрепляет знания через игровые тесты и помогает развить чувство цвета с помощью мини-игры.

## Задачи, необходимые для решения поставленной цели

1. Реализация модулей: Локальное хранилище, Навигация;
2. Тестирование обработки ошибок;
3. Непосредственное написание кода;
4. Тестирование на различных устройствах;
5. Устранение возникших ошибок.

## Требования

**Функциональные требования**

1. Регистрация
2. Авторизация
3. Просмотр теории;
4. Просмотр тестов; 
5. Просмотр мини-игр; 
6. Прохождение тестов;
7. Прохождение мини-игр; 
8. Просмотр прогресса на аккаунте;
9. Просмотр результатов теста;
10. Просмотр результатов мини-игры
11. Редактирование данных о себе.

**Нефункциональные требования**

1. Минимальный объем памяти на устройстве не менее 500 МБ; 
2. Отображение графики, текста без заметных искажений;
3. Соответствие гайдлайнам Apple.

## Техническое задание

[ТЗ.docx](https://github.com/user-attachments/files/20973850/default.docx)

## Спецификация

[Спецификация.docx](https://github.com/user-attachments/files/20973852/default.docx)

## Диаграмма вариантов использования

![ДВИ](https://github.com/user-attachments/assets/b065a9bc-01fc-4b36-ade8-19ec644c4498)

## Диаграмма Классов

<img width="406" alt="Снимок экрана 2025-06-05 в 20 24 46" src="https://github.com/user-attachments/assets/4bcfaa1a-b178-4375-9136-23cfd4e5d7a0" />

## Диаграмма Компонентов

<img width="471" alt="Снимок экрана 2025-06-05 в 20 27 20" src="https://github.com/user-attachments/assets/887d0510-4609-431a-9835-aa9d34e8a4d6" />

## Диаграмма последовательности

![Диаграмма последовательностей2](https://github.com/user-attachments/assets/0ce32387-5faf-426e-868d-4ac5c4d05c1c)

## Средства разработки

![Untitled](https://github.com/user-attachments/assets/5b7269ae-90da-4f5c-88e7-342edd451f11)

## Окна

<img width="171" alt="image" src="https://github.com/user-attachments/assets/26e42869-fa20-4a3b-888c-7ef8b11b6345" />
<img width="173" alt="image" src="https://github.com/user-attachments/assets/2d83f616-47ab-4ba5-b3d0-610fb27c7bcc" />
<img width="173" alt="image" src="https://github.com/user-attachments/assets/dde0610c-575a-4f1a-a8aa-8bc45e56a524" />
<img width="173" alt="image" src="https://github.com/user-attachments/assets/71a750ea-141d-4314-b84b-3d960c1ad82d" />
<img width="173" alt="image" src="https://github.com/user-attachments/assets/ec016216-2278-4e69-a2f0-8fa6ee132825" />
<img width="173" alt="image" src="https://github.com/user-attachments/assets/da8a5934-cc8d-4339-9b3d-7ccdeedbe7e9" />
<img width="173" alt="image" src="https://github.com/user-attachments/assets/0a5d630d-eae7-41f3-a433-c67fdf87c62e" />
<img width="173" alt="image" src="https://github.com/user-attachments/assets/87224ebd-9746-47be-bb53-0f22dab822ba" />
<img width="171" alt="image" src="https://github.com/user-attachments/assets/31b0257e-844d-47ea-9202-652339b210e3" />
<img width="173" alt="image" src="https://github.com/user-attachments/assets/1c6f6b41-e115-4943-987e-2112ad2aba87" />
<img width="171" alt="image" src="https://github.com/user-attachments/assets/66d68f10-666a-4521-b2a4-34606588f2e8" />
<img width="173" alt="image" src="https://github.com/user-attachments/assets/3c4cfa75-f330-4339-b1b3-a4c26fae9307" />
<img width="173" alt="image" src="https://github.com/user-attachments/assets/e3ef8a24-5c34-418b-a2e9-35ec2f9be94e" />

## Модульное тестирование

<img width="928" alt="Снимок экрана 2025-06-04 в 18 04 39" src="https://github.com/user-attachments/assets/69c02ed5-1640-4c96-83fa-b3a8a7402237" />

<img width="701" alt="Снимок экрана 2025-06-30 в 09 49 17" src="https://github.com/user-attachments/assets/8f7bce4c-ef3b-414b-8b23-e210ea6128a0" />

## Интеграционное тестирование

<img width="1011" height="671" alt="тестовые пути" src="https://github.com/user-attachments/assets/db3e71d9-7dbd-495d-bc08-2648d368d143" />

**Основные тестовые пути:**

Т1: 1-2-3-27 (аворизация)

Т2: 1-2-4-27 (регистрация)

Т3: 1-2-3-5-7-27 (открытие Профиль)

Т4: 1-2-3-5-27 (открытие Тесты)

Т5: 1-2-3-5-6-27 (открытие Теория)

Т6: 1-2-3-5-8-5-27 (игра цветовосприятие)

Т7: 1-2-3-5-9-5-27 (игра палитра памяти)

Т8: 1-2-3-5-10-5-27 (тест типографика)

Т9: 1-2-3-5-11-5-27 (тест радуга)

Т10: 1-2-3-5-12-5-27 (тест точка линия)

Т11: 1-2-3-5-13-5-27 (тест идея)

Т12: 1-2-3-5-14-5-27 (тест акцент)

Т13: 1-2-3-5-15-5-27 (тест форма)

Т14: 1-2-3-5-16-5-27 (тест дизайн мышление)

Т15: 1-2-3-5-17-5-27 (тест композиция)

Т16: 1-2-3-5-6-18-6-27 (теория введение)

Т17: 1-2-3-5-6-19-6-27 (теория точка)

Т18: 1-2-3-5-6-20-6-27 (теория радуга)

Т19: 1-2-3-5-6-21-6-27 (теория типографиув) 

Т20: 1-2-3-5-6-22-6-27 (теория композиция)

Т21: 1-2-3-5-6-23-6-27 (теория акцента)

Т22: 1-2-3-5-6-24-6-27 (теория идея)

Т23: 1-2-3-5-6-25-6-27 (теория форма)

Т24: 1-2-3-5-6-26-6-27 (теория мышление)

<img width="640" alt="Снимок экрана 2025-06-04 в 19 43 34" src="https://github.com/user-attachments/assets/5ce78da2-486d-4a6c-8948-b36d68d89337" />

<img width="639" alt="Снимок экрана 2025-06-04 в 19 44 00" src="https://github.com/user-attachments/assets/b5b63cb3-1448-4374-8637-a44350fba3bc" />

<img width="638" alt="Снимок экрана 2025-06-04 в 19 44 24" src="https://github.com/user-attachments/assets/0686d2d5-7d43-4935-80e2-e5724208b982" />

## Системное тестирование

<img width="436" alt="image" src="https://github.com/user-attachments/assets/1336ff44-7e7a-49c6-9549-c4bb351ec58c" />

## Руководство оператора

[Руководство оператора.docx](https://github.com/user-attachments/files/20604532/default.docx)

## Заключение

Мобильное приложение "SketchSmart" было успешно разработано, протестировано и отлажено в среде разработки Xcode с использованием архитектурного подхода MVVM и базы данных CoreData. В результате выполнения проекта можно считать достигнутой поставленную цель - создание приложения для обучения графическому дизайну. В процессе работы над проектом была изучена документация, проанализированы современные подходы к разработке iOS-приложений, а также выполнены функциональные требования. В ходе разработки были успешно реализованы все ключевые функции: система управления данными для теории, функционал прохождения тестов, возможность просмотра теории.








