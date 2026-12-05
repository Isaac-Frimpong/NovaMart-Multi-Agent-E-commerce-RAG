# NovaMart Multi-Agent E-commerce RAG

## Submission files

- src/agent_orchestrator.py: completed implementation of Tasks 2, 3, 4, and 6
- .env: Knowledge Base IDs, AgentCore Runtime ARN, and Guardrail configuration
- evidence/test_score.png: final 120/120 test result
- evidence/xray_service_map.png: CloudWatch X-Ray Trace Map showing the Orchestrator, worker, and Knowledge Base call chain

## Final verification

The final test suite completed with 120 out of 120 points. The deployed runtime was also verified with return, policy, and arithmetic scenarios.

## Main resources

- Region: us-east-1
- Runtime: udacity_agentcore_runtime-2tKiylDlSS
- Guardrail: q1g89idxyq7p, version 1
- Memory: udacity_agentcore_memory-4OZqIs5Hb0
- Returns Knowledge Base: CV4LLJLO4W
- Shipping Knowledge Base: ZSPESEPJQZ
- Warranty Knowledge Base: S7JR7G3YAK