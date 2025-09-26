# Erminia
# Актуальность
В связи с тем, что большинство научных статей/книг/учебников в интернете написано на английском языке,
то зачастую многим русскоязычным пользователям сети интернет приходится затрачивать значительную часть времени
на правильную интерпретацию содержания на русский язык. При использовании сервисов переводчиков
наподобие Яндекс.Переводчика или Гугл.Переводчика, переводы получаются рваные и их тяжело воспринимать.
Целью данного проекта является создание веб-приложения для полноценного перевода таких статей/книг/учебников с английского языка на русский.

# Перечень функциональных требований касательно веб-приложения
- Регистрация и вход пользователя
- Перевод документов
- Просмотр ранее переведенных загруженных пользователей

# Перечень функциональных требований касательно перевода
- Перевод текста с английского языка на русский с сохранением контекста
- Сохранение разметки, содержания, рисунков, библиографического списка и тд согласно шаблону.
- Чтение файлов формата PDF/DJVU
- Если PDF/DJVU представляет собой набор сканов, то распознать на них текст средствами OCR
- На выходе должен быть файл в формате PDF, обязательно содержаший текстовую информацию.

#TODO: Надо придумать шаблон разметки, наверное на латехе

#TODO: UseCase-диаграмма
////////////////////////////////////////////Вот рекомендации от DeepSeek//////////////////////////////////////

Вот пошаговый план, как нарисовать такую диаграмму для сервиса перевода DJVU/PDF, с примерами и рекомендациями.

### Шаг 1: Определите Акторов (Actors)

Актор — это роль, которую пользователь или внешняя система играет по отношению к вашему сервису.

**Основные акторы для вашего сервиса:**

1.  **Пользователь (User):** Основной актор. Любой человек, который хочет перевести документ. Можно далее уточнить, но для начала достаточно его.
2.  **Неавторизованный Пользователь (Unauthenticated User):** Пользователь, который еще не вошел в систему. У него ограниченный набор действий.
3.  **Авторизованный Пользователь (Authenticated User):** Пользователь, который прошел регистрацию/вход. Имеет полный доступ.
4.  **Администратор (Administrator):** Управляет сервисом (пользователи, мониторинг задач, обработка ошибок).
5.  **Платежная система (Payment System):** Внешняя система (например, Stripe, ЮKassa), которая обрабатывает платежи, если вы планируете платный сервис.
6.  **Система OCR/Перевода (Translation Engine):** Внешняя система или API (например, Google Cloud Translation, Yandex Translate, Tesseract OCR), которую ваш сервис использует "за кулисами".

### Шаг 2: Определите Прецеденты Использования (Use Cases)

Use Case — это цель, которую актор хочет достичь с помощью системы.

**Группа 1: Действия, связанные с файлами и переводом (Ядро сервиса)**
*   `Загрузить файл` (Upload File)
*   `Выбрать исходный язык` (Select Source Language) — может быть автоматическим.
*   `Выбрать целевой язык` (Select Target Language)
*   `Запустить процесс перевода` (Initiate Translation Process)
*   `Просмотреть статус задачи перевода` (Check Translation Status)
*   `Скачать переведенный файл` (Download Translated File)
*   `Предварительно просмотреть результат` (Preview Result)

**Группа 2: Действия по управлению аккаунтом**
*   `Зарегистрироваться` (Register)
*   `Войти в систему` (Log In)
*   `Выйти из системы` (Log Out)
*   `Восстановить пароль` (Recover Password)
*   `Управлять профилем` (Manage Profile) (например, изменить email/имя)

**Группа 3: Действия, связанные с оплатой (если сервис платный)**
*   `Пополнить баланс` (Top Up Balance)
*   `Выбрать тарифный план` (Select Pricing Plan)
*   `Просмотреть историю платежей` (View Payment History)

**Группа 4: Административные функции**
*   `Управление пользователями` (Manage Users) (блокировка, просмотр)
*   `Просмотр системной статистики` (View System Statistics)
*   `Мониторинг задач перевода` (Monitor Translation Jobs)
*   `Обработка ошибок` (Handle Errors)

### Шаг 3: Установите Связи (Relationships)

1.  **Ассоциация (Association):** Связь между актором и use case (простая стрелка).
2.  **Включение (Include):** Use Case A *всегда* включает в себя Use Case B. (стереотип `<<include>>`).
    *   Пример: `Запустить процесс перевода` **включает** `Загрузить файл` и `Выбрать целевой язык`.
3.  **Расширение (Extend):** Use Case B *может* быть расширен Use Case A при определенных условиях. (стереотип `<<extend>>`).
    *   Пример: Use Case `Пополнить баланс` **расширяет** `Запустить процесс перевода`, если у пользователя недостаточно средств.

### Шаг 4: Нарисуйте Диаграмму

Вы можете использовать инструменты like **draw.io** (бесплатно), **Lucidchart**, **Miro**, **PlantUML** или даже **Figma**.

Вот текстовое описание диаграммы на языке PlantUML (его можно вставить на [plantuml.com](https://plantuml.com/)) для визуализации:

```plantuml
@startuml
left to right direction

actor "Неавторизованный\nПользователь" as UnauthUser
actor "Авторизованный\nПользователь" as AuthUser
actor "Администратор" as Admin
actor "Платежная система" as PaymentSystem
actor "Движок перевода" as Engine

AuthUser <|-- UnauthUser

rectangle "Сервис перевода DJVU/PDF" {

  usecase "Зарегистрироваться" as UC_Register
  usecase "Войти в систему" as UC_Login

  usecase "Загрузить файл" as UC_Upload
  usecase "Выбрать язык перевода" as UC_ChooseLang
  usecase "Запустить перевод" as UC_Translate
  usecase "Скачать результат" as UC_Download
  usecase "Просмотреть статус" as UC_Status

  usecase "Пополнить баланс" as UC_Payment
  usecase "Управлять профилем" as UC_Profile

  usecase "Управление пользователями" as UC_ManageUsers
  usecase "Мониторинг задач" as UC_MonitorJobs
}

' Связи для Неавторизованного пользователя
UnauthUser --> UC_Register
UnauthUser --> UC_Login

' Связи для Авторизованного пользователя
AuthUser --> UC_Upload
AuthUser --> UC_ChooseLang
AuthUser --> UC_Translate
AuthUser --> UC_Download
AuthUser --> UC_Status
AuthUser --> UC_Payment
AuthUser --> UC_Profile

' Связи для Администратора
Admin --> UC_ManageUsers
Admin --> UC_MonitorJobs

' Связи с внешними системами
UC_Translate .> Engine : <<include>>
UC_Payment .> PaymentSystem : <<include>>

' Включения и расширения
UC_Translate .> UC_Upload : <<include>>
UC_Translate .> UC_ChooseLang : <<include>>
UC_Payment .> UC_Translate : <<extend>>

@enduml
```

### Пример получившейся диаграммы (схематично):

```
+-------------------+      +-------------------------+
|                   |      |                         |
|  Неавторизованный |----->|     Зарегистрироваться   |
|    Пользователь   |      |                         |
|                   |      +-------------------------+
+-------------------+
         |
         | (наследование)
         v
+-------------------+      +-------------------------+
|                   |------|       Загрузить файл     |
|  Авторизованный   |      +-------------------------+
|    Пользователь   |                |
+-------------------+                | <<include>>
         |                          v
         |               +-------------------------+
         |---------------|     Запустить перевод    | ---<<include>>---> (Движок перевода)
         |               +-------------------------+
         |                          ^
         |                          | <<extend>>
         |               +-------------------------+
         |---------------|      Пополнить баланс    | ---<<include>>---> (Платежная система)
         |               +-------------------------+
         |
         |---------------|     Скачать результат    |
         |               +-------------------------+

+-------------------+      +-------------------------+
|                   |------|   Управление пользователями |
|   Администратор   |      +-------------------------+
|                   |
+-------------------+
```

### Ключевые моменты для вашего сервиса:

1.  **Фокус на основном процессе:** Центр диаграммы — цепочка `Загрузить файл` -> `Запустить перевод` -> `Скачать результат`.
2.  **Авторизация:** Четко разделите, что могут делать гости, а что — зарегистрированные пользователи.
3.  **Внешние системы:** Не забудьте включить движок перевода и платежную систему как акторов. Это подчеркивает интеграционную природу сервиса.
4.  **Ошибки:** Подумайте о use-case `Обработать ошибку OCR` (например, если файл низкого качества), который может расширять основной сценарий перевода.

Эта диаграмма станет отличной основой для обсуждения с командой и создания более детальных технических спецификаций. Удачи с проектом
/////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////

#TODO: BPMN-диаграмма
//////////////////////////////////Рекомендации DeepSeek по BPMN/////////////////////////////////////////////////////////////////////////
Отлично! BPMN (Business Process Model and Notation) идеально подходит для моделирования бизнес-процессов вашего сервиса. Она покажет **последовательность действий**, **участников** и **логику** работы системы.

Вот как создать BPMN-диаграмму для ключевого процесса "Перевод документа".

### Шаг 1: Определите Участников (Pools/Lanes)

Для вашего сервиса логично выделить трех основных участников:

1.  **Пользователь (User):** Инициатор процесса.
2.  **Веб-сервис (Web Service):** Ядро вашего приложения, которое координирует процесс.
3.  **Внешние сервисы (External Services):** Движки OCR и перевода, с которыми интегрируется ваш сервис.

На диаграмме они будут представлены как **дорожки (Lanes)** внутри общего **пула (Pool)** "Сервис перевода DJVU/PDF".

### Шаг 2: Выберите Ключевой Бизнес-Процесс

Самый важный процесс — **"Обработка запроса на перевод"**. Он начинается с загрузки файла пользователем и заканчивается уведомлением о готовности.

### Шаг 3: Детализация процесса с элементами BPMN

Вот текстовое описание процесса на языке PlantUML (который поддерживает BPMN), готовое для визуализации.

```plantuml
@startbpmn
scale 1.5

'1. Определяем пул и дорожки
pool "Сервис перевода DJVU/PDF" {
  lane "Пользователь" as User {
  }
  lane "Веб-сервис" as WebService {
  }
  lane "Внешние сервисы (OCR/Translation)" as External {
  }
}

'2. Начало процесса
start

'3. Действия Пользователя
group User
  :Загружает файл (DJVU/PDF);
  :Выбирает языки (или подтверждает автоопределение);
  :Нажимает "Перевести";
endgroup

'4. Действия Веб-сервиса
group WebService
  :Сохранить файл в временное хранилище;
  -> Проверить баланс/лимиты;
  if (Баланс достаточен?) then (Да)
    :Создать задачу на перевод;
    :Списать средства;
  else (Нет)
    -> Прервать процесс;
    :Вернуть ошибку "Недостаточно средств";
    stop
  endif

  '5. Параллельные задачи: извлечение текста и его перевод
  fork
    :Извлечь текст (OCR для PDF/DJVU);
  fork again
    :Определить исходный язык текста;
  end fork

  :Передать текст и настройки в API перевода;

  '6. Взаимодействие с внешними сервисами
  group External
    :Выполнить OCR (если нужно);
    :Выполнить перевод;
  endgroup

  :Получить переведенный текст;
  :Встроить текст в исходный макет документа (создать новый файл);
  :Сохранить готовый файл;
  :Обновить статус задачи на "Завершено";

  '7. Уведомление пользователя
  :Отправить уведомление (email/push);
endgroup

'8. Действия Пользователя
group User
  :Получает уведомление;
  :Открывает страницу с историей задач;
  :Скачивает переведенный файл;
endgroup

'9. Конец процесса
stop

@endbpmn
```

### Шаг 4: Ключевые элементы и логика на диаграмме

1.  **Старт и Финиш:** Процесс начинается с события "Запрос на перевод" и заканчивается после скачивания файла.
2.  **Задачи (Activities):** Прямоугольники с скругленными углами. Это конкретные действия (`Сохранить файл`, `Выполнить OCR`).
3.  **Шлюзы (Gateways):** Ромбики. Они управляют потоком.
    *   **Exclusive Gateway (XOR):** Проверка условия "Баланс достаточен?". Процесс идет только по одной ветке (Да/Нет).
    *   **Parallel Gateway (AND):** Разделение на два параллельных потока (`Извлечь текст` и `Определить язык`). Эти задачи могут выполняться одновременно для оптимизации скорости.
4.  **События (Events):** Круги. Например, "Таймер" для автоматического удаления старых файлов или "Ошибка", если API перевода недоступно.
5.  **Поток операций (Sequence Flow):** Сплошные линии, соединяющие элементы. Показывают порядок выполнения.

### Визуальное представление (схематично):

```
[Пользователь]         [Веб-сервис]                          [Внешние сервисы]
    |                      |                                        |
    |--- Загружает файл -->|                                        |
    |--- Выбирает язык --->|                                        |
    |--- "Перевести" ----->|                                        |
    |                      |-- Сохранить файл -->                   |
    |                      |-- Проверить баланс -->                 |
    |                      |         (v)                            |
    |                      |<-- Да? --> Создать задачу -->          |
    |                      |             |                          |
    |                      |     ПАРАЛЛЕЛЬНО:                       |
    |                      |--- Извлечь текст --->|                 |
    |                      |--- Опред. язык ----->|                 |
    |                      |             |         |-- Выполнить OCR -->|
    |                      |             |<--------|                 |
    |                      |<----------------------|                 |
    |                      |--- Передать на перевод -->|             |
    |                      |                            |-- Перевести -->|
    |                      |<---------------------------|             |
    |                      |-- Создать новый файл -->                 |
    |                      |-- Сохранить результат -->                |
    |                      |-- Отправить уведомление -->              |
    |<-- Уведомление ------|                                        |
    |--- Открывает историю ->|                                      |
    |--- Скачивает файл ---->|                                      |
```

### Дополнительные процессы для моделирования:

1.  **Процесс регистрации и оплаты:**
    *   Старт: Пользователь нажимает "Зарегистрироваться".
    *   Процесс: Заполнение формы -> Проверка email -> Выбор тарифа -> Перенаправление в платежный шлюз -> Подтверждение оплаты -> Активация аккаунта.
    *   Шлюз: Если оплата не прошла, предложить повторить.

2.  **Процесс обработки ошибок:**
    *   Событие: "Ошибка API перевода".
    *   Действия: Записать ошибку в лог, повторить запрос (3 раза), если не помогло — изменить статус задачи на "Ошибка", уведомить пользователя и администратора.

**Рекомендация:** Начните с главного процесса (как выше), а затем детализируйте дополнительные на отдельных диаграммах. Это поможет не перегружать одну схему.

Для рисования используйте те же инструменты: **draw.io** (есть специальная палитра BPMN), **Camunda Modeler**, **Visual Paradigm**.
////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////

ER-диаграмма
/////////////////////////////////////////////Рекомендации DeepSeek//////////////////////////////////////////////////////////////////
Отличный вопрос! ER-диаграмма покажет **структуру данных** вашего сервиса. Вот предлагаемая схема сущностей и их взаимосвязей.

### Ключевые сущности и их атрибуты

```sql
-- Основные сущности
User (Пользователь)
- user_id (PK, UUID)
- email (UNIQUE)
- password_hash
- full_name
- registration_date
- last_login_date
- timezone
- status (active, suspended)

Document (Документ)
- document_id (PK, UUID)
- user_id (FK to User)
- original_filename
- stored_filename (путь в файловом хранилище)
- file_size
- file_type (djvu, pdf)
- upload_date
- language_detected
- page_count

TranslationJob (Задача перевода)
- job_id (PK, UUID)
- user_id (FK to User)
- document_id (FK to Document)
- source_language
- target_language
- status (pending, processing, completed, failed)
- created_at
- started_at
- completed_at
- error_message

TranslatedDocument (Переведенный документ)
- translated_doc_id (PK, UUID)
- job_id (FK to TranslationJob)
- stored_filename
- file_size
- created_at

PaymentTransaction (Транзакция)
- transaction_id (PK, UUID)
- user_id (FK to User)
- type (topup, subscription, pay_per_use)
- amount
- currency
- status (pending, completed, failed)
- payment_gateway_id (ID из внешней системы)
- created_at

TariffPlan (Тарифный план)
- plan_id (PK)
- name (Free, Pro, Enterprise)
- price_per_month
- price_per_page
- max_pages_per_month
- features (JSON)

UserSubscription (Подписка пользователя)
- subscription_id (PK, UUID)
- user_id (FK to User)
- plan_id (FK to TariffPlan)
- start_date
- end_date
- status (active, expired, canceled)
```

### ER-диаграмма на PlantUML

```plantuml
@startuml
!theme plain

entity User {
  * user_id : UUID <<PK>>
  --
  * email : VARCHAR(255) <<UNIQUE>>
  * password_hash : VARCHAR(255)
  full_name : VARCHAR(100)
  * registration_date : DATETIME
  last_login_date : DATETIME
  timezone : VARCHAR(50)
  status : ENUM
}

entity Document {
  * document_id : UUID <<PK>>
  --
  * user_id : UUID <<FK>>
  * original_filename : VARCHAR(255)
  * stored_filename : VARCHAR(500)
  file_size : BIGINT
  file_type : ENUM
  * upload_date : DATETIME
  language_detected : VARCHAR(10)
  page_count : INT
}

entity TranslationJob {
  * job_id : UUID <<PK>>
  --
  * user_id : UUID <<FK>>
  * document_id : UUID <<FK>>
  source_language : VARCHAR(10)
  * target_language : VARCHAR(10)
  * status : ENUM
  * created_at : DATETIME
  started_at : DATETIME
  completed_at : DATETIME
  error_message : TEXT
}

entity TranslatedDocument {
  * translated_doc_id : UUID <<PK>>
  --
  * job_id : UUID <<FK>>
  * stored_filename : VARCHAR(500)
  file_size : BIGINT
  * created_at : DATETIME
}

entity TariffPlan {
  * plan_id : INT <<PK>>
  --
  * name : VARCHAR(50)
  price_per_month : DECIMAL(10,2)
  price_per_page : DECIMAL(10,4)
  max_pages_per_month : INT
  features : JSON
}

entity UserSubscription {
  * subscription_id : UUID <<PK>>
  --
  * user_id : UUID <<FK>>
  * plan_id : INT <<FK>>
  * start_date : DATE
  * end_date : DATE
  status : ENUM
}

entity PaymentTransaction {
  * transaction_id : UUID <<PK>>
  --
  * user_id : UUID <<FK>>
  * type : ENUM
  * amount : DECIMAL(10,2)
  currency : VARCHAR(3)
  * status : ENUM
  payment_gateway_id : VARCHAR(100)
  * created_at : DATETIME
}

' Связи между сущностями
User ||--o{ Document : "has"
User ||--o{ TranslationJob : "creates"
User ||--o{ PaymentTransaction : "makes"
User ||--o{ UserSubscription : "subscribes"

Document ||--o{ TranslationJob : "processed_in"
TranslationJob ||--|| TranslatedDocument : "produces"

TariffPlan ||--o{ UserSubscription : "used_in"

' Связь для отслеживания потребления
entity UsageLog {
  * log_id : UUID <<PK>>
  user_id : UUID <<FK>>
  job_id : UUID <<FK>>
  pages_processed : INT
  cost : DECIMAL(10,4)
  log_date : DATE
}

TranslationJob ||--|| UsageLog : "logs_usage"

@enduml
```

### Визуальное представление связей (схематично):

```
    [User] (1) 
       |
       |--- (1:N) --- [Document]
       |--- (1:N) --- [TranslationJob] 
       |--- (1:N) --- [PaymentTransaction]
       |--- (1:N) --- [UserSubscription] --- (N:1) --- [TariffPlan]
                      
[Document] (1) --- (1:N) --- [TranslationJob] (1) --- (1:1) --- [TranslatedDocument]
                                       |
                                  (1:1) --- [UsageLog]
```

### Ключевые особенности данной модели:

1. **Масштабируемость**: Все ID в UUID, что позволяет легко шардировать базу.
2. **Аудитинг**: У всех сущностей есть временные метки создания.
3. **Гибкая система оплаты**: 
   - Поддержка подписок (`UserSubscription`)
   - Оплата по факту использования (`UsageLog`)
   - История транзакций (`PaymentTransaction`)

4. **Надежность хранения файлов**:
   - `Document` и `TranslatedDocument` разделены для четкого разграничения оригиналов и результатов
   - `stored_filename` содержит путь в объектном хранилище (S3-совместимом)

5. **Мониторинг и аналитика**:
   - `UsageLog` позволяет строить отчеты по потреблению
   - Статусы задач (`TranslationJob.status`) дают полный контроль над pipeline

6. **Гибкая тарификация**: 
   - `TariffPlan.features` в формате JSON позволяет добавлять новые возможности без изменения схемы

Эта ERD покрывает все основные сценарии из use-case и BPMN диаграмм, обеспечивая надежную основу для разработки базы данных.
////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////

Диаграмма компонентов системы
////////////////////////////////////////Рекомендации DeepSeek///////////////////////////////////////////////////////////////////////////
Отличный вопрос! Компонентная диаграмма покажет **архитектуру системы** на уровне модулей/компонентов и их взаимодействия. Вот предлагаемая структура для вашего сервиса.

## Компонентная диаграмма на PlantUML

```plantuml
@startuml
!theme cerulean

package "Web Client" {
  [React/Vue.js SPA] as Frontend
  [File Upload Component] as Uploader
  [Real-time Status Updates] as Status
}

package "API Gateway" {
  [NGINX] as Gateway
  [Authentication Middleware] as Auth
  [Rate Limiting] as RateLimit
}

package "Backend Services" {
  [User Service] as UserService
  [File Processing Service] as FileService
  [Translation Orchestrator] as Orchestrator
  [Payment Service] as PaymentService
  [Notification Service] as NotificationService
}

package "Worker Services" {
  [OCR Worker] as OCRWorker
  [Translation Worker] as TranslateWorker
  [PDF/DJVU Processor] as DocProcessor
}

package "External Services" {
  [Cloud Storage\n(S3/Azure Blob)] as Storage
  [Message Queue\n(RabbitMQ/Redis)] as MessageQueue
  [Database\n(PostgreSQL)] as Database
  [Cache\n(Redis)] as Cache
}

package "Third-party APIs" {
  [OCR API\n(Google Vision/Tesseract)] as OCRAPI
  [Translation API\n(DeepL/Yandex)] as TranslateAPI
  [Payment Gateway\n(Stripe/YooKassa)] as PaymentAPI
  [Email Service\n(SendGrid)] as EmailAPI
}

' Connections between components
Frontend --> Gateway : HTTPS/REST API
Uploader --> Gateway : File Upload

Gateway --> Auth : Validate JWT
Gateway --> RateLimit : Check limits
Gateway --> UserService : Route requests

UserService --> Database : User data
UserService --> Cache : Sessions

FileService --> Storage : Store files
FileService --> MessageQueue : Queue processing tasks

Orchestrator --> MessageQueue : Manage job queue
Orchestrator --> OCRWorker : Start OCR
Orchestrator --> TranslateWorker : Start translation
Orchestrator --> NotificationService : Send status updates

OCRWorker --> OCRAPI : Process images
OCRWorker --> DocProcessor : Extract text from DJVU/PDF

TranslateWorker --> TranslateAPI : Translate text
TranslateWorker --> DocProcessor : Rebuild document

DocProcessor --> Storage : Save results

PaymentService --> PaymentAPI : Process payments
PaymentService --> Database : Record transactions

NotificationService --> EmailAPI : Send emails
NotificationService --> Frontend : WebSocket updates

Database --> Cache : Cache frequently used data
MessageQueue --> Worker Services : Distribute tasks

' Grouping for clarity
cloud AWS {
  Storage
  MessageQueue
  Cache
}

cloud External {
  OCRAPI
  TranslateAPI
  PaymentAPI
  EmailAPI
}

@enduml
```

## Описание ключевых компонентов

### 1. **Frontend Layer (Веб-клиент)**
- **React/Vue.js SPA** - одностраничное приложение
- **File Upload Component** - компонент загрузки с прогресс-баром
- **Real-time Status Updates** - обновления статуса через WebSockets

### 2. **API Gateway**
- **NGINX** - балансировка нагрузки и SSL termination
- **Authentication Middleware** - JWT валидация
- **Rate Limiting** - ограничение запросов по тарифам

### 3. **Core Business Services**
```yaml
User Service:
  - Регистрация/аутентификация
  - Управление профилем
  - Тарифы и лимиты

File Processing Service:
  - Валидация файлов (размер, тип)
  - Временное хранение
  - Подготовка для обработки

Translation Orchestrator:
  - Координация всего pipeline
  - Управление состоянием задач
  - Обработка ошибок и ретраи
```

### 4. **Worker Services (Асинхронная обработка)**
```yaml
OCR Worker:
  - Извлечение текста из изображений
  - Поддержка DJVU/PDF форматов
  - Языковое определение

Translation Worker:
  - Пакетный перевод текста
  - Сохранение форматирования
  - Пост-обработка результатов

PDF/DJVU Processor:
  - Разбор исходного документа
  - Встраивание переведенного текста
  - Сохранение оригинального layout
```

### 5. **Infrastructure Components**
```yaml
Database (PostgreSQL):
  - users, documents, jobs, payments
  - Транзакции и ACID гарантии

Cloud Storage (S3):
  - Хранение исходных файлов
  - Хранение результатов
  - Backup и репликация

Message Queue (RabbitMQ):
  - Асинхронная обработка задач
  - Балансировка нагрузки
  - Retry механизм

Cache (Redis):
  - Сессии пользователей
  - Кеширование статусов
  - Очереди задач
```

## Альтернативная упрощенная диаграмма (высокоуровневая)

```plantuml
@startuml
!theme aws-orange

[Web Client] as client

node "Application Server" {
  [API Gateway] as gateway
  [Business Logic] as logic
  [Task Scheduler] as scheduler
}

node "Processing Cluster" {
  [Worker 1] as w1
  [Worker 2] as w2
  [Worker N] as wn
}

database "Data Storage" {
  [SQL Database] as db
  [File Storage] as storage
  [Cache] as cache
}

cloud "External APIs" {
  [OCR Service] as ocr
  [Translate Service] as trans
}

client --> gateway : HTTP/WebSocket
gateway --> logic : API Calls
logic --> db : Data Persistence
logic --> scheduler : Create Jobs
scheduler --> w1 : Distribute Tasks
w1 --> ocr : Process Images
w1 --> trans : Translate Text
w1 --> storage : Save Results
storage --> client : Download Files

@enduml
```

## Ключевые преимущества такой архитектуры:

1. **Микросервисная архитектура** - каждый компонент независим
2. **Горизонтальное масштабирование** - особенно воркеров обработки
3. **Отказоустойчивость** - Message Queue гарантирует обработку
4. **Производительность** - кеширование и асинхронная обработка
5. **Поддержка разных провайдеров** - легко заменить OCR/Translation APIs

Эта диаграмма дает полное представление о технической архитектуре сервиса и может служить основой для технического проектирования!
