Sometimes the nginx in http-only-nginx UNSAFE mode, does not want to stop.  
Try `docker-compose exec nginx nginx -s stop` and wait a breath, then `docker-compose down`.

Sometimes previous builds will interfere with a re-build of fastapi and its SQLmodels. If rebuilding, best to clear everything out from the before, with tools such as `docker system prune` etc.

When switching modes between SANDBOX, UNSAFE, and PRODUCTION docker will sometimes keep the old values of the .env file, even after you've updated it. First re-build with no cache. Then use `--build` as you go up. Reload your server.