# reverse_proxy
server foundation, this enbales docker services to (securely)connect with the interweb and domains.

Installation:
This readme uses the edwh tooling, the readme for that can be found here: 
https://github.com/educationwarehouse/edwh/blob/main/README.md

To install this on a server, we assume you have a fresh server or vps which has already executed ew remote.prepare-generic-server.
1. To install traefik using the ew tooling locally on the server: 
```
ew remote.install-omgeving -c educationwarehouse/reverse_proxy -i -o reverse_proxy 
```
To see what each option does, you can use ew help remote.install-omgeving. 

2. The setup should trigger automatically, this sets any variables which are predefined in the tasks.py with defaults and explanations. It also makes a deafult.toml which defines behaviour in the edwh tooling.

3. Run the container to make traefik work 
```
ew up
```

Traefik automatically requests certs using Letsencrypt and also renews them if possible, if it isn't possible, one should check logs using: 
```
ew logs
```

Traefik.yaml is where most custom configurations are defined, here you can add extra behaviour. 
More information about Traefik itself can be found here: https://doc.traefik.io/traefik/
The custom error page is shown when a site has no healthy container: stopped, still starting or unhealthy. Traefik then drops that container and the `fallback-errors` router in `error-pages/traefik.yml` serves the page. Keep `allowEmptyServices: false` in `traefik.yml`, otherwise Traefik answers 500 instead. This html can be editted from within the error pages folder.
The same page is shown when a backend is unreachable (502, 503, 504), see the `global-errors` middleware in `error-pages/traefik.yml`. Other 5xx responses, such as a 500 from an application, are left alone so applications keep their own error pages and JSON errors.

NOTE: 
For local certs (multipass, dedicated server behind tailescale etc.) uncomment line 78 in tasks.py --> # mk_certificate(c, domain)
