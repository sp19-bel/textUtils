# textUtils

A Django web application for analyzing and manipulating text. This project provides a simple interface to perform various text utilities such as counting characters, removing punctuation, and more.

## Features

- Analyze text for character count, word count, and more
- Remove punctuation from input text
- User-friendly web interface
- Easily extendable for new text utilities

## Getting Started

### Prerequisites

- Python 3.10+
- Django (recommended version: 4.x)

### Installation

1. **Clone the repository:**
   ```bash
   git clone https://github.com/sp19-bel/textUtils.git
   cd textUtils
   ```

2. **Create and activate a virtual environment (optional but recommended):**
   ```bash
   python3 -m venv venv
   source venv/bin/activate
   ```

3. **Install dependencies:**
   ```bash
   pip install django
   ```

4. **Apply migrations:**
   ```bash
   python manage.py migrate
   ```

5. **Run the development server:**
   ```bash
   python manage.py runserver
   ```

6. **Open your browser and visit:**
   ```
   http://127.0.0.1:8000/
   ```

## Project Structure

```
text_utils_tool/
├── db.sqlite3
├── manage.py
├── templates/
│   ├── analyze.html
│   ├── index.html
│   └── index2.html
└── textutils/
    ├── __init__.py
    ├── asgi.py
    ├── settings.py
    ├── urls.py
    ├── views.py
    └── wsgi.py
```

## Usage

- Enter your text in the provided form on the homepage.
- Select the desired text utility operation.
- Submit to view the results.

## Contributing

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/YourFeature`)
3. Commit your changes (`git commit -am 'Add new feature'`)
4. Push to the branch (`git push origin feature/YourFeature`)
5. Open a pull request

## License

This project is licensed under the MIT License.
