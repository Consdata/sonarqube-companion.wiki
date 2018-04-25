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
|  type | CRON | Trigger type |
| definition  | cron rule |  |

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