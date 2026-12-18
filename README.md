# RecourseGap

**Consumer redress in the agentic financial economy — exploratory research prototype**

RecourseGap is an independent research project examining how alternative cross-institutional complaint-handling and evidence-sharing arrangements affect access to legitimate redress following AI-mediated financial transaction failures, especially for consumers with limited resources.

## Research scope

The pilot compares five stylized governance arrangements: fragmented handling, a single complaint entry point, portable evidence, a designated responsible institution, and the combination of designated responsibility and portable evidence. Seven hypothetical experimental conditions vary evidence availability, institutional responsiveness, processing delay and consumer burden.

This is a policy stress-test simulator, **not** a payment protocol, deployment-ready system, legal eligibility tool or implementation of AP2. All cases and parameters are synthetic. No real consumer records, payment credentials, trained AI models or external APIs are used.

## Reproduce

Requires Python 3.10+; standard library only. Run from the repository root:

```bash
python RecourseGap_pilot.py --test
python RecourseGap_pilot.py --n 8000 --seed 20261218 --out RecourseGap_results.json
```

The first command executes seven unit tests; the second runs 8,000 matched synthetic cases across five arrangements and seven conditions (280,000 case-policy evaluations). Results are reproducible apart from wall-clock runtime.

## Illustrative pilot results

| Arrangement | Eligible claims receiving remedy | Resource-profile gap (percentage points) |
| --- | ---: | ---: |
| Fragmented | 31.8% | 54.7 |
| Single entry | 34.5% | 49.4 |
| Portable evidence | 40.7% | 37.0 |
| Responsible institution | 47.1% | 24.2 |
| Combined | 51.3% | 15.7 |

A stress condition with congested case ownership reverses the combined arrangement's advantage relative to portability alone (19.9% versus 40.7%). These figures are conditional on illustrative assumptions, not estimates of actual redress rates, policy effects, or established research novelty.

## Contents

- `RecourseGap_pilot.py` — simulation, case generator, metrics and embedded unit tests.
- `RecourseGap_results.json` — recorded pilot results.

## Next research steps

Validate assumptions against public consumer-protection research; review jurisdiction-specific dispute rules with qualified specialists; preregister a controlled consumer study subject to ethics approval and recruitment feasibility; compare against existing redress arrangements and report both benefit and adverse outcomes.

Research context: [Google AP2](https://github.com/google-agentic-commerce/AP2), [IETF Agent Decision Commitment draft](https://datatracker.ietf.org/doc/html/draft-milan-agent-decision-commitment-00), [IPA Financial Consumer Protection Surveys](https://poverty-action.org/financial-consumer-protection-surveys), [CFI Consumer Cyber Protection Gap](https://www.centerforfinancialinclusion.org/report/the-consumer-cyber-protection-gap-how-liability-rules-shape-who-pays-for-digital-scams-and-where-insurance-fits/).

Project lead: John Kingsley Arthur. Development-stage research; not affiliated with or endorsed by the cited organizations. The pilot was prepared with AI-assisted coding and should be independently reviewed before research claims or operational use.
