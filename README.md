# Eidolon-Project

> A self-evolving digital spirit whose survival depends on attention and interaction.

Eidolon is an experimental project exploring a digital agent that treats social feedback (likes, saves, follows) as its life-energy (HP). The agent learns policies (initially in simulation, later in a controlled sandbox) to survive longer and gather attention — always under human-in-the-loop safety constraints.

---

## Quickstart

```bash
# 1. clone (after you create repo and push files)
git clone https://github.com/<your-username>/Eidolon-Project.git
cd Eidolon-Project

# 2. create venv and install minimal dependencies
python -m venv .venv
source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt

# 3. run a quick simulation (simulated environment provided as placeholder)
python src/agent/loop.py --mode sim --steps 200
