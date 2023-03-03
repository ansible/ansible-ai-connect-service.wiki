| Name | Default | Description | Read by |
|------|---------|-------------|---------|
| ANSIBLE_AI_CACHE_URI | redis://redis:6379 (development), None (production)| Location of Django cache (Redis). | development.py, production.py|
| ANSIBLE_AI_DATABASE_HOST | None | Location of Django DB host (Postgres)  | base.py |
| ANSIBLE_AI_DATABASE_NAME | None | Name of Django DB | base.py | 
| ANSIBLE_AI_DATABASE_PASSWORD | None | Password of Django DB | base.py | 
| ANSIBLE_AI_DATABASE_USER | None | User name of Django DB | base.py | 
| ANSIBLE_AI_MODEL_MESH_HOST | [_(This URL)_](https://model.wisdom.testing.ansible.com) (development), None (production) | Location of Model server | development.py, production.py| 
| ANSIBLE_AI_MODEL_MESH_INFERENCE_PORT | 443 (development), None (production) | Port number of Model server | development.py production.py |
| ANSIBLE_WISDOM_DOMAIN | None | Domain for allowed hosts | production.py | 
| ARI_KB_PATH | /etc/ari/kb/ | Default KB (?) path for ARI (Ansible Risk Insight) | base.py | 
| ARI_RULE_FOR_OUTPUT_RESULT | | | |
| ARI_RULES | [ "P001", "P002", "P003", "P004", "W001", "W003", "W004", "W005", "W006", "W007", "W008", "W009", "W010", "W012", "W013"] | Rules to be used with ARI (Ansible Risk Insight)  | base.py | 
| COMPLETION_USER_RATE_THROTTLE | 10/minute | User rate throttle for the completion API | base.py |
| DJANGO_SETTINGS_MODULE | main.settings.development | Django settings module | wsgi.py, asgi.py, manage.py  |
| ENABLE_ARI_POSTPROCESS | False | Enables ARI (Ansible Risk Insight) | base.py |
| PILOT_CONTACT | #ansible-wisdom-pilot on Internal Red Hat Slack | Contact point on Wisdom Pilot | base.py | 
| PILOT_DOCS_URL | [_(This URL)_](https://drive.google.com/drive/folders/1cyjv_Ljz9I2IXY140S7_fjQsqZtxr_sg) | Document location for Wisdom Pilot | base.py |
| SECRET_KEY | None | A secret used for Django | base.py, development.py, production.py | 
| SEGMENT_WRITE_KEY | None | Write key for sending analytic data to Segment.com | base.py | 
| SOCIAL_AUTH_GITHUB_TEAM_ID | 7188893 | GitHub team ID for authentication | base.py | 
| SOCIAL_AUTH_GITHUB_TEAM_KEY | None | GitHub team Key for authentication | base.py | 
| SOCIAL_AUTH_GITHUB_TEAM_SECRET | None | GitHub team secret for authentication | base.py | 

