# Webhooks
## Actions
### NoImprovementAction

| Parameter  | Values | Description 
| ------------- | ------------- | ------------- | 
|  type | NO_IMPROVEMENT | Action type |
| period  | DAILY |  |
| severity | blockers, crticals, majors, minors, infos | |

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

| Parameter  | Values | Description 
| ------------- | ------------- | ------------- | 
|  type | CRON | Action type |
| definition  | cron rule |  |

### RestTrigger

| Parameter  | Values | Description 
| ------------- | ------------- | ------------- | 
|  type | REST | Action type |
| method  | POST, GET |  |
| endpoint | endpoint address | |

## Callbacks
### JSONCallback
### PostCallback