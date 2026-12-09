Тема 1. Корневая структура и тег Корневой элемент XML-документа определяет пространство имен Android и связывает манифест с механизмом слияния (Manifest Merger) во время сборки Gradle.

Пример кода

<!-- Дочерние узлы: permissions, features, application -->
Задания для закрепления Декларация пространств имен: Добавьте в корневой тег пространство имен xmlns:tools для управления директивами переопределения конфликтов при слиянии библиотечных манифестов. Исключение из слияния: Используя атрибут tools:node="remove", напишите директиву удаления нежелательного разрешения, добавляемого внешней сторонней библиотекой.
<!-- Удаляем нежелательное разрешение, навязываемое сторонней библиотекой -->
<uses-permission
    android:name="android.permission.ACCESS_BACKGROUND_LOCATION"
    tools:node="remove" />
Разрешение конфликта атрибутов: Примените tools:replace="android:allowBackup" для принудительной установки собственного флага бэкапа поверх значения зависимости. Определение пространства имен кастомных атрибутов: Напишите XML-блок манифеста с поддержкой разделяемого ID пользователя (android:sharedUserId, с учетом ограничений устаревания).
<!-- ВНИМАНИЕ: android:sharedUserId устарел начиная с Android 29 (API 29).
     Приложения, использующие его, не могут публиковаться в Google Play
     для новых версий. Используется только для системных/предустановленных
     приложений, поставляемых в одном подписанном образе. -->
Проверка синтаксической валидности: Составьте минимальный валидный каркас файла AndroidManifest.xml, готовый для успешной компиляции утилитой aapt2.
<application
    android:label="@string/app_name"
    android:icon="@mipmap/ic_launcher">
    <activity
        android:name=".MainActivity"
        android:exported="true">
        <intent-filter>
            <action android:name="android.intent.action.MAIN" />
            <category android:name="android.intent.category.LAUNCHER" />
        </intent-filter>
    </activity>
</application>
Тема 2. Тег : глобальные свойства приложения Тег задает мета-характеристики всего процесса: тему оформления, иконку, кастомный класс-наследник Application, правила резервного копирования и политику сетевой безопасности.
Атрибуты безопасности и оформления Атрибут Тип значения Назначение android:name Класс (.App) Кастомный подкласс android.app.Application android:icon / roundIcon @mipmap/* Векторная или растровая адаптивная иконка android:theme @style/* Глобальная системная тема (Material 3) android:allowBackup boolean Разрешение резервного копирования данных через ADB/Cloud android:usesCleartextTraffic boolean Разрешение незашифрованного HTTP-трафика (false по умолчанию) android:networkSecurityConfig @xml/* Ссылка на файл кастомных сертификатов и SSL-Pinning android:supportsRtl boolean Поддержка арабских и еврейских языков с письмом справа налево Пример кода

<!-- Компоненты приложения -->
Задания для закрепления Защита от утечки данных через бэкап: Сконфигурируйте тег для финансового приложения, полностью запретив бэкап и извлечение данных через утилиту ADB. Подключение SSL-Pinning конфига: Добавьте атрибут android:networkSecurityConfig со ссылкой на XML-ресурс и составьте шаблон самого файла конфигурации безопасности. Регистрация кастомного Application: Зарегистрируйте класс .MainApplication, в котором будет происходить инициализация DI-контейнера и аналитики. Локализация названия приложения: Настройте атрибут android:label так, чтобы название бралось из строковых ресурсов с поддержкой динамической смены языка. Поддержка больших куч памяти (Large Heap): Добавьте атрибут android:largeHeap="true" для графического редактора и обоснуйте риски его бездумного использования. Тема 3. Регистрация четырех фундаментальных компонентов В Android любой компонент, способный выступать независимой точкой входа в приложение, обязан быть явно объявлен в манифесте.
Архитектурные требования Android 12+ (API 31+) Если компонент содержит , атрибут android:exported обязан быть явно выставлен в true или false. Несоблюдение приводит к ошибке установки INSTALL_FAILED_VERIFICATION_FAILURE.

Пример кода <application ...>

<!-- 1. Экран авторизации (Точка входа) -->
<activity
    android:name=".ui.AuthActivity"
    android:exported="true">
    <intent-filter>
        <action android:name="android.intent.action.MAIN" />
        <category android:name="android.intent.category.LAUNCHER" />
    </intent-filter>
</activity>

<!-- 2. Внутренний экран профиля -->
<activity
    android:name=".ui.ProfileActivity"
    android:exported="false"
    android:screenOrientation="portrait"
    android:launchMode="singleTop" />

<!-- 3. Фоновая служба воспроизведения медиа (Android 14+) -->
<service
    android:name=".playback.MediaService"
    android:exported="false"
    android:foregroundServiceType="mediaPlayback" />

<!-- 4. Широковещательный приемник перезагрузки устройства -->
<receiver
    android:name=".receivers.BootReceiver"
    android:exported="false">
    <intent-filter>
        <action android:name="android.intent.action.BOOT_COMPLETED" />
    </intent-filter>
</receiver>

<!-- 5. Провайдер безопасного обмена файлами -->
<provider
    android:name="androidx.core.content.FileProvider"
    android:authorities="${applicationId}.fileprovider"
    android:exported="false"
    android:grantUriPermissions="true">
    <meta-data
        android:name="android.support.FILE_PROVIDER_PATHS"
        android:resource="@xml/file_paths" />
</provider>
Задания для закрепления Регистрация стартовой Activity: Объявите экран SplashScreenActivity в качестве единственной стартовой точки запуска с главного экрана смартфона. Изоляция служебного сервиса: Опишите фоновый сервис синхронизации локальной базы данных, гарантировав невозможность его вызова из внешних приложений. Блокировка пересоздания при повороте: Сконфигурируйте для игровой Activity атрибут android:configChanges="orientation|screenSize|keyboardHidden". Выбор режима запуска (launchMode): Зарегистрируйте экран звонка IncomingCallActivity с режимом запуска singleInstance. Безопасная настройка FileProvider: Напишите полную декларацию FileProvider для выдачи временного доступа камере к сохранению сделанного снимка. Тема 4. Механизм и Deep Links (App Links) Интент-фильтры сообщают системе, какие неявные намерения (Implicit Intents) готов обработать компонент: открытие ссылки, отправка текста (ACTION_SEND), просмотр геоточки или веб-адреса.
Структура Intent-фильтра Элемент Назначение Типичные значения Действие, на которое реагирует компонент ACTION_VIEW, ACTION_SEND, ACTION_DIAL Контекст использования DEFAULT, BROWSABLE, LAUNCHER Схема, хост, путь и MIME-тип данных scheme="https", host="shop.ru", mimeType="image/*" Пример кода (Android App Links с авто-верификацией)

<!-- Кастомная схема: myapp://products/view?id=123 -->
<intent-filter>
    <action android:name="android.intent.action.VIEW" />
    <category android:name="android.intent.category.DEFAULT" />
    <category android:name="android.intent.category.BROWSABLE" />
    <data android:scheme="myapp" android:host="products" />
</intent-filter>

<!-- Официальный App Link (проверяется через assetlinks.json на домене) -->
<intent-filter android:autoVerify="true">
    <action android:name="android.intent.action.VIEW" />
    <category android:name="android.intent.category.DEFAULT" />
    <category android:name="android.intent.category.BROWSABLE" />
    <data
        android:scheme="https"
        android:host="store.university.ru"
        android:pathPrefix="/item/" />
</intent-filter>
Задания для закрепления Перехват функции "Поделиться" (Share Target): Зарегистрируйте Activity, способную принимать изображения любого формата через системный диалог ACTION_SEND. Обработка звонковых ссылок: Настройте фильтр для перехвата номеров телефонов со схемой tel:. Диплинк с маской пути: Напишите тег с атрибутом android:pathPattern, фильтрующий только PDF-документы: .*\\.pdf. Фильтрация по нескольким MIME-типам: Сконфигурируйте интент-фильтр, принимающий текстовые файлы (text/plain) и веб-страницы (text/html). Настройка авто-верификации (App Link): Добавьте директиву android:autoVerify="true" и опишите назначение связи с файлом /.well-known/assetlinks.json. Тема 5. Разрешения: и модель безопасности Разрешения делятся на нормальные (Normal, выдаются при установке) и опасные (Dangerous, требуют runtime-запроса у пользователя).
Современные требования Android 13–15+ Доступ к уведомлениям требует отдельного разрешения POST_NOTIFICATIONS. Доступ к медиа разделен: READ_MEDIA_IMAGES, READ_MEDIA_VIDEO, READ_MEDIA_AUDIO. Сервисы переднего плана требуют явного указания типа разрешения: FOREGROUND_SERVICE_LOCATION, FOREGROUND_SERVICE_CAMERA и т.д. Пример кода <manifest ...>

<!-- 1. Нормальное разрешение (доступ в сеть) -->
<uses-permission android:name="android.permission.INTERNET" />
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />

<!-- 2. Опасное разрешение (геолокация) -->
<uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" />
<uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION" />

<!-- 3. Медиафайлы (Android 13+) -->
<uses-permission android:name="android.permission.READ_MEDIA_IMAGES" />

<!-- 4. Ограничение по версии SDK (вибрация только до Android 12) -->
<uses-permission
    android:name="android.permission.VIBRATE"
    android:maxSdkVersion="31" />

<!-- 5. Декларация собственного разрешения для защиты провайдера -->
<permission
    android:name="com.university.permission.READ_INTERNAL_LOGS"
    android:protectionLevel="signature" />
Задания для закрепления Разрешения для геолокационного трекера: Объявите набор разрешений для непрерывного фонового трекинга: приблизительная геопозиция, точная геопозиция и фоновая геопозиция (ACCESS_BACKGROUND_LOCATION). Разрешение уведомлений: Добавьте разрешение POST_NOTIFICATIONS с директивой поддержки обратной совместимости для старых версий ОС. Защита собственного компонента: Создайте кастомное разрешение с уровнем защиты signature, чтобы только приложения с тем же ключом подписи могли обращаться к сервису.
Ограничение максимальной версии SDK: Используя атрибут android:maxSdkVersion, ограничьте действие разрешения записи во внешнюю память (WRITE_EXTERNAL_STORAGE) версией Android 9 (API 28). Точные будильники (Exact Alarms): Зарегистрируйте разрешение SCHEDULE_EXACT_ALARM и объясните строгие правила модерации Google Play для этого типа разрешений. Тема 6. Аппаратные фильтры и видимость пакетов Тег фильтрует отображение приложения в Google Play в зависимости от наличия физических чипов и датчиков на устройстве. Тег (Android 11+) открывает видимость других установленных приложений (Package Visibility).

Пример кода <manifest ...>

<!-- Требуется камера с автофокусом обязательно -->
<uses-feature
    android:name="android.hardware.camera"
    android:required="true" />
<uses-feature
    android:name="android.hardware.camera.autofocus"
    android:required="false" />

<!-- Требуется модуль BLE (Bluetooth Low Energy) -->
<uses-feature
    android:name="android.hardware.bluetooth_le"
    android:required="true" />

<!-- Доступ к внешним пакетам (Package Visibility) -->
<queries>
    <!-- Разрешить взаимодействие с браузерами -->
    <intent>
        <action android:name="android.intent.action.VIEW" />
        <data android:scheme="https" />
    </intent>
    <!-- Разрешить обращение к приложению оплаты конкретного банка -->
    <package android:name="ru.sberbankmobile" />
</queries>
Задания для закрепления Необязательный датчик отпечатка пальца: Опишите фичу сканера отпечатков пальцев так, чтобы приложение могло устанавливаться на устройства без биометрии. Фильтрация устройств с NFC: Напишите манифест-декларацию для платежного стикера или терминала, требующую физического наличия чипа NFC. Декларация вызова сторонней навигации: С помощью блока опишите возможность проверки наличия установленного приложения Яндекс Карты или 2ГИС. Телефония и отправка SMS: Задекларируйте признак android.hardware.telephony со значением required="false" для обеспечения совместимости приложения с планшетами без SIM-карт. Поддержка контроллеров: Настройте фичу поддержки геймпадов для Android TV версии вашего приложения. Тема 7. Метаданные и тонкая конфигурация окружения Тег передает произвольные пары «ключ-значение» системным компонентам и внешним SDK (Google Maps, аналитика, архитектурные провайдеры).
Пример кода <application ...>

<!-- API ключ картографического сервиса -->
<meta-data
    android:name="com.google.android.geo.API_KEY"
    android:value="@string/google_maps_key" />

<!-- Отключение автоматической инициализации Firebase Analytics -->
<meta-data
    android:name="firebase_analytics_collection_deactivated"
    android:value="true" />

<!-- Файл конфигурации мультиязычности (Per-App Language) -->
<meta-data
    android:name="android.content.res.LocaleConfig"
    android:resource="@xml/locales_config" />
Задания для закрепления Интеграция карт: Добавьте тег метаданных для внедрения ключа Яндекс MapKit внутри элемента . Конфигуратор смены языка внутри приложения: Зарегистрируйте ресурс LocaleConfig для встроенного селектора языков в Android 13+. Метаданные внутри конкретной Activity: Привяжите системный поисковый конфигуратор (android.app.searchable) к конкретному экрану SearchActivity. Отключение Startup-библиотеки: Настройте метаданные для ручной инициализации библиотеки androidx.startup. Масштабирование экранов (High Refresh Rate): Добавьте мета-параметры для активации поддержки частоты развертки дисплея 120 Гц. Практические задания: Задания разделены по реальным сценариям разработки коммерческих приложений (FinTech, IoT, Media, Social, Delivery, Enterprise).
Блок 1: Архитектура, слияние манифестов и запуск Диагностика конфликта библиотек: Внешняя библиотека объявляет minSdkVersion="24", а ваш проект minSdkVersion="21". Напишите директиву tools:overrideLibrary, разрешающую конфликт. Скрытие иконки приложения из лаунчера: Сконфигурируйте Activity так, чтобы она была доступна только по вызову из другого приложения, но не отображалась в списке приложений смартфона. Splash Screen в Android 12+: Настройте метаданные и тему стартового экрана Theme.SplashScreen в блоке Activity в соответствии со стандартами Android Core Splashscreen. Алиас Activity (activity-alias): Создайте псевдоним для динамической смены новогодней иконки приложения через PackageManager. Режим отображения "Картинка в картинке" (PiP): Включите поддержку Picture-in-Picture (android:supportsPictureInPicture="true") и настройте корректные флаги смены конфигураций экрана. Многооконный режим (Multi-Window): Ограничьте минимальные размеры плавающего окна приложения атрибутом . Изоляция в отдельном процессе: Настройте запуск фонового аудиосервиса в независимом системном процессе операционной системы с помощью атрибута android:process=":playback_process". Исключение из меню недавних приложений (Recents): Настройте атрибут android:excludeFromRecents="true" для экрана ввода мастер-пароля. Защита от скриншотов и превью: Объясните, какие настройки манифеста влияют на превью экрана в списке задач и как они соотносятся с программным флагом FLAG_SECURE. Настройки манифеста, влияющие на превью в Recents:

android:excludeFromRecents="true" — полностью убирает из списка.

android:noHistory="true" — экран не сохраняется в стеке.

Программный флаг WindowManager.LayoutParams.FLAG_SECURE блокирует скриншоты и превью. В манифесте прямого аналога нет — только через код.

Кастомный класс TestInstrumentationRunner: Задекларируйте тег для запуска кастомного раннера UI-тестов. Блок 2: Безопасность, шифрование и сетевой контур Блокировка инъекции динамического кода: Сконфигурируйте тег манифеста для защиты от динамической загрузки вредоносного байт-кода (android:isolatedProcess="true" для сервиса). Разрешение локального HTTP для разработки: Напишите XML-конфиг сетевой безопасности, разрешающий незашифрованный трафик исключительно для IP-адреса локального сервера 192.168.1.50 и блокирующий его для внешнего интернета.

192.168.1.50 Защита Content Provider от атак внедрения: Спроектируйте объявление провайдера с раздельными правами на чтение и запись (android:readPermission и android:writePermission). Декларация временных разрешений на URI: Настройте тег внутри безопасного провайдера данных. Запрет отладки приложения в продакшене: Убедитесь в отсутствии уязвимости с помощью директивы android:debuggable="false" с механизмом принудительной замены сборщиком. Защита BroadcastReceiver от поддельных широковещательных сообщений: Закройте неэкспортированный ресивер системным разрешением уровня signature. Разграничение доступа через системные роли: Ограничьте вызов Activity разрешением android.permission.BIND_ACCESSIBILITY_SERVICE. Политика обработки резервных копий (Backup Rules): Создайте файл @xml/backup_rules и привяжите его в манифесте через android:fullBackupContent и android:dataExtractionRules. Защита от Overlay-атак (Tapjacking): Сконфигурируйте фильтрацию входящих касаний для экрана подтверждения банковской транзакции. Аудит манифеста утилитой Androbugs: Выявите 3 критические уязвимости в представленном фрагменте манифеста с открытым exported="true" без разрешений.
Блок 3: Интент-фильтры, интеграция и Deep Links Интеграция с NFC-ридером (NFC Tag Dispatch): Напишите интент-фильтр для перехвата смарт-карты стандарта Mifare: android.nfc.action.TECH_DISCOVERED. Открытие геопозиции на внешней карте: Сконфигурируйте Activity, перехватывающую запросы по схеме geo:0,0?q=. Обработка вложений электронной почты: Настройте фильтр для открытия файлов расширения .docx и .xlsx с MIME-типом application/*. Интеграция с Google Assistant / App Actions: Задекларируйте файл шорткатов . Глубокая ссылка интернет-магазина (Deep Link): Задекларируйте фильтр, принимающий ссылку вида https://marketplace.com/catalog/shoes?brand=nike с верификацией домена. Перехват нажатия аппаратной кнопки гарнитуры: Настройте BroadcastReceiver для приема события android.intent.action.MEDIA_BUTTON. Обработка системного поиска: Зарегистрируйте компонент со специальным действием android.intent.action.SEARCH. Открытие экрана создания SMS: Напишите интент-фильтр со схемой smsto: для отправки сообщений. Авторизация через OAuth (Custom Tab Callback): Сконфигурируйте Activity для перехвата редиректа вида org.example.app://oauth-callback. Открытие файла конфигурации по кастомному расширению: Сделайте так, чтобы файлы .mycfg открывались в вашей программе по умолчанию. Блок 4: Сервисы, фоновые задачи и Android 14+ требования Foreground Service типа "Микрофон": Объявите сервис записи голосовых заметок с обязательным указанием android:foregroundServiceType="microphone" и соответствующим разрешением.
Foreground Service типа "Геолокация": Настройте сервис пешего курьера с типом location и правами фоновой геолокации.

Сервис загрузки тяжелых файлов: Задекларируйте Foreground Service типа dataSync с указанием таймаута выполнения.

Сервис стриминга видео на ТВ: Сконфигурируйте сервис с типом mediaProjection.

Планировщик WorkManager: Настройте системные компоненты библиотеки WorkManager через метаданные для отключения дефолтной авто-инициализации. Автозапуск сервиса после перезагрузки: Соберите правильную комбинацию: разрешение RECEIVE_BOOT_COMPLETED, регистрация ресивера и вызов фоновой службы.

Контроль энергосбережения (Doze Mode): Задекларируйте разрешение REQUEST_IGNORE_BATTERY_OPTIMIZATIONS и укажите в комментариях риски блокировки в Google Play. Служба специальных возможностей (Accessibility Service): Напишите блок объявления службы спец. возможностей с файлом метаданных accessibility_service_config. Служба синхронизации аккаунтов (SyncAdapter): Опишите компонент службы синхронизации с метаданными @xml/syncadapter. Служба обоев (Live Wallpaper): Зарегистрируйте WallpaperService с необходимым системным разрешением android.permission.BIND_WALLPAPER.

Блок 5: Аппаратные модули, экраны и адаптивность Поддержка складных смартфонов (Foldables): Объявите поддержку динамического изменения геометрии экрана и соотношений сторон через android:maxAspectRatio и android:minAspectRatio. Приложение для умных часов (Wear OS): Настройте манифест с тегом . Приложение для автомобильных медиасистем (Android Auto): Добавьте дескриптор метаданных com.google.android.gms.car.application с конфигурацией автомобильного интерфейса. Приложение для умного ТВ (Android TV): Настройте категорию LEANBACK_LAUNCHER и флаг отсутствия обязательного тачскрина (android.hardware.touchscreen = false).

Поддержка стилуса и планшетного ввода: Опишите требования к расширенному сенсорному экрану. Режим высокой плотности пикселей (Density Independence): Сконфигурируйте узел для запрета работы приложения на устаревших экранах низкой плотности. Высокая частота опроса сенсоров: Задекларируйте разрешение HIGH_SAMPLING_RATE_SENSORS для точного гироскопа в гоночной игре. Интеграция с фонариком устройства: Опишите признак вспышки камеры android.hardware.camera.flash как опциональный. Доступ к USB-аксессуарам (OTG): Настройте интент-фильтр и метаданные для автоматического запуска приложения при подключении внешнего USB-устройства (android.hardware.usb.action.USB_DEVICE_ATTACHED).
Комплексный production-манифест: Соберите итоговый манифест защищенного финтех-приложения со стартовым экраном, FileProvider, тремя опасными разрешениями, App Link и строгой политикой сетевой безопасности.

<!-- ============ РАЗРЕШЕНИЯ ============ -->
<uses-permission android:name="android.permission.INTERNET" />
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
<uses-permission android:name="android.permission.POST_NOTIFICATIONS" />
<uses-permission android:name="android.permission.USE_BIOMETRIC" />
<uses-permission android:name="android.permission.CAMERA" />
<uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" />
<uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION" />
<uses-permission
    android:name="android.permission.READ_EXTERNAL_STORAGE"
    android:maxSdkVersion="32" />
<uses-permission android:name="android.permission.READ_MEDIA_IMAGES" />

<!-- ============ АППАРАТНЫЕ ФИЧИ ============ -->
<uses-feature android:name="android.hardware.camera" android:required="false" />
<uses-feature android:name="android.hardware.fingerprint" android:required="false" />
<uses-feature android:name="android.hardware.location.gps" android:required="false" />

<!-- ============ ВИДИМОСТЬ ПАКЕТОВ ============ -->
<queries>
    <intent>
        <action android:name="android.intent.action.VIEW" />
        <data android:scheme="https" />
    </intent>
    <package android:name="ru.sberbankmobile" />
    <package android:name="com.google.android.apps.nbu.paisa.user" />
</queries>

<!-- ============ КАСТОМНОЕ РАЗРЕШЕНИЕ ============ -->
<permission
    android:name="com.university.fintech.permission.ACCESS_SECURE_API"
    android:protectionLevel="signature" />

<!-- ============ ПРИЛОЖЕНИЕ ============ -->
<application
    android:name=".FintechApplication"
    android:allowBackup="false"
    android:dataExtractionRules="@xml/data_extraction_rules"
    android:fullBackupContent="false"
    android:icon="@mipmap/ic_launcher"
    android:roundIcon="@mipmap/ic_launcher_round"
    android:label="@string/app_name"
    android:supportsRtl="true"
    android:theme="@style/Theme.Fintech"
    android:usesCleartextTraffic="false"
    android:networkSecurityConfig="@xml/network_security_config"
    android:enableOnBackInvokedCallback="true">

    <!-- Splash + Main -->
    <activity
        android:name=".ui.SplashActivity"
        android:exported="true"
        android:theme="@style/Theme.Fintech.Starting">
        <intent-filter>
            <action android:name="android.intent.action.MAIN" />
            <category android:name="android.intent.category.LAUNCHER" />
        </intent-filter>
    </activity>

    <!-- Экран транзакции с защитой от tapjacking -->
    <activity
        android:name=".payment.ConfirmTransactionActivity"
        android:exported="false"
        android:filterTouchesWhenObscured="true"
        android:excludeFromRecents="true" />

    <!-- App Link для платежей -->
    <activity
        android:name=".payment.PaymentDeepLinkActivity"
        android:exported="true"
        android:launchMode="singleTask">
        <intent-filter android:autoVerify="true">
            <action android:name="android.intent.action.VIEW" />
            <category android:name="android.intent.category.DEFAULT" />
            <category android:name="android.intent.category.BROWSABLE" />
            <data
                android:scheme="https"
                android:host="pay.university.ru"
                android:pathPrefix="/transfer/" />
        </intent-filter>
    </activity>

    <!-- OAuth callback -->
    <activity
        android:name=".auth.OAuthCallbackActivity"
        android:exported="true"
        android:launchMode="singleTask">
        <intent-filter>
            <action android:name="android.intent.action.VIEW" />
            <category android:name="android.intent.category.DEFAULT" />
            <category android:name="android.intent.category.BROWSABLE" />
            <data android:scheme="fintech" android:host="oauth" />
        </intent-filter>
    </activity>

    <!-- FileProvider для камеры (KYC) -->
    <provider
        android:name="androidx.core.content.FileProvider"
        android:authorities="${applicationId}.fileprovider"
        android:exported="false"
        android:grantUriPermissions="true">
        <meta-data
            android:name="android.support.FILE_PROVIDER_PATHS"
            android:resource="@xml/file_paths" />
    </provider>

    <!-- Secure ContentProvider -->
    <provider
        android:name=".data.SecureDataProvider"
        android:authorities="${applicationId}.secureprovider"
        android:exported="false"
        android:readPermission="com.university.fintech.permission.ACCESS_SECURE_API"
        android:writePermission="com.university.fintech.permission.ACCESS_SECURE_API" />

    <!-- Firebase / Crashlytics -->
    <meta-data
        android:name="firebase_analytics_collection_deactivated"
        android:value="false" />
    <meta-data
        android:name="com.google.android.geo.API_KEY"
        android:value="@string/google_maps_key" />

    <!-- LocaleConfig -->
    <meta-data
        android:name="android.content.res.LocaleConfig"
        android:resource="@xml/locales_config" />

</application>
