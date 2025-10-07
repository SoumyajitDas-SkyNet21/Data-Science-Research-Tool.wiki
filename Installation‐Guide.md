# ⚙️ Installation Guide

Follow these steps to install and run the Data Science Research Tool locally.

---

## 1️⃣ Clone the Repository
```bash
git clone https://github.com/your-username/data-science-research-tool.git
cd data-science-research-tool
2️⃣ Create a Virtual Environment (Recommended)
python -m venv venv
source venv/bin/activate   # macOS/Linux
venv\Scripts\activate      # Windows

3️⃣ Install Dependencies
pip install -r requirements.txt

4️⃣ Add Your OpenAI API Key

Create a .env file in your project folder and add:

OPENAI_API_KEY=sk-your_api_key_here

5️⃣ Run the App
streamlit run app.py


The app will launch in your browser (usually at http://localhost:8501).