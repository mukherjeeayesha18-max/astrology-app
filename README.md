# Astrology Prototype

20-day prototype: birth details -> chart generation -> RAG-grounded explanations with citations.

## Local Setup (Ubuntu / WSL)
1. Clone the repository and enter the folder:
   git clone https://github.com/mukherjeeayesa18-max/astrology-app.git
   cd astrology-app

2. Create and activate the virtual environment:
   python3.12 -m venv .venv
   source .venv/bin/activate

3. Install dependencies:
   pip install --upgrade pip
   pip install -r requirements.txt

4. Copy the example environment file:
   cp .env.example .env
