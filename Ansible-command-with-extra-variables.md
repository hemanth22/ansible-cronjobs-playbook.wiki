## Ansible command with extra variables


```
ansible-playbook -i "${option.hosts}," /vagrant/ansible_testrun/main.yaml -e CHANGE_ID=${option.CHANGE_ID} -e CRON_MINUTE=${option.CRON_MINUTE} -e CRON_HOUR=${option.CRON_HOUR} -e CRON_DAY=${option.CRON_DAY} -e CRON_MONTH=${option.CRON_MONTH} -e CRON_WEEKDAY=${option.CRON_WEEKDAY} -e CRON_USER=${option.CRON_USER} -e CRON_JOB=${option.CRON_JOB} -e CRON_JOBNAME=${option.CRON_JOBNAME} --extra-vars "ansible_python_interpreter=/usr/bin/python3" --tags deploy,deploy_uvt,rollback,rollback_uvt
```

Options
```
${option.CHANGE_ID}
${option.CRON_MINUTE}
${option.CRON_HOUR}
${option.CRON_DAY}
${option.CRON_MONTH}
${option.CRON_WEEKDAY}
${option.CRON_USER}
${option.CRON_JOB}
${option.CRON_JOBNAME}
```

RunDeck


```
ansible-playbook -i "${option.hosts}," /vagrant/ansible_testrun/main.yaml -e CHANGE_ID=${option.CHANGE_ID} -e CRON_MINUTE=${option.CRON_MINUTE} -e CRON_HOUR=${option.CRON_HOUR} -e CRON_DAY=${option.CRON_DAY} -e CRON_MONTH=${option.CRON_MONTH} -e CRON_WEEKDAY=${option.CRON_WEEKDAY} -e CRON_USER=${option.CRON_USER} -e CRON_JOB=${option.CRON_JOB} -e CRON_JOBNAME=${option.CRON_JOBNAME} --tags deploy
```

## Working rundeck command

```
ansible-playbook -i "${option.hosts}," /vagrant/ansible_testrun/main.yaml -e CHANGE_ID=${option.CHANGE_ID} -e CRON_MINUTE=${option.CRON_MINUTE} -e CRON_HOUR=${option.CRON_HOUR} -e CRON_DAY=${option.CRON_DAY} -e CRON_MONTH=${option.CRON_MONTH} -e CRON_WEEKDAY=${option.CRON_WEEKDAY} -e CRON_USER=${option.CRON_USER} -e CRON_JOB="${option.CRON_JOB}" -e CRON_JOBNAME="${option.CRON_JOBNAME}" --tags deploy
```

```
ansible-playbook -i "${option.hosts}," /vagrant/ansible_testrun/main.yaml -e CHANGE_ID=${option.CHANGE_ID} -e CRON_MINUTE=${option.CRON_MINUTE} -e CRON_HOUR=${option.CRON_HOUR} -e CRON_DAY=${option.CRON_DAY} -e CRON_MONTH=${option.CRON_MONTH} -e CRON_WEEKDAY=${option.CRON_WEEKDAY} -e CRON_USER=${option.CRON_USER} -e CRON_JOB="${option.CRON_JOB}" -e CRON_JOBNAME="${option.CRON_JOBNAME}" --tags rollback
```
