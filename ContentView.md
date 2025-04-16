# Класс ContentView - **ИНФОРМАЦИЯ УСТАРЕЛА**

Класс `ContentView` представляет собой главный экран браузера. Он отвечает за отображение веб-страницы через компонент `WebView`, обработку пользовательского ввода (URL или поисковый запрос) и управление историей посещений.

---

## 1. Свойства

| Свойство                | Тип                  | Описание                                                                 |
|-----------------------|---------------------|-------------------------------------------------------------------------|
| `currentURLString`    | `@State String`    | Текущий URL-адрес, который отображается в WebView.                       |
| `inputText`           | `@State String`    | Введенный пользователем текст (URL или поисковый запрос).                |
| `context`             | `@Environment`      | Контекст для работы с SwiftData (хранение данных).                      |
| `history`            | `[Website]`        | Массив объектов `Website`, представляющих историю посещений.            |

---

## 2. Инициализация свойств

```swift
@State private var currentURLString: String = DefaultsManager.shared.getValue(forKey: "standardWebSite")!
@State private var inputText: String = DefaultsManager.shared.getValue(forKey: "homeWebSite")!
```

- [[DefaultsManager]]: возвращает по запросу один из заранее хранящихся результатов

## 3. Основной интерфейс (body)
```swift
var body: some View {
    ZStack {
        WebView(currentURLString: $currentURLString, initialURL: URL(string: currentURLString)!, modelcontext: context)
    }
    .toolbar {
        // Кнопки для взаимодействия с браузером
    }
}
```

- `ZStack` : Главный контейнер, содержащий компонент [[WebView]] для отображения веб-страниц
- [[WebView]] : Компонент, который принимает текущий URL (`currentURLString`) и отображает соответствующую страницу.

## 4. Панель инструментов (Toolbar)

Панель инструментов содержит три кнопки:

### 4.1 История

```swift
ToolbarItem(placement: .bottomBar) {
    Button(action: {
        print("Длина истории: \(history.count)")
    }, label: {
        Image(systemName: "clock.fill")
    })
}
```
- Отображает количество записей в истории.
- Будет расширенна функциональность для открытия экрана с историей.

### 4.2 Домашняя страница

```swift
ToolbarItem(placement: .bottomBar) {
    Button(action: {
        currentURLString = DefaultsManager.shared.getValue(forKey: "homeWebSite")!
    }, label: {
        Image(systemName: "house.fill")
    })
}
```
- Возвращает пользователя на домашнюю страницу

### 4.3 Поисковая строка

```swift
ToolbarItem(placement: .bottomBar) {
    HStack {
        if currentURLString != DefaultsManager.shared.getValue(forKey: "homeWebSite")! {
            TextField(
                "Найдется все",
                text: $inputText
            )
            .disableAutocorrection(true)
            .onSubmit {
                loadRequest(from: inputText)
            }
            .onChange(of: currentURLString) { newValue in
                inputText = newValue
            }
            
            Spacer()
            
            if !inputText.isEmpty {
                Button(action: {
                    inputText = ""
                }) {
                    Image(systemName: "xmark.circle.fill")
                }
            }
            
            Spacer()
        }
    }
}
```

- Поле ввода для `URL` или поискового запроса.
- После завершение печатания текста вызывается метод `loadRequest`.

## 5. Методы

### 5.1 loadRequest

```swift
func loadRequest(from text: String) {
    guard let url = createValidURL(from: text) else {
        print("Неверный URL. Выполняем поиск...")
        performSearch(query: text)
        return
    }
    
    currentURLString = url.absoluteString
}
```

- Проверяет, является ли введенный текст корректным URL(Не работает корректно).
- Если URL некорректен, выполняется поиск через поисковую систему Яндекс

### 5.2 createValidURL

```swift
func createValidURL(from text: String) -> URL? {
    if let url = URL(string: text), ["http://www.", "https://www.", "https://", "http://"].contains(url.scheme?.lowercased() ?? "") {
        return url
    }
    return nil
}
```

- Проверяет, содержит ли введенный текст корректный протокол (http/https).
- Если протокол отсутствует, возвращает `nil`.

### 5.3 performSearch

```swift
func performSearch(query: String) {
    guard let searchURL = URL(string: "https://yandex.ru/search/?text=\(query.addingPercentEncoding(withAllowedCharacters: .urlQueryAllowed) ?? "")") else {
        print("Ошибка формирования URL для поиска")
        return
    }
    currentURLString = searchURL.absoluteString
}
```

- Формирует URL для поиска через Яндекс.
- Перенаправляет пользователя на страницу с результатами поиска.
