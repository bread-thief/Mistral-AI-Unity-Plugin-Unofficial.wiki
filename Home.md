    <section style="font-family: Arial, sans-serif; background-color: #f4f4f4; padding: 20px; border-radius: 8px; max-width: 1000px; margin: auto;">
    <h1 style="text-align: center; color: #333;">Документация по классам API</h1>
    
    <!-- Вступление -->
    <div style="margin-bottom: 30px;">
        <p style="font-family: Arial, sans-serif; font-size: 16px; line-height: 1.5;">
        В данной документации представлены описания классов, используемых для взаимодействия с API и AI-системой. 
        Ниже вы найдете меню ориентирования слева для быстрого доступа к разделам, а также подробное описание каждого класса, его переменных, методов и возможностей.
        </p>
    </div>
    
    <!-- Меню навигации слева -->
    <div style="display: flex;">
        <nav style="width: 220px; margin-right: 30px;">
        <h2 style="color: #4A90E2; font-family: Arial, sans-serif;">Меню ориентирования</h2>
        <ul style="list-style-type: none; padding: 0;">
            <li style="margin-bottom: 10px;">
            <a href="#data" style="text-decoration: none; color: #50E3C2; font-weight: bold;">Класс Data</a>
            </li>
            <li style="margin-bottom: 10px;">
            <a href="#mistral-ai-chat" style="text-decoration: none; color: #50E3C2; font-weight: bold;">Класс MistralAIChat</a>
            </li>
        </ul>
        </nav>
        
        <!-- Основное содержание -->
        <div style="flex: 1;">
        
        <!-- Раздел Data -->
        <section id="data" style="background-color: #ffffff; padding: 20px; border-radius: 8px; margin-bottom: 40px;">
            <h2 style="color: #4A90E2; font-family: Arial, sans-serif;">Класс <code>Data</code></h2>
            <h3 style="color: #50E3C2;">Введение</h3>
            <p style="font-family: Arial, sans-serif; line-height: 1.5;">
            Класс <code>Data</code> служит для получения и управления настройками API, такими как ключи, URL и тип модели. Он облегчает интеграцию и настройку взаимодействия с сервером.
            </p>
            <h3 style="color: #50E3C2;">Методы</h3>
            <ul style="font-family: Arial, sans-serif; list-style-type: square; padding-left: 20px;">
            <li><strong>GetApiKey()</strong> — возвращает API-ключ из настроек.</li>
            <li><strong>GetApiUrl()</strong> — возвращает URL API из настроек.</li>
            <li><strong>GetModelType()</strong> — возвращает выбранный тип модели из настроек.</li>
            </ul>
        </section>
        
        <!-- Раздел MistralAIChat -->
        <section id="mistral-ai-chat" style="background-color: #ffffff; padding: 20px; border-radius: 8px; margin-bottom: 40px;">
            <h2 style="color: #4A90E2; font-family: Arial, sans-serif;">Класс <code>MistralAIChat</code></h2>
            <h3 style="color: #50E3C2;">Введение</h3>
            <p style="font-family: Arial, sans-serif; line-height: 1.5;">
            Класс <code>MistralAIChat</code> реализует взаимодействие с AI, управление историей сообщений и отправку запросов. Он обеспечивает эффективное и удобное общение с моделью.
            </p>
            
            <h3 style="color: #50E3C2;">Переменные</h3>
            <ul style="font-family: Arial, sans-serif; list-style-type: square; padding-left: 20px;">
            <li><strong>history</strong> — список сообщений истории диалога, хранящий все предыдущие взаимодействия.</li>
            <li><strong>currentResponse</strong> — текущий ответ AI, полученный после последнего запроса.</li>
            <li><strong>messageTimestamps</strong> — список временных меток сообщений для отслеживания времени и порядка.</li>
            <li><strong>hasResponded</strong> — флаг, указывающий, ответил ли AI на последний запрос.</li>
            </ul>
            
            <h3 style="color: #50E3C2;">Методы</h3>
            <ul style="font-family: Arial, sans-serif; list-style-type: square; padding-left: 20px;">
            <li><strong>GetHasResponded()</strong> — возвращает true, если AI ответил на последний запрос.</li>
            <li><strong>ReplyToLastMessage(MonoBehaviour)</strong> — отправляет запрос на основе последнего сообщения пользователя и обрабатывает ответ.</li>
            <li><strong>GetHistory()</strong> — возвращает всю историю диалога в виде строки для отображения или анализа.</li>
            <li><strong>ClearHistory()</strong> — очищает историю сообщений.</li>
            <li><strong>GetHistoryCount()</strong> — возвращает число сообщений в истории.</li>
            <li><strong>GetMessageAt(int)</strong> — извлекает сообщение по индексу.</li>
            <li><strong>GetCurrentResponse()</strong> — возвращает последний ответ AI.</li>
            <li><strong>SaveHistoryToFile(string)</strong> — сохраняет историю в JSON-файл.</li>
            <li><strong>LoadHistoryFromFile(string)</strong> — загружает историю из JSON-файла.</li>
            <li><strong>GetMessageCountByRole()</strong> — подсчитывает сообщения по ролям.</li>
            <li><strong>SearchMessages(string)</strong> — ищет сообщения по ключевому слову.</li>
            <li><strong>EditMessage(int, string)</strong> — редактирует сообщение по индексу.</li>
            </ul>
            
            <h3 style="color: #50E3C2;">Отправка запросов</h3>
            <p style="font-family: Arial, sans-serif; line-height: 1.5;">
            Взаимодействие с API реализовано через корутины для асинхронной работы:
            </p>
            <ul style="font-family: Arial, sans-serif; list-style-type: square; padding-left: 20px;">
            <li><strong>SendRequest(string, MonoBehaviour)</strong> — отправка с настройками по умолчанию.</li>
            <li><strong>SendRequest(string, MonoBehaviour, string)</strong> — с указанием API-ключ.</li>
            <li><strong>SendRequest(string, MonoBehaviour, string, ModelType)</strong> — с указанием типа модели.</li>
            </ul>
            <p style="font-family: Arial, sans-serif; line-height: 1.5;">
            Внутренний метод <code>SendRequestEnumerator</code> формирует и отправляет запрос, обрабатывая ответ.
            </p>
        </section>
        
        </div>
    </div>
    </section>