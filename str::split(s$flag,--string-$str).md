## str::split($flag,  string $str)  split $str by $flag  

***
open file str.php in folder str.php  
``` php
public static function split($flag,string $str) {
      return explode($flag,$str);
    }
```  
**Description**: Function splits $string by $flag and returns an arrray containing the splitted substrings.