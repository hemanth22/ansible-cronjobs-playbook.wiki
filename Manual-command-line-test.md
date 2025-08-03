## Manual command line test

```
ansible-playbook -vvvvv -i "uat1" /vagrant/ansible_testrun/main.yaml  -e "CHANGE_ID=CHG123456788" -e "CRON_MINUTE=*" -e "CRON_HOUR=*" -e "CRON_DAY=*" -e "CRON_MONTH=*" -e "CRON_WEEKDAY=*" -e "CRON_USER=rundeck" -e "CRON_JOB='/usr/bin/date >> /tmp/date_log2.txt'" -e "CRON_JOBNAME='Log current date every minute'" --tags deploy
```

```
ansible-playbook -vvvvv -i "uat1" /vagrant/ansible_testrun/main.yaml  -e "CHANGE_ID=CHG123456788" -e "CRON_MINUTE=*" -e "CRON_HOUR=*" -e "CRON_DAY=*" -e "CRON_MONTH=*" -e "CRON_WEEKDAY=*" -e "CRON_USER=rundeck" -e "CRON_JOB='/usr/bin/date >> /tmp/date_log2.txt'" -e "CRON_JOBNAME='Log current date every minute'" --tags rollback
```