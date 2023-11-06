# Helm Chart

## Values
For each value, we need to

- Add the value to [`questions.yaml`](https://github.com/longhorn/longhorn/blob/master/chart/questions.yaml) like the following example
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

- In [`values.yaml`](https://github.com/longhorn/longhorn/blob/master/chart/values.yaml), we should add the same description as the comment like the following example
  ```
  defaultSettings:
  ...
  # -- This setting allows users to enable the offline replica rebuilding for volumes using v2 data engine.
  offlineReplicaRebuilding: ~
  ...
  ```

- Update the setting in [`default-setting.yaml`](https://github.com/longhorn/longhorn/blob/master/chart/templates/default-setting.yaml)

- Then, regenerate deployment manifest by executing [scripts/generate-longhorn-yaml.sh](https://github.com/longhorn/longhorn/blob/master/scripts/generate-longhorn-yaml.sh).

## Generate README

We use [helm-doc](https://github.com/norwoodj/helm-docs) to generate README with template. It will generate the table of values from the `values.yaml`.

You can generate the README by using script
```
$ ./scripts/helm-docs.sh
```

## Update Official Document
For longhorn system settings values, you can then describe it in more detail in **Settings Reference** in official site [link](https://longhorn.io/docs)


## Update Website

After generate README, copy the values part to website repo `content/docs/{VERSION}/references/helm-values.md`

## Chart Repo

We have another repo for official chart release: https://github.com/longhorn/charts
When releasing, we use a script to sync the content from longhorn/longhorn repo to this chart repo, so we don't have to create a PR manually to update the content here.