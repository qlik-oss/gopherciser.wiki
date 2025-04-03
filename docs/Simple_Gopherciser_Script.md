Simple gopherciser script

```json
{
  "settings": {
    "timeout": 300,
    "logs": {
      "metrics": true,
      "debug": false,
      "traffic": false,
      "filename": "./logs/executionLogFileName.log"
    }
  },
  "scheduler": {
    "type": "simple",
    "settings": {
      "executiontime": 3600,
      "iterations": -1,
      "rampupdelay": 1.0,
      "concurrentusers": 100,
      "reuseusers": false
    },
    "iterationtimebuffer": {
      "mode": "minduration",
      "duration": "60s"
    },
    "reconnectsettings": {
      "reconnect": true
    }
  },
  "connectionSettings": {
    "server": "DOMAIN.com",
    "mode": "ws",
    "security": true
  },
  "loginSettings": {
    "type": "prefix",
    "settings": {
      "directory": "ANY_DIR",
      "prefix": "USER"
    }
  },
  "scenario": [
    {
      "label": "OpenHub",
      "action": "OpenHub"
    }
  ]
}
```
