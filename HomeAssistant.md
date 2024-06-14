#Access home assistant using cloudflare zero trust tunnel

# Pre-req 
custom domain and cloudflare account

# Steps
Step 1 Log into cloudflare > go to Zero trust dashboard

Step 2 Go to Network > Tunnel and create a tunnel. You will need to enter name etc and it will provide you with a secret

Step3 Add the secret in home assistant cloudflare addon ( addon can be downloaded from https://github.com/brenner-tobias/addon-cloudflared)
