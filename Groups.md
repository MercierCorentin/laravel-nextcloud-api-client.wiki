# Nextcloud group Api client
Based on [Nextcloud's group api documentation](https://docs.nextcloud.com/server/16/admin_manual/configuration_user/instruction_set_for_groups.html)
## Search Groups
```php
    /**
     * method to search/get nextcloud group 
     *
     * @param $search | string : string query 
     * @param $limit  | int    : number of max results
     * @param $offset | int    : offset for results
     * @return array [
     *    success: is success request
     *    message: comment message from nextcloud server
     *    response | MercierCorentin\Nextcloud\Response: response object with details of nextcloud answer
     *    ]
     * @throws MercierCorentin\Nextcloud\Exceptions\XMLParseException
     * @throws MercierCorentin\Nextcloud\Exceptions\CurlException
     */
    GroupApi::searchGroups(int $search, int $limit, int $offset);
```
## Create group
```php
    /**
     * method to create nextcloud group 
     *
     * @param $groupid | string
     * @return array [
     *    success: is success request
     *    message: comment message from nextcloud server
     *    response | MercierCorentin\Nextcloud\Response: response object with details of nextcloud answer
     *    ]
     * @throws MercierCorentin\Nextcloud\Exceptions\XMLParseException
     * @throws MercierCorentin\Nextcloud\Exceptions\CurlException
     */
    GroupApi::createGroup(string $groupid);
```
## Get group users
```php
    /**
     * method to get nextcloud group users
     *
     * @param $groupid | string
     * @return array [
     *    success: is success request
     *    message: comment message from nextcloud server
     *    users: array wich contains all group users
     *    response | MercierCorentin\Nextcloud\Response: response object with details of nextcloud answer
     *    ]
     * @throws MercierCorentin\Nextcloud\Exceptions\XMLParseException
     * @throws MercierCorentin\Nextcloud\Exceptions\CurlException
     */
    GroupApi::getGroupUsers(string $groupid);
```
## Get group subadmins
```php
    /**
     * method to get nextcloud group subadmins
     *
     * @param $groupid | string
     * @return array [
     *    success: is success request
     *    message: comment message from nextcloud server
     *    subadmins: array wich contains all group subadmins
     *    response | MercierCorentin\Nextcloud\Response: response object with details of nextcloud answer
     *    ]
     * @throws MercierCorentin\Nextcloud\Exceptions\XMLParseException
     * @throws MercierCorentin\Nextcloud\Exceptions\CurlException
     */
    GroupApi::getGroupSubadmins(string $groupid);
```
## Delete Group
```php
    /**
     * method to delete nextcloud group
     *
     * @param $groupid | string
     * @return array [
     *    success: is success request
     *    message: comment message from nextcloud server
     *    response | MercierCorentin\Nextcloud\Response: response object with details of nextcloud answer
     *    ]
     * @throws MercierCorentin\Nextcloud\Exceptions\XMLParseException
     * @throws MercierCorentin\Nextcloud\Exceptions\CurlException
     */
    GroupApi::deleteGroup(string $groupid);
```