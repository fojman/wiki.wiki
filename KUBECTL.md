# Usefull `kubectl` commands

* Scale up/down **deployments**
```bash
k scale deploy --replicas 1 --all
```
* Get versions of **images** ( format: name - version )
```bash
k get deployment -o=jsonpath="{range .items[*]}{'\n'}{.metadata.name}{': '}{range .spec.template.spec.containers[*]}{.image},{end}{end}" | grep rebate | sort | awk -F':' '{print $1 " - "  $3}'
```
* patch deployment(i.e. when u need update only image version of smth like this)
``` bash
# update XXX deployment
kubectl patch deployment XXX -p \
'{"spec":{"template":{"spec":{"containers":[{"name":"XXX","image":"502269232941.dkr.ecr.eu-west-2.amazonaws.com/some/service:release-2021.4.1"}]}}}}'

```