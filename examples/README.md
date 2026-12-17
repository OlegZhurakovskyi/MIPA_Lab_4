# Демонстрація роботи AI Analytics Assistant

Тестування виконано в Google Colab на датасеті лабораторної роботи №3 через інтерактивний інтерфейс асистента.

## 1. Інтерфейс

<img width="661" height="666" alt="image" src="https://github.com/user-attachments/assets/4c521e43-c70b-4049-bb49-e42319bcbde6" />

Інтерфейс забезпечує вибір аналітичної функції, параметрів аналізу та редагування промптів.

## 2. Автоматичний EDA

Параметри тестування:

- CSV-файл: payments.csv.
- Числова колонка: amount_usd.
- Категоріальна колонка: feature_type_id.
- Промпти: стандартна версія V1.

<img width="716" height="288" alt="image" src="https://github.com/user-attachments/assets/df1c97e4-4d7c-451f-abae-7f8d657f68ea" />

<img width="587" height="546" alt="image" src="https://github.com/user-attachments/assets/7e3dbf1f-3041-4186-a15e-d4d7e2288758" />

<img width="1127" height="540" alt="image" src="https://github.com/user-attachments/assets/231937a4-7cdd-4283-a2f9-03fb9cf64477" />

<img width="1042" height="413" alt="image" src="https://github.com/user-attachments/assets/6d51f597-bbe8-421d-9fb3-1d63084cd61d" />

<img width="1062" height="627" alt="image" src="https://github.com/user-attachments/assets/77304323-df70-4f93-8a41-f34babb350ff" />

<img width="1090" height="502" alt="image" src="https://github.com/user-attachments/assets/b679c45e-f3f0-4288-9fc4-c188af1dabcf" />

<img width="1087" height="562" alt="image" src="https://github.com/user-attachments/assets/d37f6081-2155-49be-90fa-0ea9210db2ea" />

Встановлено, що таблиця містить 11 330 записів та 4 колонки. Пропуски й дублікати відсутні.

Методом IQR виявлено 2 561 потенційний викид (22,60%).

Час генерації відповіді LLM — 122,49 с.

Структурну та числову валідацію пройдено. Виявлено дублювання висновків та інтерпретацію окремих статистичних показників.

## 3. Генерація аналітичних гіпотез

Параметри тестування:

- Попередній період: 27.04.2024 – 03.05.2024.
- Поточний період: 04.05.2024 – 10.05.2024.
- Промпти: стандартна версія V3.

<img width="933" height="488" alt="image" src="https://github.com/user-attachments/assets/78f5add0-5688-40ad-b484-c17a795839d6" />

<img width="1037" height="616" alt="image" src="https://github.com/user-attachments/assets/5d3b7c9c-07fc-4003-893a-b55dc73ab245" />

<img width="1028" height="610" alt="image" src="https://github.com/user-attachments/assets/98a2e909-e881-45f5-bc71-b1d144993b45" />

<img width="682" height="215" alt="image" src="https://github.com/user-attachments/assets/21d210cc-4274-47b6-9a0e-cf23e639673a" />

Отримано п'ять гіпотез із числовими обґрунтуваннями та напрямами перевірки.

Час генерації — 151,59 с.

Структурну валідацію пройдено. Виявлено повторюваність окремих припущень та недостатню конкретність способів перевірки.

## 4. Executive Summary

Використано ті самі часові періоди та стандартні промпти.

<img width="431" height="330" alt="image" src="https://github.com/user-attachments/assets/8fa808da-e65b-4006-8231-5b3f6c5b7205" />

<img width="1662" height="253" alt="image" src="https://github.com/user-attachments/assets/a87c41cc-209a-4aa4-9391-6913d7bd72a2" />

Сформовано бізнес-звіт із порівнянням восьми продуктових метрик, поясненням їх значення та рекомендаціями.

Основні зміни:

- Виручка: -4,76%.
- Активні користувачі: -27,31%.
- Середній DAU: -38,83%.
- Середній платіж: +0,86%.

Час генерації — 134,03 с.

Структурну валідацію пройдено. Рекомендації потребують конкретизації.

## 5. Власне запитання

Запит:

> Яка продуктова метрика зазнала найбільшого відносного зниження за досліджувані періоди? Вкажи величину її зміни та поясни, чому варто приділити їй увагу. Відповідай стисло.

<img width="660" height="322" alt="image" src="https://github.com/user-attachments/assets/109aa9c2-14c2-4921-80d2-4b8d1a222cfb" />

<img width="1722" height="385" alt="image" src="https://github.com/user-attachments/assets/b7619401-9717-4566-ba21-68e5587fc248" />

Модель повернула текстову відповідь, проте неправильно визначила метрику з найбільшим відносним зниженням.

Правильна відповідь — середній DAU (-38,83%), тоді як модель обрала ARPPU (-1,92%).

Загальний час виконання — 125,60 с.

## 6. Підсумок тестування

Тестування підтвердило технічну працездатність усіх чотирьох режимів асистента.

Програмно розраховані показники відповідають контрольним значенням. Водночас виявлено обмеження мовної моделі щодо якості інтерпретацій, формування гіпотез та порівняння числових показників.

Результати LLM потребують критичної оцінки аналітиком.
