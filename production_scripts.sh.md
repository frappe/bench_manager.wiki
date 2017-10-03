```
#!/bin/bash
sudo pkill node
sudo service nginx start 
sudo service supervisor start
printf "y\ny" | sudo -S bench setup production frappe
echo 'y' | bench setup supervisor
bench restart
echo "Refresh your browser now !"
```