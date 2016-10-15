## How to release a new version
* `npm run build.prod`
* `cd docker`
* `./build_nginx_shopping.sh X.Y.Z`
* `docker push tyoras/shopping_nginx:X.Y.Z`