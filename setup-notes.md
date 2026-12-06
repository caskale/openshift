# Openshift Post Install Notes

## Setup htpasswd identity provider

Details are at: <https://docs.redhat.com/en/documentation/openshift_container_platform/4.18/html/authentication_and_authorization/configuring-identity-providers>

### Create an htpasswd file

```bash
htpasswd -c -B -b </path/to/htpasswd> <username> <password>
```

- at least one user should be "troy".
- add additional users with the same command sans the `-c`.

### Create the htpasswd secret

This will create a secret in the openshift-config namespace based upon the htpasswd file created in the step above.

```bash
oc create secret generic htpasswd-secret \
  --from-file=htpasswd=htpasswd \
  -n openshift-config
```

### Create OAuth htpasswd provider

This will create the htpasswd identity provider.  It will use the htpasswd-secret secret created in the step above

```bash
oc apply -f htpasswd-provider-oauth.yaml
```

### Give user "troy" admin priviledges

```bash
oc adm policy add-cluster-role-to-user cluster-admin troy
```

### Delete the kubeadmin user

```bash
oc delete secret kubeadmin -n kube-system
```
## Set up storage provisioners

### Set up csi-driver-nfs for nfs persistent storage

```bash
helm upgrade --install csi-driver-nfs csi-driver-nfs/csi-driver-nfs \
  --version 4.13.6 \
  --namespace csi-driver-nfs \
  --create-namespace \
  --values ~/projects/openshift/csi-driver-nfs/csi-driver-nfs-values.yaml
  
oc adm policy add-scc-to-user privileged -z csi-nfs-controller-sa -n csi-driver-nfs
oc adm policy add-scc-to-user privileged -z csi-nfs-node-sa -n csi-driver-nfs
oc apply -f storageclass-csi-driver-nfs.yaml
```

### Set up synology-csi for nfs/iscsi persistent storage

```bash
helm upgrade --install synology-csi synology-csi-chart/synology-csi \
  --version 0.11.3 \
  --namespace synology-csi \
  --create-namespace \
  --values ~/projects/openshift/synology-csi/synology-csi-values.yaml
oc apply -f synology-csi-scc.yaml
oc adm policy add-scc-to-user synology-csi-scc.yaml -z synology-csi-controller
oc adm policy add-scc-to-user synology-csi-scc.yaml -z synology-csi-node
oc adm policy add-scc-to-user synology-csi-scc.yaml -z synology-csi-shapshotter  
```

## Set up image registry storage

### If cluster is SNO, create the PVC in advance for LVM Storage

```bash
oc apply -f sno-image-registry-storage-pvc.yaml
```

### Modify the image registry configuration

```bash
oc edit configs.imageregistry.operator.openshift.io
```

For HA cluster:

```bash
oc patch configs.imageregistry.operator.openshift.io/cluster \
  --type=merge \
  --patch-file=image-registry-storage-patch.json
```

For SNO cluster:

```bash
oc patch configs.imageregistry.operator.openshift.io/cluster \
  --type=merge \
  --patch-file=sno-image-registry-storage-patch.json
```

## Replace tls certificates with LetsEncrypt certificates

Details are at: <https://stephennimmo.com/2024/05/15/generating-lets-encrypt-certificates-with-red-hat-openshift-cert-manager-operator-using-the-cloudflare-dns-solver/>

### Install the cert-manager operator

#### OKD

```bash
helm upgrade --install cert-manager oci://quay.io/jetstack/charts/cert-manager \
  --version v1.21.3 \
  --namespace cert-manager \
  --create-namespace \
  --values cert-manager-values.yaml
```

#### Openshift

Install the operator via the OperatorHub in the web console.

Override the dns to handle split horizon.

```bash
oc patch certmanager cluster --type=merge -p='{
  "spec": {
    "controllerConfig": {
      "overrideArgs": [
        "--dns01-recursive-nameservers=[2606:4700:4700::1111]:53,[2606:4700:4700::1001]:53,1.1.1.1:53,1.0.0.1:53",
        "--dns01-recursive-nameservers-only"
      ]
    }
  }
}'
```

### Create a secret for Cloudflare dns api token

Get an api token from CloudFlare

```bash
oc create secret generic cloudflare-api-token-secret \
  -n cert-manager \
  --from-literal=api-token=<cloudflare-token>
```

### Create a LetsEncrypt ClusterIssuer

```bash
oc apply -f letsencrypt-cluster-issuer.yaml
```

### Create ingress and api certificates

```bash
oc apply -f ankersen-org-certificates.yaml
```

### Update the default IngressController to use the LetsEncrypt wildcard certificate

```bash
oc patch ingresscontroller.operator default \
  --type=merge \
  --patch '{"spec": {"defaultCertificate": {"name": "apps-ocp-ankersen-org-tls"}}}' \
  -n openshift-ingress-operator
```

### Update the API server to use the LetsEncrypt API certificate

```bash
oc patch apiserver cluster \
  --type=merge \
  --patch '{"spec": {"servingCerts": {"namedCertificates": [{"names": ["api.ocp.ankersen.org"], "servingCertificate": {"name": "api-ocp-ankersen-org-tls"}}]}}}' 
```

## Alerting Setup

### AlertManager Default Receiver

- SMTP smarthost: smtp.gmail.com:587  
- Auth username: CaskAle13c  
- Auth password (using LOGIN and PLAIN): use app password

### Set up persistent storage for cluster monitoring

```bash
oc apply -f cluster-monitoring-config.yaml
```

## Virtualization Networking

### Node Network Configuration Policy to create br-ex network

```yaml
apiVersion: nmstate.io/v1
kind: NodeNetworkConfigurationPolicy
metadata:
  name: br-ex-vlan20
spec:
  nodeSelector:
    node-role.kubernetes.io/worker: '' 
  desiredState:
    ovn:
      bridge-mappings:
      - localnet: br-ex-vlan20
        bridge: br-ex 
        state: present
```

## Network Attachment Definition

```yaml
apiVersion: k8s.cni.cncf.io/v1
kind: NetworkAttachmentDefinition
metadata:
  annotations: {}
  name: br-ex-vlan20
  namespace: virtual-machines
spec:
  config: |-
    {
        "cniVersion": "0.4.0",
        "name": "br-ex-vlan20",
        "type": "ovn-k8s-cni-overlay",
        "netAttachDefName": "virtual-machines/br-ex-vlan20",
        "topology": "localnet"
    }
```

## Set CPU governor on nodes

```bash
oc apply -f amd-low-power-tuned.yaml
```

### OKD upgrade channel

default: stable-scos-5

## Grow the root filesystem in CoreOS

```bash
sudo su
growpart /dev/sda 4
sudo su -
unshare --mount
mount -o remount,rw /sysroot
xfs_growfs /sysroot
```
