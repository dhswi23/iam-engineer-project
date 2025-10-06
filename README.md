# iam-engineer-project
Small AWS IAM toolkit for quick tasks.

## Tools
- `iam_list_users.py` – list all IAM users (paginated)
- `create_user.py` – create an IAM user (with optional tags and policy attach)
- `attach_policy.py` – attach a policy to an existing user

## Setup
```bash
python -m venv .venv
# PowerShell
& .\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
