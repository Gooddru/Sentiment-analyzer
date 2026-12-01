# Анализатор тональности текста

Веб-приложение для определения тональности русского текста: позитивной, нейтральной или негативной.

Проект написан на Python и использует Streamlit для интерфейса и модель [`blanchefort/rubert-base-cased-sentiment`](https://huggingface.co/blanchefort/rubert-base-cased-sentiment) из Hugging Face Transformers.

## Возможности

- Анализ тональности русскоязычного текста.
- Отображение категории и уверенности модели.
- Простой веб-интерфейс без дополнительных настроек.
- Кэширование загруженной модели в памяти.

## Требования

- Python 3.10 или новее.
- pip.
- Доступ к интернету при первом запуске для загрузки модели Hugging Face.

## Быстрый запуск

1. Клонируйте репозиторий:

   ```bash
   git clone https://github.com/Gooddru/Sentiment-analyzer.git
   cd Sentiment-analyzer
   ```

2. Создайте и активируйте виртуальное окружение:

   ```bash
   python -m venv .venv
   source .venv/bin/activate
   ```

   Для Windows используйте:

   ```powershell
   .venv\Scripts\Activate.ps1
   ```

3. Установите зависимости:

   ```bash
   pip install -r requirements.txt
   ```

4. Запустите приложение:

   ```bash
   streamlit run SentimentAnalyzer.py
   ```

После запуска откройте адрес, который выведет Streamlit, обычно <http://localhost:8501>.

## Запуск через Docker

```bash
docker build -t sentiment-analyzer .
docker run --rm -p 8501:8501 sentiment-analyzer
```

Затем откройте <http://localhost:8501>.

## Использование

1. Введите текст в поле ввода.
2. Нажмите **Анализировать текст**.
3. Приложение покажет прогноз:
   - **Позитивный текст** — положительная тональность.
   - **Нейтральный текст** — нейтральная тональность.
   - **Негативный текст** — отрицательная тональность.
   - рядом выводится степень уверенности модели.

## Структура проекта

```text
Sentiment-analyzer/
├── SentimentAnalyzer.py  # Streamlit-приложение
├── requirements.txt      # Python-зависимости
├── Dockerfile            # Контейнерный образ приложения
└── README.md             # Документация проекта
```

## Зависимости

- Streamlit — веб-интерфейс.
- Transformers — загрузка и запуск модели Hugging Face.
- PyTorch — вычисления нейросети.

## Автор

[Gooddru](https://github.com/Gooddru)