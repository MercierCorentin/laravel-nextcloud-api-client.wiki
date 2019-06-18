# Tests of the laravel provisionning API client

This is a really quick documentation. Further details are coming soon.

## Run the tests 
### Preparation
Install an empty nextcloud instance on your server.
Then run on a remote computer:

```bash
git clone https://github.com/MercierCorentin/laravel-nextcloud-api-client.git
cd laravel-nextcloud-api-client
cp phpunit.xml.example phpunit.xml
```

Fill `phpunit.xml` file with the environnement variables at the end:

```xml
<php>
    <env name="NEXTCLOUD_LOGIN" value=""/>
    <env name="NEXTCLOUD_PASSWORD" value=""/>
    <env name="NEXTCLOUD_BASEURL" value=""/>
</php>
```

### Run 

Then run these groups of tests in this order.

```bash
./vendor/bin/phpunit --group creation
./vendor/bin/phpunit --group no_modif
./vendor/bin/phpunit --group modif
./vendor/bin/phpunit --group delete
```

