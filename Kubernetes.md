# Installation

## Dynamic Storage Configuration

###. VIA NFS

We rely on dynamic provisioning using NFS Storage Provider. To install NFS client provisioner use the following command:

sudo -E helm install --set nfs.server=my-nfs-server --set nfs.path=my-mount-path stable/nfs-client-provisioner --generate-name --set storageClass.defaultClass=true

my-nfs-server holds the ip of the nfd server and my-mount-path the target path to be mounted

