# Helm Chart

## Values

- For each value, we need to add the value to `questions.yaml` like the following example
  ```
  - variable: defaultSettings.offlineReplicaRebuilding
    label: Offline Replica Rebuilding
    description: "This setting allows users to enable the offline replica rebuilding for volumes using v2 data engine."
    group: "Longhorn V2 Data Engine (Preview Feature) Settings"
    required: true
    type: enum
    options:
    - "enabled"
    - "disabled"
    default: "enabled"
  ```
  The description should be simple and only in one sentence.
- In `values.yaml`, we should add the same description of the value as the comment like the following example
  ```
  defaultSettings:
  ...
  # -- This setting allows users to enable the offline replica rebuilding for volumes using v2 data engine.
  offlineReplicaRebuilding: ~
  ...
  ```
- For longhorn system settings, you should describe it in more detail in **Settings Reference** in official site [link](https://longhorn.io/docs)

## Generate README

We use [helm-doc](https://github.com/norwoodj/helm-docs) to generate README with template. It will generate the table of values from the `values.yaml`.

You can generate the README by using script
```
$ ./scripts/helm-docs.sh
```

## Update Website

After generate README, copy the values part to website repo `content/docs/{VERSION}/references/helm-values.md`