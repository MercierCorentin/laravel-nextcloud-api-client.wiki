# Nextcloud User provisionning API client
Forked from [MasterZero/laravel-nextcloud-user-management](https://github.com/MasterZero/laravel-nextcloud-user-management).

The rest is based on [Nextcloud provisionning API](https://docs.nextcloud.com/server/16/admin_manual/configuration_user/user_provisioning_api.html) doc and Nextcloud source code. 
When the documentation had some lacks, I submited PR:
-  [User creation PR](https://github.com/nextcloud/documentation/pull/1373)

## Organization
This API client is divided in three parts:
- [UserApi](https://github.com/MercierCorentin/laravel-nextcloud-api-client/wiki/Users) 
- [AppApi](https://github.com/MercierCorentin/laravel-nextcloud-api-client/wiki/Apps)
- [GroupApi](https://github.com/MercierCorentin/laravel-nextcloud-api-client/wiki/Groups)

## Setup
1. Use following command in your terminal to install this library. (Currently the library is in development mode):
```bash
composer require MercierCorentin/nextcloud dev-master
```

2. Create `config/nextcloud.php` with content:

```php

return [
    'login'=> env('NEXTCLOUD_LOGIN', 'admin'),
    'password'=> env('NEXTCLOUD_PASSWORD', '12345678'),
    'baseUrl'=> env('NEXTCLOUD_BASEURL', 'http://localhost'),
];

```

3. Add these params to `.env` (recommended):

```sh
NEXTCLOUD_LOGIN=admin
NEXTCLOUD_PASSWORD=12345678
NEXTCLOUD_BASEURL=http://localhost

```

4. Update Aliases and providers for subpart needed ([User](https://github.com/MercierCorentin/laravel-nextcloud-api-client/wiki/Users), [App](https://github.com/MercierCorentin/laravel-nextcloud-api-client/wiki/Apps), [Group](https://github.com/MercierCorentin/laravel-nextcloud-api-client/wiki/Groups)).

# Exceptions

```php

use MercierCorentin\Nextcloud\Exceptions\XMLParseException;
use MercierCorentin\Nextcloud\Exceptions\CurlException;

// ... 

try {
    // reqeust to API
    UserApi::editUser('rabbit','quota', '200 MB');
} catch (XMLParseException $e) {
    // bad nextcloud answer
} catch (CurlException $e) {
    // bad connection
} catch (\Exception $e) {
    // bad something else
}

```


# multi-server usage

```php
// Exaple for UserApi
use MercierCorentin\Nextcloud\User\UserApi;

// ... 
// 
$api = new UserApi([
    'baseUrl' => 'http://develop.localhost:3500',
    'login' => 'admin',
    'password' => '12345678',
    'sslVerify' => false,


    // use default value
    // 'apiPath' => 'custom/path/to/api.php', 
    // 'userPath' => '',
    // 'enablePath' => '',
    // 'disablePath' => '',
]);


$api->createUser( 'dummy', 'azerty');

```