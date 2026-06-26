# KNIME + Claude API: Automated Data Narrative Pipeline

A KNIME workflow that transforms raw structured data into executive-ready summaries using the Claude AI API — no coding required.

## What It Does

This pipeline takes rows from any structured dataset, sends each record to Claude AI, and returns a plain-language business summary written for a non-technical audience (CEO, department head, client).

**Input:** Raw CSV data (census / demographic dataset)  
**Output:** 3-bullet executive summary per record, saved to CSV

### Example Output

| row_data | analysis |
|---|---|
| age=39, workclass=State-gov, education=Bachelors, occupation=Adm-clerical, hours=40, income=<=50K | **Mid-Career Public Sector Employee** – stable but limited-growth track. **Educated but Undercompensated** – retention risk signal. **Standard Contributor** – reliable 40hr/week workforce profile. |

## Pipeline Architecture

```
CSV Reader → Row Sampler → String Manipulation (build prompt)
          → POST Request (Claude API) → JSON Path (extract response)
          → String Manipulation (clean output) → Column Filter → CSV Writer
```

![KNIME Workflow](KNIME_complete_workflow.png)
![Results Table](KNIME_final_result.png)

## Business Use Cases

| Business Problem | Data Input | Claude Output |
|---|---|---|
| **"Explain this report to my CEO"** | Any structured dataset | Executive-ready narrative per record |
| **HR workforce analysis** | Employee / demographic data | Pattern and risk summaries |
| **Financial data audit** | Transaction records | Anomaly interpretation |
| **Client reporting** | Cleaned operational data | Plain-language insights |

## Requirements

- [KNIME Analytics Platform](https://www.knime.com/downloads) (free, desktop)
- [Anthropic API key](https://console.anthropic.com/) (Claude API)
- Dataset in CSV format

## Setup

### 1. Get an API Key
- Go to [console.anthropic.com](https://console.anthropic.com/)
- Create an account → API Keys → Create new key
- Copy the key (starts with `sk-ant-...`)

### 2. Import the Workflow
- Download this repository
- In KNIME: File → Import KNIME Workflow → select the `.knwf` file

### 3. Configure the POST Request Node
- Double-click the **POST Request** node
- In Request Headers, update `x-api-key` value with your API key

### 4. Connect Your Data
- Replace the CSV Reader path with your own CSV file
- Adjust the **String Manipulation** prompt to match your column names

### 5. Run
- Right-click **CSV Writer** → Execute
- Find output in the configured file path

## Customizing the Prompt

The prompt is built in the second **String Manipulation** node. Current prompt:

```
You are a business analyst. Summarize this data record 
for a non-technical CEO in 3 bullet points. 
Focus on business implications, not statistics.
Record: [data]
```

Change this to match your use case — audit analysis, HR review, customer segmentation, etc.

## Cost Estimate

Using `claude-sonnet-4-6`. For 5 records: ~$0.001. For 1,000 records: ~$0.20.  
For high-volume use, switch to `claude-haiku-4-5` to reduce cost by ~5x.

## Author

BI Developer | KNIME + Claude API Integration  
[LinkedIn](https://www.linkedin.com/in/irinasviridova) · [Portfolio](https://portfolio.isvirido-bi.workers.dev)
