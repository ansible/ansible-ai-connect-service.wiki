
### About this page
This page contains the list of **environment variables read by
Wisdom Service**. Note that these variables are also specified
in

- **Resources used in deployment**
    - [ansible-wisdom-ops/applications/wisdom-service/configmap.yaml](https://github.com/ansible/ansible-wisdom-ops/blob/main/applications/wisdom-service/configmap.yaml)
    - [ansible-wisdom-ops/applications/wisdom-service/secret.yaml](https://github.com/ansible/ansible-wisdom-ops/blob/main/applications/wisdom-service/secret.yaml)
    - For ENV vars coming from secrets, please refer to [secret structure](https://github.com/ansible/ansible-wisdom-ops/wiki/Secrets-structure-for-deployment)
- **Docker (Podman) Compose file**
    - [/main/tools/docker-compose/compose.yaml](https://github.com/ansible/ansible-wisdom-service/blob/main/tools/docker-compose/compose.yaml#L18-L30)

When you add/modify/delete any environment variables read by Wisdom Service, please consider to spend ten minutes to update
this page so that the information remains updated.


### Contents
- [Django-specific](#django-specific)
- [Model Server/Inference](#model-serverinference)
- [watsonx Code Assistant (WCA)](#watsonx-code-assistant-wca)
- [Attributions](#attributions)
- [Health Check](#health-check)
- [Authentication/Authorization](#authenticationauthorization)
- [Postprocessing/Ansible Risk Insight (ARI)](#postprocessing--ansible-risk-insight-ari)
- [Production Environment/Pilot-related/Deployment](#production-environmentpilot-relateddeployment)
- [API Rate Throttle, Analytics](#api-rate-throttle-analytics)
- [Documentation](#documentation)
- [Mock Model/Client](#mock-modelclient)


## Django-specific

| Name | Default | Description | Read by |
|------|---------|-------------|---------|
| ANSIBLE_AI_DATABASE_HOST | None | Location of Django DB host (Postgres)  | [base.py](https://github.com/ansible/ansible-wisdom-service/blob/main/ansible_wisdom/main/settings/base.py) |
| ANSIBLE_AI_DATABASE_NAME | None | Name of Django DB | [base.py](https://github.com/ansible/ansible-wisdom-service/blob/main/ansible_wisdom/main/settings/base.py) | 
| ANSIBLE_AI_DATABASE_PASSWORD | None | Password of Django DB | [base.py](https://github.com/ansible/ansible-wisdom-service/blob/main/ansible_wisdom/main/settings/base.py) | 
| ANSIBLE_AI_DATABASE_PORT | 5432 | Port of Django DB | [base.py](https://github.com/ansible/ansible-wisdom-service/blob/main/ansible_wisdom/main/settings/base.py) |
| ANSIBLE_AI_DATABASE_USER | None | User name of Django DB | [base.py](https://github.com/ansible/ansible-wisdom-service/blob/main/ansible_wisdom/main/settings/base.py) | 
| DJANGO_SETTINGS_MODULE | main.settings.development | Django settings module | [wsgi.py](https://github.com/ansible/ansible-wisdom-service/blob/main/ansible_wisdom/main/wsgi.py), [asgi.py](https://github.com/ansible/ansible-wisdom-service/blob/main/ansible_wisdom/main/asgi.py), [manage.py](https://github.com/ansible/ansible-wisdom-service/blob/main/ansible_wisdom/manage.py)  |
| SECRET_KEY | None | A secret used for Django | [base.py](https://github.com/ansible/ansible-wisdom-service/blob/main/ansible_wisdom/main/settings/base.py), [development.py](https://github.com/ansible/ansible-wisdom-service/blob/main/ansible_wisdom/main/settings/development.py), [production.py](https://github.com/ansible/ansible-wisdom-service/blob/main/ansible_wisdom/main/settings/production.py) | 
| ALLOWED_CIDR_NETS | 10.0.0.0/8 | Alloed CIDR (Classless Inter-Domain Routing) networks. (Used for allowing Prometheus to scrape metrics) | [base.py](https://github.com/ansible/ansible-wisdom-service/blob/main/ansible_wisdom/main/settings/base.py) |
| MULTI_TASK_MAX_REQUESTS |10| Specifies the maximum # of tasks that can be sent at one time for multi-task generation | [base.py](https://github.com/ansible/ansible-wisdom-service/blob/main/ansible_wisdom/main/settings/base.py) |
| DJANGO_LOG_LEVEL | WARNING | Defines the logging level used for the root logger | [base.py](https://github.com/ansible/ansible-wisdom-service/blob/main/ansible_wisdom/main/settings/base.py) | 
| LAUNCHDARKLY_SDK_KEY | None | SDK key for [LaunchDarkly](https://launchdarkly.com/) | [base.py](https://github.com/ansible/ansible-wisdom-service/blob/main/ansible_wisdom/main/settings/base.py)  |

## Model Server/Inference
| Name | Default | Description | Read by | PR Link |
|------|---------|-------------|---------|---------|
| ANSIBLE_AI_MODEL_MESH_API_TIMEOUT | None (=no timeout) | Inference API timeout in secs | [base.py](https://github.com/ansible/ansible-wisdom-service/blob/main/ansible_wisdom/main/settings/base.py) | |
| ANSIBLE_AI_MODEL_MESH_API_TYPE | http | Protocol used for AI Model backend ("http", "grpc", "mock" [=mock server backend], or "wca") | [development.py](https://github.com/ansible/ansible-wisdom-service/blob/main/ansible_wisdom/main/settings/development.py), [production.py](https://github.com/ansible/ansible-wisdom-service/blob/main/ansible_wisdom/main/settings/production.py) | |
| ANSIBLE_AI_MODEL_MESH_HOST | [_(This URL)_](https://model.wisdom.testing.ansible.com) (development), None (production) | Location of Model server | [development.py](https://github.com/ansible/ansible-wisdom-service/blob/main/ansible_wisdom/main/settings/development.py), [production.py](https://github.com/ansible/ansible-wisdom-service/blob/main/ansible_wisdom/main/settings/production.py)| |
| ANSIBLE_AI_MODEL_MESH_INFERENCE_PORT | 443 (development), None (production) | Port number of Model server | [development.py](https://github.com/ansible/ansible-wisdom-service/blob/main/ansible_wisdom/main/settings/development.py) [production.py](https://github.com/ansible/ansible-wisdom-service/blob/main/ansible_wisdom/main/settings/production.py) | |
| ANSIBLE_AI_MODEL_NAME | wisdom | AI model name | [base.py](https://github.com/ansible/ansible-wisdom-service/blob/main/ansible_wisdom/main/settings/base.py) | |
| ENABLE_ADDITIONAL_CONTEXT | False | Specify whether additional context (variable definitions) is added or not | [base.py](https://github.com/ansible/ansible-wisdom-service/blob/main/ansible_wisdom/main/settings/base.py) | [#646](https://github.com/ansible/ansible-wisdom-service/pull/646) |


## watsonx Code Assistant (WCA)

| Name | Default | Description | Read by | PR Link |
|------|---------|-------------|---------|---------|
| ANSIBLE_WCA_INFERENCE_URL | None | WCA inference API URL | [base.py](https://github.com/ansible/ansible-wisdom-service/blob/main/ansible_wisdom/main/settings/base.py) | |
| ANSIBLE_WCA_HEALTHCHECK_API_KEY | None | WCA API key for healthcheck (previously named as ANSIBLE_WCA_FREE_API_KEY)  | [base.py](https://github.com/ansible/ansible-wisdom-service/blob/main/ansible_wisdom/main/settings/base.py) | [#811](https://github.com/ansible/ansible-wisdom-service/pull/811) |
| ANSIBLE_WCA_HEALTHCHECK_MODEL_ID | None | WCA Model ID for healthcheck (previously named as ANSIBLE_WCA_FREE_MODEL_ID) | [base.py](https://github.com/ansible/ansible-wisdom-service/blob/main/ansible_wisdom/main/settings/base.py) | [#811](https://github.com/ansible/ansible-wisdom-service/pull/811) |
| ANSIBLE_WCA_RETRY_COUNT | 4 | Maximum retry count for WCA API calls | [base.py](https://github.com/ansible/ansible-wisdom-service/blob/main/ansible_wisdom/main/settings/base.py) | |
| WCA_SECRET_MANAGER_ACCESS_KEY | '' (empty string)  | Access key for WCA Secret Manager | [base.py](https://github.com/ansible/ansible-wisdom-service/blob/main/ansible_wisdom/main/settings/base.py) | |
| WCA_SECRET_MANAGER_SECRET_ACCESS_KEY | '' (empty string) | Secret Access key for WCA Secret Manager | [base.py](https://github.com/ansible/ansible-wisdom-service/blob/main/ansible_wisdom/main/settings/base.py) | |
| WCA_SECRET_MANAGER_KMS_KEY_ID | '' (empty string) | KMS key ID for WCA Secret Manager | [base.py](https://github.com/ansible/ansible-wisdom-service/blob/main/ansible_wisdom/main/settings/base.py) | |
| WCA_SECRET_MANAGER_PRIMARY_REGION | '' (empty string) | AWS primary region for WCA Secret Manager | [base.py](https://github.com/ansible/ansible-wisdom-service/blob/main/ansible_wisdom/main/settings/base.py) | |
| WCA_SECRET_MANAGER_REPLICA_REGIONS | '' (empty string)  | AWS replica regions for WCA Secret Manager | [base.py](https://github.com/ansible/ansible-wisdom-service/blob/main/ansible_wisdom/main/settings/base.py) | |
| WCA_CLIENT_BACKEND_TYPE | wcaclient (production), dummy (development) | WCA client backend type | [base.py](https://github.com/ansible/ansible-wisdom-service/blob/main/ansible_wisdom/main/settings/base.py)  [development.py](https://github.com/ansible/ansible-wisdom-service/blob/main/ansible_wisdom/main/settings/development.py) | [#720](https://github.com/ansible/ansible-wisdom-service/pull/720) | |
| WCA_SECRET_BACKEND_TYPE | aws_sm (production), dummy (development) | WCA secret backend type | [base.py](https://github.com/ansible/ansible-wisdom-service/blob/main/ansible_wisdom/main/settings/base.py)  [development.py](https://github.com/ansible/ansible-wisdom-service/blob/main/ansible_wisdom/main/settings/development.py) | [#720](https://github.com/ansible/ansible-wisdom-service/pull/720) |
| WCA_SECRET_DUMMY_SECRETS | '' (empty string) | WCA dummy secrets | [development.py](https://github.com/ansible/ansible-wisdom-service/blob/main/ansible_wisdom/main/settings/development.py) | [#720](https://github.com/ansible/ansible-wisdom-service/pull/720) |



## Attributions

| Name | Default | Description | Read by |
|------|---------|-------------|---------|
| ANSIBLE_AI_SEARCH_HOST | '' (empty string) | Elasticsearch hostname used for Attributions API | [base.py](https://github.com/ansible/ansible-wisdom-service/blob/main/ansible_wisdom/main/settings/base.py) | 
| ANSIBLE_AI_SEARCH_PORT | 443 | Elasticsearch port number used for Attributions API | [base.py](https://github.com/ansible/ansible-wisdom-service/blob/main/ansible_wisdom/main/settings/base.py) | 
| ANSIBLE_AI_SEARCH_KEY | None | Search key for Attributions API | [base.py](https://github.com/ansible/ansible-wisdom-service/blob/main/ansible_wisdom/main/settings/base.py) | 
| ANSIBLE_AI_SEARCH_SECRET | None | Search secret for Attributions API | [base.py](https://github.com/ansible/ansible-wisdom-service/blob/main/ansible_wisdom/main/settings/base.py) | 
| ANSIBLE_AI_SEARCH_REGION | None | Search region for Attributions API | [base.py](https://github.com/ansible/ansible-wisdom-service/blob/main/ansible_wisdom/main/settings/base.py) | 
| ANSIBLE_AI_SEARCH_INDEX | attribution | Search index for Attributions API | [base.py](https://github.com/ansible/ansible-wisdom-service/blob/main/ansible_wisdom/main/settings/base.py) | 
| ANSIBLE_AI_SEARCH_MODEL | all-MiniLM-L6-v2 | Search model for Attributions API | [base.py](https://github.com/ansible/ansible-wisdom-service/blob/main/ansible_wisdom/main/settings/base.py) | 
| ANSIBLE_AI_SEARCH_DIMENSION | 384 | Search dimension for Attributions API | [base.py](https://github.com/ansible/ansible-wisdom-service/blob/main/ansible_wisdom/main/settings/base.py) | 
| ANSIBLE_AI_SEARCH_METHOD | 'name:hnsw,space_type:innerproduct,engine:nmslib | Search methods for Attributions API | [base.py](https://github.com/ansible/ansible-wisdom-service/blob/main/ansible_wisdom/main/settings/base.py) | 

## Health Check
| Name | Default | Description | Read by | PR Link |
|------|---------|-------------|---------|---------|
| ANSIBLE_AI_MODEL_MESH_API_HEALTHCHECK_PROTOCOL | https | Protocol used for health check on model server (grpc) | [development.py](https://github.com/ansible/ansible-wisdom-service/blob/main/ansible_wisdom/main/settings/development.py), [production.py](https://github.com/ansible/ansible-wisdom-service/blob/main/ansible_wisdom/main/settings/production.py) | [#211](https://github.com/ansible/ansible-wisdom-service/pull/211) |
| ANSIBLE_AI_MODEL_MESH_API_HEALTHCHECK_PORT | 8443 | Port number used for health check on model server (grpc) | [development.py](https://github.com/ansible/ansible-wisdom-service/blob/main/ansible_wisdom/main/settings/development.py), [production.py](https://github.com/ansible/ansible-wisdom-service/blob/main/ansible_wisdom/main/settings/production.py) | [#211](https://github.com/ansible/ansible-wisdom-service/pull/211) |
| ENABLE_HEALTHCHECK_ATTRIBUTION | True | Enable health check for attribution | [base.py](https://github.com/ansible/ansible-wisdom-service/blob/main/ansible_wisdom/main/settings/base.py) | [#693](https://github.com/ansible/ansible-wisdom-service/pull/693) |
| ENABLE_HEALTHCHECK_AUTHORIZATION| True | Enable health check for authorization | [base.py](https://github.com/ansible/ansible-wisdom-service/blob/main/ansible_wisdom/main/settings/base.py) | [#693](https://github.com/ansible/ansible-wisdom-service/pull/693) |
| ENABLE_HEALTHCHECK_MODEL_MESH | True | Enable health check for model mesh | [base.py](https://github.com/ansible/ansible-wisdom-service/blob/main/ansible_wisdom/main/settings/base.py) | [#693](https://github.com/ansible/ansible-wisdom-service/pull/693) |
| ENABLE_HEALTHCHECK_SECRET_MANAGER | True | Enable health check for secret manager | [base.py](https://github.com/ansible/ansible-wisdom-service/blob/main/ansible_wisdom/main/settings/base.py) | [#693](https://github.com/ansible/ansible-wisdom-service/pull/693) |
| ENABLE_HEALTHCHECK_WCA | True | Enable health check for WCA | [base.py](https://github.com/ansible/ansible-wisdom-service/blob/main/ansible_wisdom/main/settings/base.py) | [#693](https://github.com/ansible/ansible-wisdom-service/pull/693) |


## Authentication/Authorization
| Name | Default | Description | Read by | PR Link |
|------|---------|-------------|---------|---------|
| SOCIAL_AUTH_GITHUB_TEAM_ID | 7188893 | GitHub team ID for authentication | [base.py](https://github.com/ansible/ansible-wisdom-service/blob/main/ansible_wisdom/main/settings/base.py) |  |
| SOCIAL_AUTH_GITHUB_TEAM_KEY | None | GitHub team Key for authentication | [base.py](https://github.com/ansible/ansible-wisdom-service/blob/main/ansible_wisdom/main/settings/base.py) |  |
| SOCIAL_AUTH_GITHUB_TEAM_SECRET | None | GitHub team secret for authentication | [base.py](https://github.com/ansible/ansible-wisdom-service/blob/main/ansible_wisdom/main/settings/base.py) |  |
| SOCIAL_AUTH_GITHUB_KEY | None |GitHub Key for authentication | [base.py](https://github.com/ansible/ansible-wisdom-service/blob/main/ansible_wisdom/main/settings/base.py) | |
| SOCIAL_AUTH_GITHUB_SECRET | None | GitHub secret for authentication | [base.py](https://github.com/ansible/ansible-wisdom-service/blob/main/ansible_wisdom/main/settings/base.py) | |
| SOCIAL_AUTH_OIDC_OIDC_ENDPOINT | None | OpenID Connect Endpoint (for Red Hat SSO) | [base.py](https://github.com/ansible/ansible-wisdom-service/blob/main/ansible_wisdom/main/settings/base.py) | |
| SOCIAL_AUTH_OIDC_KEY | None | OpenID Connect key | [base.py](https://github.com/ansible/ansible-wisdom-service/blob/main/ansible_wisdom/main/settings/base.py) | |
| SOCIAL_AUTH_OIDC_SECRET | None | OpenID Connect secret | [base.py](https://github.com/ansible/ansible-wisdom-service/blob/main/ansible_wisdom/main/settings/base.py) | |
| AUTHZ_BACKEND_TYPE | None | Backend type for authorization (authz) One of "ams", "ciam", "mock_true", "mock_false" or "dummy" | [base.py](https://github.com/ansible/ansible-wisdom-service/blob/main/ansible_wisdom/main/settings/base.py) [development.py](https://github.com/ansible/ansible-wisdom-service/blob/main/ansible_wisdom/main/settings/development.py) | |
| AUTHZ_SSO_CLIENT_ID | None | Client ID for authz |  [base.py](https://github.com/ansible/ansible-wisdom-service/blob/main/ansible_wisdom/main/settings/base.py) | |
| AUTHZ_SSO_CLIENT_SECRET | None | Client secret for authz |  [base.py](https://github.com/ansible/ansible-wisdom-service/blob/main/ansible_wisdom/main/settings/base.py) | |
| AUTHZ_SSO_SERVER | None | SSO server address for authz |  [base.py](https://github.com/ansible/ansible-wisdom-service/blob/main/ansible_wisdom/main/settings/base.py) | |
| AUTHZ_API_SERVER | None | API server address for authz |  [base.py](https://github.com/ansible/ansible-wisdom-service/blob/main/ansible_wisdom/main/settings/base.py) | |
| AMS_ORG_CACHE_TIMEOUT_SEC | 60 * 60 * 24 | Timeout value for AMS org cache in seconds |  [base.py](https://github.com/ansible/ansible-wisdom-service/blob/main/ansible_wisdom/main/settings/base.py) | [#755](https://github.com/ansible/ansible-wisdom-service/pull/755) |

## Postprocessing / [Ansible Risk Insight](https://github.com/ansible/ansible-risk-insight) (ARI)
| Name | Default | Description | Read by |
|------|---------|-------------|---------|
| ARI_KB_PATH | /etc/ari/kb/ | Default KB (?) path for ARI | [base.py](https://github.com/ansible/ansible-wisdom-service/blob/main/ansible_wisdom/main/settings/base.py) | 
| ARI_RULE_FOR_OUTPUT_RESULT | W007 | ARI rule for output result |  [base.py](https://github.com/ansible/ansible-wisdom-service/blob/main/ansible_wisdom/main/settings/base.py) |
| ARI_RULES | [ P001, P002, P003, P004, W001, W003, W004, W005, W006, W007, W008, W009, W010, W012, W013] | Rules to be used with ARI  | [base.py](https://github.com/ansible/ansible-wisdom-service/blob/main/ansible_wisdom/main/settings/base.py) | 
| ENABLE_ARI_POSTPROCESS | False | Enables ARI  | [base.py](https://github.com/ansible/ansible-wisdom-service/blob/main/ansible_wisdom/main/settings/base.py) |
| ENABLE_ANSIBLE_LINT_POSTPROCESS | False | Enables ansible-lint postprocess | [base.py](https://github.com/ansible/ansible-wisdom-service/blob/main/ansible_wisdom/main/settings/base.py) | 

## Production Environment/Pilot-related/Deployment
| Name | Default | Description | Read by | PR Link |
|------|---------|-------------|---------|---------|
| ANSIBLE_WISDOM_DOMAIN | None | Domain for allowed hosts | [production.py](https://github.com/ansible/ansible-wisdom-service/blob/main/ansible_wisdom/main/settings/production.py) | |
| SIGNUP_URL | [_(This URL)_](https://www.redhat.com/en/engage/project-wisdom) | Sign-up page for Wisdom Pilot | [base.py](https://github.com/ansible/ansible-wisdom-service/blob/main/ansible_wisdom/main/settings/base.py) | |
| TERMS_NOT_APPLICABLE | false | Allow terms bypass for local users | [base.py](https://github.com/ansible/ansible-wisdom-service/blob/main/ansible_wisdom/main/settings/base.py) | [#780](https://github.com/ansible/ansible-wisdom-service/pull/780) |
| DEPLOYMENT_MODE | "saas" | Specifies the deployment mode ("saas" or "upstream") | [base.py](https://github.com/ansible/ansible-wisdom-service/blob/main/ansible_wisdom/main/settings/base.py) | [#801](https://github.com/ansible/ansible-wisdom-service/pull/801) |

<!---
| PILOT_CONTACT | #ansible-wisdom-pilot on Internal Red Hat Slack | Contact point on Wisdom Pilot | [base.py](https://github.com/ansible/ansible-wisdom-service/blob/main/ansible_wisdom/main/settings/base.py) | 
| PILOT_DOCS_URL | [_(This URL)_](https://drive.google.com/drive/folders/1cyjv_Ljz9I2IXY140S7_fjQsqZtxr_sg) | Document location for Wisdom Pilot | [base.py](https://github.com/ansible/ansible-wisdom-service/blob/main/ansible_wisdom/main/settings/base.py) |
-->

## API Rate Throttle, Analytics
| Name | Default | Description | Read by | PR Link |
|------|---------|-------------|---------|---------|
| COMPLETION_USER_RATE_THROTTLE | 10/minute | User rate throttle for the completion API | [base.py](https://github.com/ansible/ansible-wisdom-service/blob/main/ansible_wisdom/main/settings/base.py) | |
| SEGMENT_WRITE_KEY | None | Write key for sending analytic data to Segment.com | [base.py](https://github.com/ansible/ansible-wisdom-service/blob/main/ansible_wisdom/main/settings/base.py) | |
| SEGMENT_ANALYTICS_WRITE_KEY | None | Write key for sending analytic data to Segment.com for analytics telemetry | [base.py](https://github.com/ansible/ansible-wisdom-service/blob/main/ansible_wisdom/main/settings/base.py) | [#741](https://github.com/ansible/ansible-wisdom-service/pull/741) |
| ME_USER_CACHE_TIMEOUT_SEC | 30 | Timeout value for the /me API in seconds | [base.py](https://github.com/ansible/ansible-wisdom-service/blob/main/ansible_wisdom/main/settings/base.py)  | [#751](https://github.com/ansible/ansible-wisdom-service/pull/751) |
| ME_USER_RATE_THROTTLE | 50/minute | Rate throttle for the /me API | [base.py](https://github.com/ansible/ansible-wisdom-service/blob/main/ansible_wisdom/main/settings/base.py)  | [#751](https://github.com/ansible/ansible-wisdom-service/pull/751) |


## Documentation
| Name | Default | Description | Read by | PR Link |
|------|---------|-------------|---------|---------|
| DOCUMENTATION_URL | https://docs.ai.ansible.redhat.com  | Documentation URL  | [base.py](https://github.com/ansible/ansible-wisdom-service/blob/main/ansible_wisdom/main/settings/base.py) | [#660](https://github.com/ansible/ansible-wisdom-service/pull/660) |
| COMMERCIAL_DOCUMENTATION_URL | https://www.redhat.com/en/engage/ansible-lightspeed  | Commercial Documentation URL  | [base.py](https://github.com/ansible/ansible-wisdom-service/blob/main/ansible_wisdom/main/settings/base.py) | [#660](https://github.com/ansible/ansible-wisdom-service/pull/660) |


## Mock Model/Client
| Name | Default | Description | Read by | PR Link |
|------|---------|-------------|---------|---------|
| MOCK_MODEL_RESPONSE_BODY | '{"predictions":["  ansible.builtin.apt:\\n    name: nginx\\nupdate_cache: true\\n    state: present\\n"]}'  | Response body returned by the mock model  | [base.py](https://github.com/ansible/ansible-wisdom-service/blob/main/ansible_wisdom/main/settings/base.py) | |
| MOCK_MODEL_RESPONSE_MAX_LATENCY_MSEC | 3000 | Latency used by the mock client  | [base.py](https://github.com/ansible/ansible-wisdom-service/blob/main/ansible_wisdom/main/settings/base.py) | |
| MOCK_MODEL_RESPONSE_LATENCY_USE_JITTER | False | Whether jitter is used in latency by the mock client  | [base.py](https://github.com/ansible/ansible-wisdom-service/blob/main/ansible_wisdom/main/settings/base.py) | |
| AUTHZ_DUMMY_USERS_WITH_SEAT | '' (empty string) | Dummy users with seat |  [development.py](https://github.com/ansible/ansible-wisdom-service/blob/main/ansible_wisdom/main/settings/development.py) | [#720](https://github.com/ansible/ansible-wisdom-service/pull/720) [#734](https://github.com/ansible/ansible-wisdom-service/pull/734) |
| AUTHZ_DUMMY_RH_ORG_ADMINS | '' (empty string) | Dummy Red Hat org admins |  [development.py](https://github.com/ansible/ansible-wisdom-service/blob/main/ansible_wisdom/main/settings/development.py) | [#720](https://github.com/ansible/ansible-wisdom-service/pull/720)  [#734](https://github.com/ansible/ansible-wisdom-service/pull/734) |
| AUTHZ_DUMMY_ORGS_WITH_SUBSCRIPTION | '' (empty string) | Dummy orgs with subscription |  [development.py](https://github.com/ansible/ansible-wisdom-service/blob/main/ansible_wisdom/main/settings/development.py) | [#720](https://github.com/ansible/ansible-wisdom-service/pull/720) [#734](https://github.com/ansible/ansible-wisdom-service/pull/734)  |
 