## is::ary($input)  Judge if the input is an array  
Open is.php in folder ./is  
```php
public static function ary($input) {
      return is_array($input);
    }
```  

***
## is::str($input)  Judge if the input is a string  
Open is.php in folder ./is  
```php
public static function str($input) {
      return gettype($input)==='string'?true:false;
    }
```  

***
## is::int($input)  Judge if the input is an integer
Open is.php in folder ./is  
```php
public static function int($input) {
      return gettype($input)==='integer'?true:false;
    }
```  
***
## is::float($input)  Judge if the input is a float
Open is.php in folder ./is  
```php
public static function float($input) {
      return is_float($input);
    }

```  
