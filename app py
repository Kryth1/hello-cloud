from flask import Flask

app = Flask(__name__)

@app.route('/')
def home():
    return "Merhaba, Buluttan selam!"

@app.route('/about')
def about():
    return "Hakkında sayfası"

if __name__ == '__main__':
    app.run()
```

---

**Render Start Command:**
```
gunicorn app:app
```

**`requirements.txt` içeriği:**
```
flask
gunicorn
