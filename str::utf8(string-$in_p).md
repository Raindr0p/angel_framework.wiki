## str::utf8(string $in_p)  change the input string to html format and return the new string  

***
open file str.php in folder ./str  
```php 
public static function utf8(string $in_p) {
      $value = str_replace("<br>","\n",$in_p);
      return str_replace("&nbsp;"," ",$in_p);
    }
``` 