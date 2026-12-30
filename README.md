# APIStudio

Design API contracts with consistent resource models, pagination, error handling and compatibility tests. English and Persian agent skill.

## Quick start

Place the repository in a directory named `apistudio` under the skills directory supported by your agent. For a project using the `.agents/skills` layout, run from its root.

```sh
git clone https://github.com/soheiltaherpoor/apistudio.git .agents/skills/apistudio
```

Select the skill in your host or use its explicit invocation syntax.

```text
$apistudio Design a paginated case list and idempotent case creation endpoint for mobile and web clients.
```

Ask in English or Persian. For a Persian response with English deliverables, specify those choices in the request. Keep repository documentation in English. The skill works without a hosted service or other skills. Agent features and tool permissions depend on your host.

## Expected deliverables

| Step | Focus | Output |
| --- | --- | --- |
| 1 | Consumers | Consumer-to-operation matrix and terminology |
| 2 | Contract | OpenAPI contract or annotated change set with synthetic examples |
| 3 | Behavior | State transitions and repeat-request examples |
| 4 | Policy | Permission matrix and stable error catalog |
| 5 | Evolution | Versioned contract review and consumer test plan |

### Example decision

Order a case list by creation time and stable ID. Document cursor expiry and the expected behavior when new records arrive.

**Acceptance check** — Two records sharing a timestamp must not cause a missing record in the next page on a fixed snapshot.

A sample payload is insufficient without field constraints, status semantics and ownership policy.

## Offline utility

Compare normalized field lists for the same operation. Flags two classes of potential breaking change only. Review nullability, nested types, authorization and semantic changes separately.

Run from this repository with Python 3.10 or newer. Only the standard library is required. The helper reads one local file and prints JSON. It never invokes an agent, deploys changes or sends data over the network.

```sh
python3 -I scripts/check.py --self-test
python3 -I scripts/check.py --example
python3 -I scripts/check.py --input /path/to/input.json
```

Sample input

```json
{
  "old": {
    "required_input": [
      "name"
    ],
    "response": [
      "id",
      "name"
    ]
  },
  "new": {
    "required_input": [
      "name",
      "team"
    ],
    "response": [
      "id"
    ]
  }
}
```

Expected result

```json
{
  "added_required": [
    "team"
  ],
  "removed_response": [
    "name"
  ]
}
```

Use synthetic or redacted records. Keep input under 2 MB. Record collections support up to 2,000 entries. A successful exit means the utility computed a result. Inspect the result for gaps before making a decision.

## Verification and integration

1. Run the self-test and reproduce the example result.
2. Repeat the sample request in Persian. Check that the explanation follows the user's language, identifiers stay stable and unverified items are visible.
3. Remove a required evidence source. The agent should describe the limitation and continue independent work without inventing an outcome.

[Skill instructions](SKILL.md) · [Local utility](scripts/check.py)

Optional handoffs to [`$architect`](https://github.com/soheiltaherpoor/architect) · [`$dataarchitect`](https://github.com/soheiltaherpoor/dataarchitect) · [`$testpilot`](https://github.com/soheiltaherpoor/testpilot). Integrations depend on the capabilities available in your host.

## Changelog

**1.0.0** — Initial release with bilingual agent instructions, domain workflow, worked example and offline checks.
