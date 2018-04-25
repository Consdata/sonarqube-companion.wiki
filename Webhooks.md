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

| Parameter  | Values | Description 
| ------------- | ------------- | ------------- | 
|  type | JSON | Action type |
| body  | responsee map |  |

### PostCallback

| Parameter  | Values | Description 
| ------------- | ------------- | ------------- | 
|  type | POST | Action type |
| body  | responses map |  |
| url | url address | |