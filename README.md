# RFx Response Analyzer

A prompt-based Copilot prototype that compares supplier responses against an RFx requirements matrix. It produces a side-by-side assessment with evidence references and follow-up questions for the sourcing team.

## Run the demo

1. Copy the [agent instructions](agent-instructions.md) into your Copilot agent.
2. In the same conversation, upload the [requirements](examples/requirements.md) and both responses ([Supplier A](examples/supplier-a.md) and [Supplier B](examples/supplier-b.md)). If your Copilot setup cannot upload Markdown, paste the contents with their filenames as headings.
3. Ask: "Compare both suppliers against every requirement. Cite the response IDs, explain each status, and draft the most important follow-up questions."
4. Compare the output with the [expected assessment](examples/expected-assessment.md). Keep that file out of the agent's inputs.

## What the demo shows

- Requirements-based evaluation with separate status, evidence, and rationale.
- Handling of missing, partial, contradictory, and non-compliant responses.
- Follow-up questions that a buyer can use to clarify the offers.

All requirements, suppliers, and responses are fictional. This repository contains the instructions and a test case. Running the analysis requires a Copilot agent or another assistant that can read the sample inputs. Procurement decisions remain with the sourcing team.
