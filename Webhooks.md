# Webhooks
## Actions
### NoImprovementAction

| Parameter  | Values | Description 
| ------------- | ------------- | ------------- | 
|  type | NO_IMPROVEMENT | |
| period  | DAILY | |
| severity | blockers, crticals, majors, minors, infos |

example:
```json
{
                  "type": "NO_IMPROVEMENT",
                  "period": "DAILY",
                  "severity": [
                    "blockers",
                    "criticals",
                    "majors"
                  ]
                }
```

## Triggers
### CronTrigger
### RestTrigger

## Callbacks
### JSONCallback
### PostCallback