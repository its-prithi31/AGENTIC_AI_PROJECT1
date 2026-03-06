

# 📚 Agentic AI Library Management System

An **AI-powered library system** to manage books, borrow/return, perform semantic searches, get recommendations, and ask an AI librarian.

---

## Features

* Add, view, delete books
* Borrow and return books
* Semantic search for books
* Book recommendations
* Ask questions to AI librarian
* Library analytics (total, available, borrowed)

---

## Installation

1. Clone the repo:

```bash
git clone https://github.com/your-username/agentic-library.git
cd agentic-library
```

2. Install dependencies:

```bash
pip install faiss-cpu numpy pandas tabulate sentence-transformers langchain langchain-google-genai
```

3. Set your Google API key:

```python
os.environ["GOOGLE_API_KEY"] = "YOUR_GOOGLE_API_KEY"
```

---

## Usage

Run the system:

```bash
python library_system.py
```

Commands:

```
add book, view books, search book, delete book,
borrow book, return book, recommend, stats,
ask librarian, exit
```

Example:

```
Ask Library Agent: add book
Title: Pride and Prejudice
Author: Jane Austen
Category: Classic
✅ Book Added
```

---

## How It Works

* Books stored in `library.json`
* Semantic search using FAISS and embeddings
* AI librarian powered by Google Generative AI
* Recommendations based on user interests

---

## File Structure

```
library_system.py   - Main script
library.json        - Book database
```

---

## License

MIT License


