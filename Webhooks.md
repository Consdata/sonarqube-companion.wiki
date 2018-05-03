# Webhooks
## Actions
### NoImprovementAction

| Parameter  | Values | Description 
| ------------- | ------------- | ------------- | 
|  type | NO_IMPROVEMENT | Action type |
| period  | DAILY | The period that is taken into account when checking for improvement (DAILY - check only last 24h)|
| severity | blockers, crticals, majors, minors, infos | The severity that is taken into account when checking for improvement |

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
|  type | CRON | Trigger type |
| definition  | cron rule | trigger action in given period (0 0 12 * * * - triggers action at 12:00) |

### RestTrigger

| Parameter  | Values | Description 
| ------------- | ------------- | ------------- | 
|  type | REST | Trigger type |
| method  | POST, GET |  |
| endpoint | endpoint address | |

## Callbacks
### JSONCallback

| Parameter  | Values | Description 
| ------------- | ------------- | ------------- | 
|  type | JSON | Callback type |
| body  | responsee map |  |

### PostCallback

| Parameter  | Values | Description 
| ------------- | ------------- | ------------- | 
|  type | POST | Callback type |
| body  | responses map |  |
| url | url address | |