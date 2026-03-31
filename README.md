# 🤖 DevOps Chatbot

Un chatbot intelligent spécialisé en DevOps, développé avec Flask et l'API OpenAI.

## 📁 Structure du projet

```
chatbot-devops/
├── app.py                # Serveur Flask (backend)
├── templates/
│   └── index.html        # Interface utilisateur
├── static/
│   └── style.css         # Style de l'interface
├── .env                  # Clé API (ne pas partager)
├── requirements.txt      # Dépendances Python
└── README.md             # Documentation
```

## ⚙️ Installation

### 1. Cloner le projet
```bash
git clone <url-du-repo>
cd chatbot-devops
```

### 2. Créer un environnement virtuel
```bash
python -m venv venv
source venv/bin/activate        # Linux/Mac
venv\Scripts\activate           # Windows
```

### 3. Installer les dépendances
```bash
pip install -r requirements.txt
```

### 4. Configurer la clé API
Ouvre le fichier `.env` et remplace la valeur :
```
OPENAI_API_KEY=your_openai_api_key_here
```

### 5. Lancer l'application
```bash
python app.py
```

Ouvre ton navigateur sur : **http://localhost:5000**

## 🚀 Fonctionnalités

- 💬 Conversation avec GPT-3.5-turbo
- 🧠 Mémoire de la conversation (historique)
- 🔄 Bouton de réinitialisation
- 🎨 Interface sombre moderne
- ⌨️ Envoi avec la touche Entrée

## 🛠️ Technologies utilisées

- **Flask** — Framework web Python
- **OpenAI API** — Modèle GPT-3.5-turbo
- **python-dotenv** — Gestion des variables d'environnement
- **HTML/CSS/JS** — Interface frontend
