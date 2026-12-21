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
```

### Set up synology-csi for nfs/iscsi persistent storage

#### Create the synology-csi project and enable priveleged pods

```bash
oc new-project synology-csi
oc label ns synology-csi pod-security.kubernetes.io/enforce=privileged --overwrite
```
#### Create the secret to enable access to the RedHat registry

```bash
oc create secret docker-registry redhat-connect-pull-secret \
  --docker-server=registry.connect.redhat.com \
  --docker-username='<SERVICE_ACCOUNT_USERNAME>' \
  --docker-password='<SERVICE_ACCOUNT_TOKEN>' \
  -n synology-csi
oc secrets link synology-csi-node redhat-connect-pull-secret --for=pull -n synology-csi  
oc secrets link synology-csi-controller redhat-connect-pull-secret --for=pull -n synology-csi
oc secrets link synology-csi-snapshotter redhat-connect-pull-secret --for=pull -n synology-csi
```

#### Bind Service Accounts to a priveleged Security Context Constraint (scc)
```bash
oc apply -f ~/projects/openshift/synology-csi/synology-csi-scc.yaml
oc adm policy add-scc-to-user privileged -z synology-csi-node -n synology-csi
oc adm policy add-scc-to-user privileged -z synology-csi-controller -n synology-csi
oc adm policy add-scc-to-user privileged -z synology-csi-snapshotter -n synology-csi
```

#### Install the helm chart
```bash
helm repo add synology-csi-chart https://christian-schlichtherle.github.io/synology-csi-chart
helm upgrade --install synology-csi synology-csi-chart/synology-csi \
  --version 0.11.5 \
  --namespace synology-csi \
  --values ~/projects/openshift/synology-csi/synology-csi-values.yaml
```

### Set up local LVM persistent storage

## Set up image registry storage

### Config defaults 
- managementState: Removed
- replicas: 1
- rolloutStrategy: RollingUpdate
- storage: {}

### For a multi node cluster

```bash
oc apply -f ~/projects/openshift/infra/image-registry-storage.yaml
```

### For an SNO cluster, use local LVM storage

```bash
oc apply -f local-image-registry-storage.yaml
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
  --values  ~/projects/openshift/cert-manager/cert-manager-values.yaml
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

### Create cluster issuer, ingress certificate, and api certificate

```bash
oc apply -f ~/projects/openshift/cert-manager/ankersen-org-certificates.yaml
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
