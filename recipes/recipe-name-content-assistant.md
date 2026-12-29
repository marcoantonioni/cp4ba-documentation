# Recipe: Authoring BAW with Content Assistant (CACMS + Content Cortex AI Services)

**Created:** 2026-12-26T08:42:07Z  
**Template:** `cp4ba-installations/templates26/cp4ba-cr-ref-authoring-baw-cacms.yaml`  
**Config file:** `cp4ba-installations/configs26/env1-authoring-baw-cacms.properties` (`CP4BA_INST_CR_TEMPLATE="templates26/cp4ba-cr-ref-authoring-baw-cacms.yaml"`)  
**Add-on installer:** `cp4ba-content-assistant/scripts/cp4ba-content-assistant.sh`  
**Knowledge base:** [`knowledge-bases/knowledge-content-assistant.md`](../knowledge-bases/knowledge-content-assistant.md)  
**Detailed installation steps:** [`recipes/content-assistant-installation-steps.md`](content-assistant-installation-steps.md)

> Warning convention: `--THIS SECTION MUST BE UPDATED--` marks every point that could not be confirmed from the analysed files.

---

## 1. Description

The recipe deploys a **single-namespace BAW Authoring sandbox** (Case + BPM authoring, Business Automation Studio, Content Platform Engine, Content Navigator, GraphQL, CPFS) and then enriches the Content Cortex object stores with **GenAI content services**:

- **IBM Content Assistant Client Managed Software (CACMS)** – `CASCluster` `casdeploy`, vector indexing and summarization;
- **Content Cortex AI Services (CCXAIServices)** – reasoning service and core MCP server;
- **custom OpenSearch cluster** `my-opensearch` used as vector database;
- **watsonx.ai (SaaS)** as LLM / text-extraction provider.

Two ways to obtain the environment:

| Scenario | How |
|---|---|
| New environment (CP4BA + Content Assistant) | one-shot installation with the properties file (see §5.1) |
| Existing CP4BA environment, add Content Assistant only | `cp4ba-content-assistant.sh -c <properties> -k install` (see §5.2) |

---

## 2. CP4BA capabilities used

| Capability | Used | Where configured |
|---|---|---|
| Cloud Pak Foundational Services (IAM, Zen, License Service) | ✅ | `shared_configuration`, `ldap_configuration` |
| IBM Business Automation Workflow – Authoring (BPM + Case) | ✅ | `sc_optional_components: baw_authoring`, `workflow_authoring_configuration` |
| IBM Business Automation Studio (BAS) | ✅ | `bas`, `bastudio_configuration` |
| Workflow / Workplace AI assistants | ✅ (activated only when `CP4BA_INST_GENAI_ENABLED=true`) | `workflow_assistant`, `workplace_assistant`, `workflow_assistant_configuration` |
| Workflow runtime MCP server | ✅ | `workflow_runtime_mcp_server` optional component |
| IBM Content Cortex – Content Platform Engine | ✅ | `ecm_configuration.cpe`, `initialize_configuration` |
| IBM Content Cortex – GraphQL | ✅ | `ecm_configuration.graphql` |
| IBM Content Navigator | ✅ | `navigator_configuration`, `ic_icn_init_info` |
| BAML (workforce insights, task prioritization) | ✅ | `baml_configuration` |
| **Content Assistant (CACMS)** | ✅ | `CASCluster` created by the script |
| **Content Cortex AI Services** | ✅ | `CCXAIServices` created by the script |
| OpenSearch (custom cluster, vector DB) | ✅ | installer + `CP4BA_INST_OPENSEARCH_CUSTOM_*` |
| Business Automation Insights (BAI) | ❌ | `CP4BA_INST_BAI_ENABLE=false` |
| Process Federation Server / Kafka / ADS / ODM / App Engine / CMIS | ❌ | not in optional components (see §6 for CMIS) |
| Default OpenSearch component `opensearch` | ❌ (intentionally) | omitted so that only `my-opensearch` exists |

Deployment patterns: `foundation,workflow`.  
Optional components: `baw_authoring,bas,workflow_assistant,workplace_assistant,workflow_runtime_mcp_server`.

---

## 3. How the capabilities are configured

### 3.1 Namespace, isolation, sizing

| Item | Value |
|---|---|
| Namespace | `cp4ba-baw-cacms-auth-sandbox` (`cp4ba-${CP4BA_INST_ENV}`, environment override allowed) |
| Operator / catalog placement | same namespace (`CP4BA_AUTO_PRIVATE_CATALOG=Yes`, `CP4BA_AUTO_SEPARATE_OPERATOR=No`, `CP4BA_AUTO_ALL_NAMESPACES=No`) |
| CR | `ICP4ACluster` `icp4adeploy`, `appVersion` `${CP4BA_BASE_VER}` (`26.0.0` default) |
| Platform / type / size | `OCP` / `Production` / `small` |
| Licensing | `production` for CP4BA, FNCM and BAW |
| Storage | file `ocs-external-storagecluster-cephfs`, block `ocs-external-storagecluster-ceph-rbd` |
| Network policies | `sc_generate_sample_network_policies: true` in CP4BA CR; `CP4BA_INST_NP_DEPLOY=false` |

### 3.2 Foundation / identity

- OpenLDAP pod in the same namespace (`CP4BA_INST_LDAP=true`), `Custom` LDAP type, SCIM mapping for IAM, no SSL.
- Users onboarded to IAM (`CP4BA_INST_IAM=true`); IAM admin `cpadmin`, Pak admin `cp4admin` / group `AdminsGroup`.
- Zen console route `cpd-<ns>.apps.<domain>`; ZenService certificate configuration enabled (`CP4BA_INST_ZS_CONFIGURE=true`).

### 3.3 Database (PostgreSQL, SSL only)

Local PostgreSQL pod `my-postgres-1-for-cp4ba-ssl` (OSS image `postgres:18.4`, EDB disabled), DB prefix `baw_cacms_auth_sandbox`:
`_gcd`, `_icn`, `_bawdocs`, `_bawdos`, `_bawtos`, `_os1`, `_os2`, `_baw_1` (BAW/BAS), `_appdb` (playback server).
`--THIS SECTION MUST BE UPDATED--` the template sets `dc_ssl_enabled: false` although `CP4BA_INST_DB_ONLY_SSL=true`.

### 3.4 Content Cortex (FNCM)

- Domain `P8DOMAIN`; object stores `BAWINS1DOCS`, `BAWINS1DOS`, `BAWINS1TOS` (workflow region `TOSRegion1`, connection point `pe_conn_tos1`), `MYOS1`, `MYOS2`.
- GenAI add-ons `{CE2600AD-…0023}` Gen AI, `…0024` Enhanced Extraction, `…0025` Watson Enhanced Extraction, `…0026` PDF Forms Enhanced Extraction on DOS, TOS, MYOS1, MYOS2.
- Persistent Text Extract add-on `{CE560ADD-…0022}` on TOS, MYOS1, MYOS2.
- Navigator: repositories `myrepoos1`/`myrepoos2`, desktops `mydeskos1`/`mydeskos2`.
- GraphQL enabled (`enable_graph_iql: true`).
- CPE storage as dynamic PVCs (`cpe-cfgstore`, `cpe-logstore`, `cpe-filestore`, `cpe-textextstore`, …).

### 3.5 BAW Authoring and BAS

- Content integration on `BAWINS1DOCS`, Case DOS `BAWINS1DOS`, TOS list with `BAWINS1TOS` (default target environment `dev_env_connection_definition`), federation `case_manager` → `BAWINS1TOS`.
- Task prioritization toggle on, BAML retrain schedule `*/30 * * * *`.
- CSP extended with `*.watson.appdomain.cloud` for watsonx.
- Custom XML secrets `my-liberty-custom-xml-secret`, `my-lombardi-custom-xml-secret`.
- BAS limits 5000m CPU / 5120Mi, pools 10–100.
- GenAI assistants flags follow `CP4BA_INST_GENAI_ENABLED`.

### 3.6 OpenSearch vector database

Custom cluster `my-opensearch` (channel `v1.1`), TLS secret `my-opensearch-tls-secret-route` (cert-manager, 87600h), password `CP4BA_INST_OPENSEARCH_CUSTOM_CLUSTER_ADMIN_PASSWORD`.
`--THIS SECTION MUST BE UPDATED--` the creation of this cluster is not performed by `cp4ba-content-assistant.sh` (the script only waits for it).

### 3.7 Content Assistant – `CASCluster` `casdeploy`

| Setting | Value |
|---|---|
| `appVersion` / release | `1.0.0` / `1.0.5` |
| License type | `cp4ba` |
| Profile size | `small` |
| Root CA secret | `icp4a-root-ca` |
| Storage | `sc_slow_file_storage_classname` = CephFS class |
| Vector DB | OpenSearch, `https://my-opensearch.<ns>.svc.cluster.local:9200`, SSL, `BASICAUTH`, secret `my-opensearch-vector-db-creds` |
| Trusted certificates | CAS root CA, OpenSearch cert, `global-ca`, `default-ca`, COS bucket cert, IAM cert |
| Provider secret | `ibm-content-assistant-secret` (watsonx API key + space id) |
| CLI admin key | `ibm-content-assistant-admin-key-secret` (RSA 2048 key, passphrase `CP4BA_INST_CACMS_CAS_ADMIN_KEY_PASS_CERT`) |
| Operator source | GitHub package `ibm-ecm/ibm-content-assistant-client-managed-software` (branch = release) |
| Remaining parameters | operator defaults (`content_assistant_configuration` not emitted) |

### 3.8 Content Cortex AI Services – `CCXAIServices` `ai-services`

| Setting | Value |
|---|---|
| `appVersion` / release | `26.0.0` / `26.0.0` (`--THIS SECTION MUST BE UPDATED--` packages are `26.0.1`, reference CR `26.0.2`) |
| `sc_deployment_context` | `CP4A` |
| License model | `CP4BA.Prod` |
| Root CA | `icp4a-root-ca`; trusted `global-ca`, `default-ca` |
| Components | reasoning service (1 replica, debug logging), core MCP server (1 replica, debug logging); guided-search/legal-hold/redaction MCP servers disabled |
| Redis | disabled |
| LLM provider | `ibm-providers-config-secret`: watsonx, model `openai/gpt-oss-120b`, temperature 0.7, 2048 tokens, `https://us-south.ml.cloud.ibm.com`, `saas` |
| Embedding model | `intfloat/multilingual-e5-large` |
| MCP | OAuth client registered in Zen, `AUTH_MODE=dual`, route `core-mcp-<ns>.apps.<domain>` |

### 3.9 GenAI wiring inside Content Cortex / Navigator

- `GenaiConfiguration` of each object store in `CP4BA_INST_CCXAI_OBJECTSTORES` (`MYOS1,MYOS2`) → access code `ClientManaged`, service URL `https://content-assistant-svc.<ns>.svc.cluster.local:9443`.
- Subscriptions on class `Document`: *Document Vector Index* and *Document Summary* (update + checkin, synchronous).
- Permanent + enhanced text extraction via watsonx extraction action (IBM COS bucket needed).
- Navigator plugins `GenAIAgentPlugin` / `GenAIPlugin`, four GenAI menus, GenAI layout features on desktops `mydeskos1`, `mydeskos2`.

---

## 4. Prerequisites

| Prerequisite | Detail |
|---|---|
| OpenShift | cluster admin `oc` login, CephFS/RBD storage classes named as in the properties file (or edit them) |
| Entitlement | `ibm-entitlement-key` for `cp.icr.io` |
| Local tools | `bash`, `oc`, `jq`, `curl`, `openssl`, `unzip` |
| Sibling repositories | `cp4ba-logger` (mandatory for the script), `cp4ba-installations` (certificate script, properties/templates), `cp4ba-casemanager-setup`, `cp4ba-idp-ldap`, `cp4ba-utilities` (referenced by properties) |
| Packages (download manually) | Content Cortex AI Services `ICCXAIST_26.0.1_ML.zip` + fix `26.0.1.0-CCxAIST-IF002.zip`; CACMS zip (`1.0.4.0-CACMS-IF001.zip` in the file, `ICACMS_1.0.4_ML.zip` base); folder `/tmp/cp4ba-iccxaist` (**update to your folder**) |
| watsonx.ai | API key, project id, space id |
| IBM Cloud COS | bucket + connection GUID for text extraction (values in properties are examples) |
| Certificates | secrets `my-iam-tls`, `my-ccxai-cos-bucket-tls` `--THIS SECTION MUST BE UPDATED--` (creator not found in the analysed script) |

---

## 5. Installation command

Commands are taken from the examples in `cp4ba-content-assistant/README.md` and from the usage of `cp4ba-content-assistant.sh`.
Variables not stored in the properties file must be exported first.

```bash
export CP4BA_INST_GENAI_ENABLED="true"
export CP4BA_INST_GENAI_WX_APIKEY="..."            # watsonx.ai API key
export CP4BA_INST_GENAI_WX_PRJ_ID="..."            # watsonx.ai project id
export CP4BA_INST_CACMS_AIPROVIDER_API_KEY="${CP4BA_INST_GENAI_WX_APIKEY}"
export CP4BA_INST_CACMS_AIPROVIDER_SPACE_ID="..."  # watsonx.ai space id
export CP4BA_INST_CACMS_AIPROVIDER_COS_CONN_ID="..."
```

> `CP4BA_INST_CACMS_AIPROVIDER_COS_CONN_ID` is exported by the README but is not read by the properties file or by the script (the COS connection id comes from `CP4BA_INST_CCXAI_COS_BUCKET_CONN_ID`). `--THIS SECTION MUST BE UPDATED--`

### 5.1 New environment with Content Assistant

```bash
_VV=26.0.5
_KK=26.0.0-IF005
_PTC=/home/$USER/cp4ba-projects/cp4ba-installations/configs26
CONFIG_FILE=${_PTC}/env1-authoring-baw-cacms.properties
./cp4ba-one-shot-installation.sh -c ${CONFIG_FILE} -m -v ${_VV} -k ${_KK}
```

- Run from the `scripts` folder of `cp4ba-installations`.
- The meaning of `-m`, `-v`, `-k` is as documented in the README example; the one-shot script itself is outside the scope of this analysis → `--THIS SECTION MUST BE UPDATED--` (confirm that it invokes `cp4ba-content-assistant.sh` and that `26.0.5`/`IF005` match `CP4BA_BASE_VER=26.0.0`).

### 5.2 Add Content Assistant to an already deployed environment

```bash
_PTC=/home/$USER/cp4ba-projects/cp4ba-installations/configs26
CONFIG_FILE=${_PTC}/env1-authoring-baw-cacms.properties
cd /home/$USER/cp4ba-projects/cp4ba-content-assistant/scripts
./cp4ba-content-assistant.sh -c ${CONFIG_FILE} -k install
```

Changing directory to `scripts` is required because the properties file and the script use relative paths (`../configs26`, `../../cp4ba-logger`, `../../cp4ba-installations/scripts`).

### 5.3 Removal

```bash
./cp4ba-content-assistant.sh -c ${CONFIG_FILE} -k remove
```

Deletes the `CASCluster` and its secrets only; AI Services, MCP configuration and GenAI object-store configuration remain.

### 5.4 Parameters

| Parameter | Description |
|---|---|
| `-c <file>` | properties file (mandatory) |
| `-k install` | creates CACMS and configures AI Services (needs `CP4BA_INST_CACMS_INSTALL=true`) |
| `-k remove` | removes CASCluster and related secrets |
| `-f` | accepted but unused |

Useful environment variables: `CP4BA_INST_TMP_FOLDER` (temporary folder, default `/tmp`), logging variables `CP4BA_LOG_LEVEL`, `CP4BA_LOG_TO_FILE`, `CP4BA_LOG_FILE`.

Last tested: `--THIS SECTION MUST BE UPDATED--` (README of 2026-12-24 states the installation is almost complete; the reasoning pod OIDC URL issue is open).

---

## 6. Notes and cautions

- The same properties file configures both the CP4BA CR (through the template) and the Content Assistant script.
- Template placeholder `${CP4BA_INST_BAI_OBJECTSTORE_CONTENT_EVENT_ENABLED}` is not defined in the properties file → `--THIS SECTION MUST BE UPDATED--`.
- The script waits for deployment `icp4adeploy-cmis-deploy` although `cmis` is not an optional component of this recipe → `--THIS SECTION MUST BE UPDATED--`.
- Demo passwords, debug logging and `show_sensitive_logs: true` are sandbox settings; not suitable for production.
- The template header states *"not intended to be valid for production environments, purely educational"*.
- Full list of anomalies: chapter 17 of the knowledge base.
