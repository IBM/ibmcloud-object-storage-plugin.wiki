Welcome to the ibmcloud-object-storage-plugin wiki!

```
apiVersion: v1
kind: Pod
metadata:
  name: pod-devtest-two
spec:
  volumes:
  - name: cos-vol
    persistentVolumeClaim:
        claimName: myvirtualpvc
  containers:
  - name: devtest-cont
    image: gcr.io/google-samples/node-hello:1.0
    #image:  gcr.io/k8s-staging-test-infra/kubekins-e2e:v20230207-192d5afee3-master
    imagePullPolicy: Always
    volumeMounts:
    - name: cos-vol
      mountPath: /cosdata/
      #readOnly: true
```