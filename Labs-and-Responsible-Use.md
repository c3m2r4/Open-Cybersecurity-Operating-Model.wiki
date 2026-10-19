# Labs & Responsible Use

## Purpose of the Labs

The vault references practical environments such as GOAD, Mythic, and purple-team validation exercises. These resources exist to help practitioners understand attack paths, validate defensive coverage, and improve architecture and incident response.

## Non-Negotiable Rules

- Use labs only on systems you own or have explicit written authorization to test.
- Isolate intentionally vulnerable systems from production networks and sensitive data.
- Use test identities, synthetic data, and disposable infrastructure.
- Define the scope, rules of engagement, rollback plan, and cleanup criteria before starting.
- Document and report findings responsibly; do not expose private targets, credentials, or operational data.

## Safe Learning Workflow

1. Read the relevant control and risk context first.
2. Define a defensive learning objective for the exercise.
3. Build or use an isolated, authorized lab.
4. Validate one hypothesis at a time and collect only the evidence required.
5. Translate results into control, detection, architecture, or response improvements.
6. Remove test artefacts and restore the lab to its approved baseline.

## Production Use

The referenced labs and simulations are not production deployment guides. Do not deploy intentionally vulnerable configurations, command-and-control infrastructure, or attack tooling on live systems without formal authorization and an approved engagement plan.
