0. Make sure the public ceph_key from here is loaded on your CloudLab account:
```
/proj/skyhook-PG0/keys/ceph_key.pub
```
1. Spin up your CloudLab instance with one of the `sky-<something>` profiles.
2. On each node, run this script:
```
bash /proj/skyhook-PG0/kat_stuff/postreqs.sh ;
```
3. Run the desired `skyhook-ansible` playbook.
```
cd skyhook-ansible/ansible ;
ansible-playbook -K -b exps/setup_playbook.yml -vvvv ; #runs setup only
#ansible-playbook -K -b exps/exp_raw_1mb.yml -vvvv ; #runs setup and then runs the exp_raw_1mb experiment.
```

*just fyi the skyhook-ansible repo is maintained here: `https://github.com/KDahlgren/skyhook-ansible.git`