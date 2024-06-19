#Access home assistant using cloudflare zero trust tunnel

# Pre-req 
custom domain and cloudflare account

# Steps
Step 1 Log into cloudflare > go to Zero trust dashboard

Step 2 Go to Network > Tunnel and create a tunnel. You will need to enter name etc and it will provide you with a secret

Step 3 Add the secret in home assistant cloudflare addon ( addon can be downloaded from https://github.com/brenner-tobias/addon-cloudflared)
Note: the public names match on cloudflare and home assistant. Also for cloudflare service use this format : http://homeip:8123

Step 4 Go to Cloudflare’s dashboard, Zero Trust > Access > Access Groups. Create a new group, named whatever you like. I used “Google Assistant IPs”.
Google Assistant Source IPs (subject to change)
66.249.80.0/29
108.177.0.0/17
192.178.0.0/15
66.102.0.0/20
74.125.0.0/16

Step 5 Go to SSL > Origin server and generate SSL certificate, add the certificate to homeassistant (Nginx addon) 
