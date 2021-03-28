Inspired from blog: https://webcache.googleusercontent.com/search?q=cache:0eKg6lu_Kl4J:https://zonca.dev/2021/01/kubernetes-jetstream-kubespray.html+&cd=1&hl=en&ct=clnk&gl=us

### Dependencies
- Terraform ([installation guide)](https://webcache.googleusercontent.com/search?q=cache:0eKg6lu_Kl4J:https://zonca.dev/2021/01/kubernetes-jetstream-kubespray.html+&cd=1&hl=en&ct=clnk&gl=us)
- Ansible

### Steps to create VMs

- In the folder root of the jetstream_kubespray repository,


```
$ source XX-XXXXXXXX-openrc.sh # make sure openstack cli works
$ git clone https://github.com/airavata-courses/scrapbook
$ git checkout k8-cluster-setup

$ openstack floating ip create public
$ openstack floating ip list # keep track of the floating ip just created

$ cd inventory/kubejetstream
```

Edit the following in the `cluster.tfvars` file.

1. cluster_name (line 2)
2. k8s_master_fips (line 28. Put the floating IP that you just created)
3. network_name (line 61)

These need to be changed because using the same configs without changing them will cause the VMs to not be created as they already exist.

```
$ bash terraform_init.sh
$ bash terraform_apply.sh

# after the installation has been complete, the output will have the IP of the master node.
$ ssh ubuntu@<IP>
```

To delete the current configurations run,
```
bash terraform_destroy.sh
```

### Steps to set up Kubeternetes

- Change folder back to the root of the jetstream_kubespray repository,

```
# this is to ping the servers and make sure they are running

$ pip install -r requirements.txt
$ eval $(ssh-agent -s)
$ ssh-add ~/.ssh/id_rsa
$ ansible -i inventory/kubejetstream/hosts -m ping all

```

- Edit the file: `inventory/kubejetstream/group_vars/k8-cluster/k8-cluster.yml` at line 255 and include the floating IP of your master node.

Lastly, run

```
$ bash k8s_install.sh
```

### Steps to configure K8 on VM for Jenkins to work

```
$ ssh ubuntu@<ip_of_master>

# give kubectl access to ubuntu user
$ mkdir -p /home/$USER/.kube
$ cp -i /etc/kubernetes/admin.conf /home/$USER/.kube/config
$ chown $USER:$USER /home/$USER/.kube/config
```
