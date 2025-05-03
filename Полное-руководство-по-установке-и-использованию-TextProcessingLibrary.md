# Установка библиотеки
## Установка из ZIP-архива (для локального использования)
1. Скачайте библиотеку:
> * Перейдите на страницу релизов проекта на GitHub
> *  Скачайте архив TextProcessingLibrary.zip из последнего релиза

2. Распакуйте архив:
> * Распакуйте содержимое архива в удобную директорию, например: C:\Libraries\TextProcessingLibrary\

3. Добавьте ссылку в ваш проект:
> * Откройте свой проект в Visual Studio
> * В Solution Explorer кликните правой кнопкой на "Dependencies" → "Add Project Reference"
> * Выберите "Browse" и найдите файл TextProcessingLibrary.csproj из распакованной папки
> * Нажмите OK

# Использование библиотеки в новом проекте
1. Создаем новый проект в Visual Studio

2. Добавляем зависимости

3. Пример использования

```
 using System;
 using TextProcessingLibrary;
 class Program
 {
     static void Main(string[] args)
     {
         // 1. Создаем экземпляр процессора
         var textProcessor = new TextProcessor();
         
         // 2. Пример подсчета вхождений подстроки
         string sampleText = "Hello world hello! Welcome to the world of C#.";
         string searchWord = "world";
         
         int count = textProcessor.CountSubstringOccurrences(sampleText, searchWord);
         Console.WriteLine($"Слово '{searchWord}' встречается {count} раз(а)");
         
         // 3. Пример замены подстроки
         string original = "Hello World! Hello Universe!";
         string replaced = textProcessor.ReplaceSubstring(original, "hello", "Hi", ignoreCase: true);
         
         Console.WriteLine("Оригинал: " + original);
         Console.WriteLine("После замены: " + replaced);
         
        // 4. Обработка исключений
         try
        {
             textProcessor.ReplaceSubstring(null, "test", "new");
        }
         catch (ArgumentNullException ex)
         {
             Console.WriteLine($"Ошибка: {ex.Message}");
         }
    }
}
```

