10.21.168.209
[test]
10.21.168.183
[nginx]
10.21.168.183 ansible_ssh_port=5022 ansible_ssh_pass=test123
10.21.168.213 ansible_ssh_port=22 ansible_ssh_pass=redhat 
[any]
10.21.168.[212:213]

[mfs:children]
mfs_master
mfs_slave

[mfs_master]
10.21.168.212

[mfs_slave]
10.21.168.213