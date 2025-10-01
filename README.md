# 🍴 Flask Recipe Search App

A simple **Flask web application** to search and view recipes using the [Spoonacular API](https://spoonacular.com/food-api).  
Type a food name, and the app will fetch real recipes with details and ingredients.

---

## ✨ Features
- 🔍 Search recipes by food or ingredient  
- 📋 View recipe details and ingredients  
- ⚡ Built with Flask + Requests  
- 🌐 Uses Spoonacular API for real data  

---

## ⚙️ Setup Instructions

### 1. Clone this repository
```bash
git clone https://github.com/sudarshanpawar07/flask-recipe-app.git
cd flask-recipe-app
```

### 2. Create and activate virtual environment
```bash
python -m venv .venv
```

- **Windows (VS Code)** → `Ctrl + Shift + P` → *Python: Select Interpreter* → choose `.venv`  
- **Mac/Linux** →  
```bash
source .venv/bin/activate
```

### 3. Install requirements
```bash
pip install flask requests
```

### 4. Add your API key
- Get a free key from [Spoonacular](https://spoonacular.com/food-api).  
- Open `app.py` and replace:
```python
API_KEY = "your_api_key_here"
```

### 5. Run the app
```bash
python app.py
```

Go to 👉 [http://127.0.0.1:5000/](http://127.0.0.1:5000/) in your browser.  

---

## 📂 Project Structure
```
flask-recipe-app/
├── app.py              # Main Flask app
├── commands.txt        # Setup instructions
├── templates/          # HTML templates
│   ├── index.html
│   └── view_recipe.html
└── README.md           # Documentation
```
## 🤝 Contributing
Pull requests and suggestions are welcome!  

---

## 📜 License
This project is licensed under the MIT License.
