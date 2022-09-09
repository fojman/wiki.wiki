# Usefull `kubectl` commands

* Scale up/down **deployments**
```bash
k scale deploy --replicas 1 --all
```
* Get versions of **images** ( format: name - version )
```bash
k get deployment -o=jsonpath="{range .items[*]}{'\n'}{.metadata.name}{': '}{range .spec.template.spec.containers[*]}{.image},{end}{end}" | grep rebate | sort | awk -F':' '{print $1 " - "  $3}'
```