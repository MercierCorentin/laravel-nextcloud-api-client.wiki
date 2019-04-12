# Nextcloud app Api client
Based on [Nextcloud's app api documentation](https://docs.nextcloud.com/server/16/admin_manual/configuration_user/instruction_set_for_apps.html)

## Get list of apps 
```php
    /**
     * method to get nextcloud apps list 
     *
     * @param $appid | string : enabled or disabled
     * @return array [
     *    success: is success request
     *    message: comment message from nextcloud server
     *    response | MercierCorentin\Nextcloud\Response: response object with details of nextcloud answer
     *    ]
     * @throws MercierCorentin\Nextcloud\Exceptions\XMLParseException
     * @throws MercierCorentin\Nextcloud\Exceptions\CurlException
     */
    AppApi::getListApps(string $filter);
```
Be careful, filter must have `disabled` or `enabled` value. Otherwise the result will be empty.

## Get infos of an app
```php
    /**
     * method to get nextcloud app infos 
     *
     * @param $appid | string : app name 
     * @return array [
     *    success: is success request
     *    message: comment message from nextcloud server
     *    response | MercierCorentin\Nextcloud\Response: response object with details of nextcloud answer
     *    ]
     * @throws MercierCorentin\Nextcloud\Exceptions\XMLParseException
     * @throws MercierCorentin\Nextcloud\Exceptions\CurlException
     */
    AppApi::getAppInfos(string $appid);
```
## Enable app
```php
    /**
     * method to enable nextcloud app 
     *
     * @param $appid | string : app name 
     * @return array [
     *    success: is success request
     *    message: comment message from nextcloud server
     *    response | MercierCorentin\Nextcloud\Response: response object with details of nextcloud answer
     *    ]
     * @throws MercierCorentin\Nextcloud\Exceptions\XMLParseException
     * @throws MercierCorentin\Nextcloud\Exceptions\CurlException
     */
    AppApi::enableApp(string $appid);
```
## Disable app
```php
    /**
     * method to disable nextcloud app 
     *
     * @param $appid | string : app name 
     * @return array [
     *    success: is success request
     *    message: comment message from nextcloud server
     *    response | MercierCorentin\Nextcloud\Response: response object with details of nextcloud answer
     *    ]
     * @throws MercierCorentin\Nextcloud\Exceptions\XMLParseException
     * @throws MercierCorentin\Nextcloud\Exceptions\CurlException
     */
    AppApi::disableApp(string $appid);
```