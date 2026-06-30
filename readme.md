🚀 Quick start
UV (recommended)
Every script has uv inline metadata, so no virtualenv juggling:
curl -LsSf https://astral.sh/uv/install.sh | sh
python -m venv venv
source venv/bin/activate
uv pip compile requirements/requirements.in --python venv/bin/python -o requirements/requirements.txt
pip install -r requirements/requirements.txt

Environment

# .env at the repo root

ANTHROPIC_API_KEY=sk-...
REPLICATE_API_TOKEN=... # optional, demo 04
MCP_AUTH_TOKEN=demo-secret # demo 03

# Activate the venv and register it as a kernel

source /Users/sadaphul/Adobe/code/research_agent/venv/bin/activate
pip install ipykernel
python -m ipykernel install --user --name=research_agent --display-name "Python (research_agent)"
