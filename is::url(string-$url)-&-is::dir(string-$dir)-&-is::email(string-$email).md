## is::url(string $url)  check if any url is in the input string and return the url if ther are any. 

open file is.php in folder ./is  
```php 
public static function url(string $url){
      return filter_var($url, FILTER_VALIDATE_URL);
    }
```

***
## is::dir(string $url)  check if the input string has an directory and return the directory if there are any.

open file is.php in folder ./is  
```php 
public static function dir(string $dir){
      return file_exists($dir);
    }
```

***

## is::email(string $email)  check if the input string has an email and return the email if there are any.
open file is.php in folder ./is  
```php 
public static function email(string $email){
      return filter_var($email, FILTER_VALIDATE_EMAIL);
    }
```

