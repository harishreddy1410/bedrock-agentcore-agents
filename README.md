# Travel Assistant — Amazon Bedrock AgentCore (Strands Agents)

A multi-agent travel assistant deployed on **Amazon Bedrock AgentCore** using **Strands Agents** and **Python 3.12**. It uses a supervisor agent to coordinate specialist agents that query CSV datasets stored in Amazon S3.

## Architecture

- **`supervisor_agent` (`travel_spervisor`)** — Routes user requests to the appropriate specialist agent(s) and combines their results into a concise response.
- **`restaurant_agent`** — Uses `search_restaurants` to query `restaurant.csv` in S3 by city and fine-dining preference.
- **`accomodation_agent`** — Uses `search_hotels` (`hotel.csv`) and `search_airbnbs` (`airbnb.csv`) to find hotels and Airbnbs in S3.
- **`deploy_agentcore.py`** — Packages and deploys `travel_assistant.py` to Amazon Bedrock AgentCore using `direct_code_deploy` in `us-west-2`.

## Prerequisites

- Python **3.12**
- AWS CLI configured with credentials that have permissions for:
  - Amazon Bedrock AgentCore
  - Amazon Bedrock model invocation (e.g., `bedrock:InvokeModel`, `bedrock:InvokeModelWithResponseStream`)
  - Amazon S3 (`s3:GetObject` on `agentcoremultiagentbucket`)
- CSV data files uploaded to your S3 bucket (`agentcoremultiagentbucket`):
  - `restaurant.csv`
  - `hotel.csv`
  - `airbnb.csv`

## Local Setup & Deployment

Run the following commands from the project directory (Windows PowerShell):

```powershell
python -m pip install --upgrade python
python -m venv .venv
.\.venv\Scripts\activate
python -m pip install -r requirements.txt

python deploy_agentcore.py
```

*(Note: If `pip install --upgrade python` fails in your environment, upgrade `pip` instead with `python -m pip install --upgrade pip`.)*

## Configuration

| Variable | Default | Description |
| :--- | :--- | :--- |
| `S3_BUCKET` | `agentcoremultiagentbucket` | S3 bucket containing `restaurant.csv`, `hotel.csv`, and `airbnb.csv`. |
| `AWS_REGION` | `us-west-2` | AWS region used for Bedrock and S3 clients. |

## Example Payload

Invoke the deployed AgentCore runtime with a JSON payload containing a `prompt`:

```json
{
  "prompt": "Find me a hotel in Chicago and a fine dining restaurant."
}
```

## Troubleshooting

- **`ModuleNotFoundError: No module named 'Strands'`** — Python imports are case-sensitive on Linux (`PYTHON_3_12`). Ensure the import is lowercase: `from strands import Agent, tool` and `strands-agents` is listed in `requirements.txt`.
- **`Model use case details have not been submitted` (Anthropic / Claude)** — Strands defaults to a Claude model on Bedrock if no `model=` argument is passed. Either submit the Anthropic use case form in the Bedrock console for `us-west-2`, or explicitly pass a `BedrockModel(model_id="us.amazon.nova-lite-v1:0", region_name="us-west-2")` to your agents.
- **S3 `AccessDenied` / `NoSuchKey`** — Ensure the auto-created AgentCore execution role has `s3:GetObject` permission on `arn:aws:s3:::agentcoremultiagentbucket/*` and that `restaurant.csv`, `hotel.csv`, and `airbnb.csv` exist at the expected keys.
- **X-Ray Trace Destination Warning** — If you see a validation warning about X-Ray Delivery Destination during deploy, enable CloudWatch Logs as the trace segment destination:
  ```bash
  aws xray update-trace-segment-destination --region us-west-2 --destination CloudWatchLogs
  ```
