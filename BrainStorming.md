# New features

## Nextcloud

* nextcloud/fpm + nginx + proxy + mariadb + letsencrypt: [docker-compose.yml](https://github.com/nextcloud/docker/blob/master/.examples/docker-compose/with-nginx-proxy/mariadb/fpm/docker-compose.yml)

## Security

* OAuth2 server: Google/Facebook/Twitter/...
* OAuth2 clients:  
 _ Nextcloud as OAuth2 client with [Social Login](https://github.com/zorn-v/nextcloud-social-login/blob/master/docs/sso/google.md)  
 _ Test your google configuration with this [simple javascript client](https://tests4geeks.com/blog/oauth2-javascript-tutorial/) (available as a PoC in [PiNanas/app/oauth2-google-webclient](/yscialom/pinanas/tree/poc/oauth2-google-client/app/oauth2-google-webclient)).