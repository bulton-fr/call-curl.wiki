The CurlCall class implement many method. This is the list : 

* [Constructor](#constructor)
* [setUrl](#seturl)
* [getUrl](#geturl)
* [setDatas](#setdatas)
* [getDatas](#getdatas)
* [setHttpMethod](#sethttpmethod)
* [setDebug](#setdebug)
* [setCheckSSL](#setcheckssl)
* [getCurlReturnDatas](#getcurlreturndatas)
* [getCurlCallInfos](#getcurlcallinfos)
* [runCall](#runcall)


#Constructor
```php
public function __construct(&$parserOutput = null, &$parserInput = null)
```
##Parameters
`$parserOutput` parse data to send.
`$parserInput` parse data receive.

If no parser is define, so CurlCall use `DefaultParser`.

If a parser is define, it's must be a object instance.

All parser must implement the `\bultonFr\CallCurl\Parser` interface.

## Exception
If the php-curl lib is not enable. Check with `curl_init()` function exist.

#setUrl
```php
public function setUrl($url)
```
Define the url to call.
## Parameter
(string) `$url` : The url to call
## Return
(object) The current instance of CurlCall
## Exception
If `$url` is not a string

#getUrl
```php
public function getUrl()
```
Get the current url defined
## Return
(string) The url defined for the call

#setDatas
```php
public function setDatas($datas)
```
Define the datas to send with the call.
## Parameter
(mixed) `$datas` : Datas to send
## Return
(object) The current instance of CurlCall

#getDatas
```php
public function getDatas()
```
Get the current datas declared to send with the call
## Return
(mixed) Datas send with the call

#setHttpMethod
```php
public function setHttpMethod($method)
```
Define the http method to use for the call
## Parameter
(string) `$method` : The http method to use
## Return
(object) The current instance of CurlCall
## Exception
If `$method` is not a string

#setDebug
```php
public function setDebug($debug)
```
Define if we active the debug mode for obtains more information in call return
## Parameter
(boolean) `$debug` : The value of debug mode
## Return
(object) The current instance of CurlCall
## Exception
If `$debug` is not a boolean

#setCheckSSL
```php
public function setCheckSSL($checkSSL)
```
Define if we disabled the ssl certificate check during the curl call.
## Parameter
(boolean) `$checkSSL` : True for enable check, false to disable check.
## Return
(object) The current instance of CurlCall
## Exception
If `$checkSSL` is not a boolean

#getCurlReturnDatas
```php
public function getCurlReturnDatas()
```
Get the datas receive from the curl call, after they're formating by parser.
## Return
(mixed) Datas receive and formated

#getCurlCallInfos
```php
public function getCurlCallInfos()
```
Get the informations about the curl call. It's the return of `curl_getinfo` function.
## Return
(array) Informations about the call

#runCall
```php
public function runCall()
```
Format datas to send, run the curl call and format datas receive from call.
## Return
(mixed) Datas receive and formated