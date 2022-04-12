Billing Plan is a per-resource Billing Model configuration. It defines instance billable resources, their prices, conditions and other things. Resources available to be billed are defined by drivers.

# Template

You can use this to create your Billing Plan(s) from CLI. You'll find explanations per field below the template.

```yml
title: Sample
public: true
types:
  - ione
resources:
  - key: cpu
    kind: 1
    price: 0.1
    period: 3600
    except: false
    on:
      - 3
      - 4
      - 7
  - key: ip
    kind: 2
    price: 10
    period: 2592000
    except: true
    on:
      - 5
  - key: suspension_fee
    kind: 1
    price: 0.01
    period: 3600
    except: false
    on:
     - 6
```

## Template Description

To make it easier, let's describe this billing plan in words.

1. NoCloud will postfactum hourly calculate and deduce 0.1 [NCU](Definitions#ncu) if instance is in the state `RUNNING`, `FAILURE` or `OPERATION`
2. NoCloud will deduce 10 [NCU](Definitions#ncu) for IP address every 30 days unless state is `DELETED`
3. NoCloud will postfactum hourly deduce 0.01[NCU](Definitions#ncu) if instance is in the state `SUSPENDED`