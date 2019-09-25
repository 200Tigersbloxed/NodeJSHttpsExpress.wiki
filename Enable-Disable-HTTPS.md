# What if I want to enable or disable HTTPS?
## As of v1.0.2
1) Open conf.json
2) Find enablehttps
3) Set to true to enable, false to disable.
# Can I disable HTTP and only have HTTPS
I don't plan on making this a feature. If you mean you want to enforce HTTPS, then set a page rule with [cloudflare](https://www.cloudflare.com/).