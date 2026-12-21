# AWS Certified Machine Learning Engineer – Associate (MLA-C02) Prep

My study notes, labs, and progress tracker for the **MLA-C02** exam, plus an AWS-native rebuild of my MedCite RAG project.

![Status](https://img.shields.io/badge/status-in%20progress-yellow)
![Hours](https://img.shields.io/badge/hours-0%20%2F%2075-blue)
![Best%20practice%20score](https://img.shields.io/badge/best%20practice%20score-—-lightgrey)

## Exam at a glance

| Item | Beta (ME1-C02) | Standard (from Jan 14, 2027) |
| --- | --- | --- |
| Questions | 85 | 65 (50 scored) |
| Duration | 170 min | TBA |
| Price | $75 | TBA |
| Passing score | Not published | 720 / 1,000 |

Domains: Data Preparation 28% · Model & FM Development 24% · Deployment & Orchestration 24% · Operate, Monitor & Secure 24%
Official guide: [MLA-C02 exam guide](https://docs.aws.amazon.com/aws-certification/latest/machine-learning-engineer-associate-02/machine-learning-engineer-associate-02.html)

## Progress

| Area | Planned hrs | Logged hrs | Topics done | Status |
| --- | ---: | ---: | ---: | --- |
| 00 Foundations | 6 | 0 | 0 / 3 | Not started |
| 01 Data Preparation | 16 | 0 | 0 / 4 | Not started |
| 02 Model & FM Development | 16 | 0 | 0 / 3 | Not started |
| 03 Deployment & Orchestration | 17 | 0 | 0 / 3 | Not started |
| 04 Operate, Monitor & Secure | 11 | 0 | 0 / 3 | Not started |
| Practice exams | 9 | 0 | 0 / 3 | Not started |
| **Total** | **75** | **0** | **0 / 19** | |

Optional: MedCite on AWS (10–15 hrs) — see [`medcite-aws/`](medcite-aws/).

## Topic checklist

Tick a topic only when I can explain it without notes. Each has a matching GitHub issue on the project board.

### 00 Foundations (6 hrs)
- [ ] IAM: roles, policies, SageMaker execution roles (2)
- [ ] Networking: VPC, private subnets, VPC endpoints, PrivateLink (2)
- [ ] S3 classes and lifecycle, KMS, CloudWatch vs. CloudTrail (2)

### 01 Data Preparation (16 hrs)
- [ ] 1.1 Collect and store: S3 input modes, Kinesis, Firehose, Flink, MSK, Parquet vs. CSV, Glue/Spark merges (6)
- [ ] 1.2 Transform and features: Glue, DataBrew, EMR, Data Wrangler, Feature Store (5)
- [ ] 1.2 GenAI data prep: embeddings, chunking, OpenSearch / pgvector / S3 Vectors, fine-tuning datasets (2)
- [ ] 1.3 Quality and bias: Glue Data Quality, Ground Truth, Clarify, imbalance, PII redaction (3)

### 02 Model & FM Development (16 hrs)
- [ ] 2.1 Approach: built-in algorithms, JumpStart, AI services, Bedrock model choice, RAG vs. fine-tuning (6)
- [ ] 2.2 Train and tune: training jobs, script mode, AMT, Spot + checkpoints, distributed training, Bedrock customization (6)
- [ ] 2.3 Evaluate: Clarify SHAP, Debugger, MLflow, Bedrock Evaluations, shadow testing (4)

### 03 Deployment & Orchestration (17 hrs)
- [ ] 3.1 Infrastructure: real-time / serverless / async / batch, multi-model endpoints, Bedrock throughput options, agents (6)
- [ ] 3.2 Provisioning: ECR, VPC endpoints, auto scaling, SDK / CDK / CloudFormation, Knowledge Bases (5)
- [ ] 3.3 CI/CD: Pipelines, Model Registry, CodePipeline, Step Functions, EventBridge, deployment guardrails, Prompt Management (6)

### 04 Operate, Monitor & Secure (11 hrs)
- [ ] 4.1 Monitoring: Model Monitor (4 types), A/B variants, CloudWatch GenAI observability, AgentCore Observability (4)
- [ ] 4.2 Cost: Inferentia / Trainium / Graviton, Savings Plans, Spot, Budgets, token costs (3)
- [ ] 4.3 Security: IAM, KMS, network isolation, CloudTrail, Config, Inspector, Guardrails (4)

### Practice exams (9 hrs)
- [ ] Practice exam 1 — score: __
- [ ] Practice exam 2 — score: __
- [ ] Official practice exam — score: __

Ready to book when two different practice sets are at **80%+**.

## Repo structure

```
mla-c02-prep/
├── README.md
├── 00-foundations/
├── 01-data-prep/
├── 02-model-dev/
├── 03-deployment/
├── 04-ops-security/        # each domain: notes.md, traps.md, labs/
├── labs/                   # workshop notebooks I ran or modified
├── medcite-aws/            # MedCite rebuilt on Bedrock + AgentCore (infra/ for IaC)
├── practice-exams/log.md   # date, set, score, missed task numbers
└── hours.csv               # date, topic, hours
```

## How I track

1. **Study session** → add a line to `hours.csv`, update *Logged hrs* above.
2. **Topic mastered** → tick the checkbox, close its issue, update *Topics done*.
3. **Practice exam** → log it in `practice-exams/log.md`, reopen issues for any task scored under 70%.
4. **Missed question** → write the lesson in that domain's `traps.md`.

## Key resources

- [Skill Builder MLA-C02 Exam Prep Plan](https://skillbuilder.aws/learning-plan/XGYSGHMJD2/exam-prep-plan-aws-certified-machine-learning-engineer--associate-mlac02--english/5FD2DC27G1) (free)
- [The Complete Exam Guide — AWS Builder Center](https://builder.aws.com/content/3LApOD1N2gCndsTO07BcODmVYWN/aws-certified-machine-learning-engineer-associate-the-complete-exam-guide)
- [Tutorials Dojo MLA-C02 study path](https://tutorialsdojo.com/aws-certified-machine-learning-engineer-associate-mla-c02-exam-guide/)
- [Amazon Bedrock Workshop](https://github.com/aws-samples/amazon-bedrock-workshop) · [SageMaker Examples](https://github.com/aws/amazon-sagemaker-examples) · [AgentCore Samples](https://github.com/awslabs/agentcore-samples)

**Skip (removed from C02):** SageMaker Neo, BYOC, model pruning/compression, EFS/FSx training input config.