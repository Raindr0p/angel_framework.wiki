## str::cut(string $in_p, $limit)  cut the given string and return the new string containing the first $limit characters  

***
open file str.php in folder ./str  
```php 
public static function cut(string $in_p,$limit) {
      return mb_substr($in_p,0,$limit,'UTF-8');
    }
```