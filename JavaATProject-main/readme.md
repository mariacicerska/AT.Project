                      OpenCart Test  Project
UI Тести

Розташування: src/test/java/opencart/ui/UITests.java

Пошук товарів (testSearchProduct)

Перевіряє коректність роботи функції пошуку

Запускається у браузерах Chrome та Firefox

Параметризований тест: пошук для iPhone, MacBook, Samsung

Додавання до кошика (testAddToCart)

Перевіряє можливість додавання товару до кошика

Перевіряє відображення повідомлення про успішне додавання

Порівняння товарів (testCompareProducts)

Перевіряє додавання товарів до списку порівняння

API Тести

Розташування: src/test/java/opencart/api/ApiTests.java

Базові тести:

testGetProducts — перевірка статусу 200 та Content-Type сторінки товару

testGetCategories — перевірка доступності сторінки категорії

testSearchProducts — параметризований тест пошуку (iPhone, MacBook, Samsung)

testGetProductById — перевірка товарів з ID: 40, 41, 42

End-to-End сценарії:

testE2ESearchFlow — Home → Search → View Product

testE2ECategoryFlow — Category → Subcategory → Product

testE2ECartFlow — Product Page → Cart Page → Checkout Page

Тести продуктивності (JMeter)

Розташування: src/test/resources/jmeter/opencart_load_test.jmx

Thread Groups (3 групи):

Browse Products — 10 потоків, перегляд головної сторінки, категорій та товарів

Search Products — 15 потоків, пошук iPhone, MacBook, Samsung

View Cart — 5 потоків, перегляд кошика та сторінки checkout

Запуск з генерацією HTML-звіту:

30 хвилин (за замовчуванням): run_jmeter_report.bat

60 хвилин: run_jmeter_report.bat -Jduration=3600