### Create user:
```php
    /**
     * method to create nextcloud user
     *
     * @param $userid | string: username for create. must be unique.
     * @param $password | string: string, the required password for the new user
     * @param $displayName | string: the display name for the new user
     * @param $email | string: the email for the nex user, required if password empty
     * @param $groups | string: the groups for the new user
     * @param $subadmin | string: the groups in wich the new user is subadmin
     * @param $quota | string: quota for the new user
     * @param $language | string: language for the new user
     * @return array [
     *    success: is success request
     *    message: comment message from nextcloud server
     *    response | MercierCorentin\Nextcloud\Response: response object with details of nextcloud answer
     *    ]
     * @throws MercierCorentin\Nextcloud\Exceptions\XMLParseException
     * @throws MercierCorentin\Nextcloud\Exceptions\CurlException
     */
    UserApi::createUser(
        string $userid,     
        string $password = '',
        string $displayName = '',
        string $email = '',
        array  $groups = [],
        array  $subadmin = [],
        string $quota = '',
        string $language = ''
    ) 
```
### User list:
```php
    /**
     * method to get nextcloud user list
     *
     * @param $search | string: string to search users by userid
     * @param $limit | int
     * @param $offset | int
     * @return array [
     *    success: is success request
     *    message: comment message from nextcloud server
     *    users: array of userid's
     *    response | MercierCorentin\Nextcloud\Response: response object with details of nextcloud answer
     *    ]
     * @throws MercierCorentin\Nextcloud\Exceptions\XMLParseException
     * @throws MercierCorentin\Nextcloud\Exceptions\CurlException
     */
    UserApi::getUserList(string $search = '', int $limit = 0, int $offset = 0);
```
## Get user infos
```php
    /**
     * method to get nextcloud user infos
     *
     * @param $userid | string
     * @return array [
     *    success: is success request
     *    message: comment message from nextcloud server
     *    infos: array with user infos
     *    response | MercierCorentin\Nextcloud\Response: response object with details of nextcloud answer
     *    ]
     * @throws MercierCorentin\Nextcloud\Exceptions\XMLParseException
     * @throws MercierCorentin\Nextcloud\Exceptions\CurlException
     */
    UserApi::getUserInfos(string $userid);
```
### Edit user param:
```php
    /**
     * method to edit nextcloud user parameters
     *
     * @param $userid | string
     * @param $key | string: parameter to edit (email | quota | displayname | phone | address | website | twitter |password)
     * @param $value | string
     * @return array [
     *    success: is success request
     *    message: comment message from nextcloud server
     *    response | MercierCorentin\Nextcloud\Response: response object with details of nextcloud answer
     *    ]
     * @throws MercierCorentin\Nextcloud\Exceptions\XMLParseException
     * @throws MercierCorentin\Nextcloud\Exceptions\CurlException
     */
    UserApi::editUser($username,$key,$value);
```
Possible keys:
- email
- quota
- displayname
- phone
- address
- website
- twitter
- password
## disable User 
```php
    /**
     * method to disable nextcloud user
     *
     * @param $userid | string
     * @return array [
     *    success: is success request
     *    message: comment message from nextcloud server
     *    response | MercierCorentin\Nextcloud\Response: response object with details of nextcloud answer
     *    ]
     * @throws MercierCorentin\Nextcloud\Exceptions\XMLParseException
     * @throws MercierCorentin\Nextcloud\Exceptions\CurlException
     */
    UserApi::disableUser(string $userid)
```
## Enable user
```php
    /**
     * method to enable nextcloud user
     *
     * @param $userid | string
     * @return array [
     *    success: is success request
     *    message: comment message from nextcloud server
     *    response | MercierCorentin\Nextcloud\Response: response object with details of nextcloud answer
     *    ]
     * @throws MercierCorentin\Nextcloud\Exceptions\XMLParseException
     * @throws MercierCorentin\Nextcloud\Exceptions\CurlException
     */
    UserApi::enableUser(string $userid)
```
## Delete user
```php
    /**
     * method to delete nextcloud user
     *
     * @param $userid | string
     * @return array [
     *    success: is success request
     *    message: comment message from nextcloud server
     *    response | MercierCorentin\Nextcloud\Response: response object with details of nextcloud answer
     *    ]
     * @throws MercierCorentin\Nextcloud\Exceptions\XMLParseException
     * @throws MercierCorentin\Nextcloud\Exceptions\CurlException
     */
    UserApi::deleteUser(string $userid)
```

### Resend welcome email
```php
NextcloudApi::welcome($username);
```

