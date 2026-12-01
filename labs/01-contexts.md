# Question 1 - Contexts - 1%

- Write all the contexts names into `contexts.txt` file
- Write a command to display the current context into `context_default_kubectl.sh` using kubectl
- Write a command to display the current context into `context_default_no_kubectl.sh` without using kubectl

## Solution

<details>
  <summary>Show the solution</summary>

### Write all the contexts names into contexts.txt file

```shell
k config get-contexts -o name > contexts.txt
```

Or manually:

```shell
k config get-contexts

CURRENT   NAME          CLUSTER       AUTHINFO      NAMESPACE
          default       default       default       
*         kind-k8s-c1   kind-k8s-c1   kind-k8s-c1   
          kind-k8s-c2   kind-k8s-c2   kind-k8s-c2   
          kind-k8s-c4   kind-k8s-c4   kind-k8s-c4   
          kind-k8s-c5   kind-k8s-c5   kind-k8s-c5
```

### Write a command to display the current context using kubectl

```shell
kubectl config current-context
kind-k8s-c1
```

```shell
echo 'kubectl config current-context' > context_default_kubectl.sh
chmod u+x context_default_kubectl.sh
./context_default_kubectl.sh
docker-desktop
```

### Write a command to display the current context without using kubectl

```shell
cat ~/.kube/config | grep current | sed -e "s/current-context: //"
kind-k8s-c1
```

```shell
echo 'cat ~/.kube/config | grep current | sed -e "s/current-context: //"' > context_default_no_kubectl.sh
chmod u+x context_default_no_kubectl.sh
./context_default_no_kubectl.sh
kind-k8s-c1
```
</details>
