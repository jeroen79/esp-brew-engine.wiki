The web interface is normally included, but if you make changes to it, it needs to be rebuild and added to the flash.

To update the web build:

```bash
cd web
yarn install
yarn build
cd ..
./updateweb.sh
```