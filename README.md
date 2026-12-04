***COMMANDS***
mkdir search
cd search
python3 -m venv venv
source venv/bin/activate
pip install google-adk
adk create research_agent
1
1
adk run research_agent
adk web --port 8080 --allow_origins="regex:.*"