**Use to test mysql code before commits**:

Connect to vagrant virtual machine

0. From code repository (eg fastpic)
```bash
Cd path/to/code/repository
```

1. Ensure the vagrant machine is running
```bash
vagrant up
```

2. Connect to vagrant through secure shell protocol
```bash
vagrant ssh
```

3. Change to the working directory
```
cd /var/www/html
```

# Load schema.sql into database

1. Connect to vagrant virtual machine

2. execute file with mysql
```bash
mysql -pvagrant -uvagrant < schema.sql

