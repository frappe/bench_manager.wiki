```
#!/bin/bash

sudo service nginx stop
sudo service supervisor stop
rm config/nginx.conf
rm config/supervisor.conf
tmp=$(mktemp)
cat sites/common_site_config.json | jq '.serve_default_site= false' > "$tmp" && mv "$tmp" sites/common_site_config.json
tmp=$(mktemp)
cat sites/common_site_config.json | jq '.restart_supervisor_on_update= false' > "$tmp" && mv "$tmp" sites/common_site_config.json
```