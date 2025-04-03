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
    },
    {
      "label": "TimerDelay",
      "action": "thinktime",
      "settings": {
        "type": "uniform",
        "mean": 12.5,
        "dev": 2.5
      }
    },
    {
      "label": "OpenApp",
      "action": "OpenApp",
      "settings": {
        "appmode": "guid",
        "app": "7967af99-68b6-464a-86de-81de8937dd56"
      }
    },
    {
      "label": "TimerDelay",
      "action": "thinktime",
      "settings": {
        "type": "uniform",
        "mean": 12.5,
        "dev": 2.5
      }
    },
    {
      "action": "createsheet",
      "settings": {
        "title": "Generated sheet"
      }
    },
    {
      "label": "TimerDelay",
      "action": "thinktime",
      "settings": {
        "type": "uniform",
        "mean": 12.5,
        "dev": 2.5
      }
    }
  ]
}
```
