### 1️⃣ Clone the repository
```bash
git clone https://github.com/your-username/data-science-research-tool.git
cd data-science-research-tool
```

### 2️⃣ Create a virtual environment (optional but recommended)
```bash
python -m venv venv
source venv/bin/activate   # On macOS/Linux
venv\Scripts\activate      # On Windows
```
### 3️⃣ Install dependencies
```bash
pip install -r requirements.txt
```
### 4️⃣ Add your OpenAI API key
Create a .env file in the project root and add:
```bash
OPENAI_API_KEY=sk-your_api_key_here
```

### 5️⃣ Run the app
```bash
streamlit run app.py
```
Visit the link shown in your terminal (usually http://localhost:8501).