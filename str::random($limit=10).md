## str::random($limit=10)    return a $limit length randomly made string  

***
open file str.php in folder ./str  
```php  
public static function random($limit=10) {
      $characters = 'ABCDEFGHIJKLMNOPQRSTUVWXYMZabcdefghijklmnopqrstuvwxyz';
      $string='';
      $max=strlen($characters)-1;
      for($i=0;$i<$limit;$i++){
        $string.=$characters[mt_rand(0,$max)];
      }
      return $string;
    }
```  
**Summary**: Function accepts a given length to make a string and returns a randomly made string.  
**Description**: Function will randomly choose $limit numbers(The default value of limit is 10) from capital letters A-Z and lower case a-z. Then function returns string that has a length of $limit.