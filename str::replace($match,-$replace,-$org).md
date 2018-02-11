## str::replace($match, $replace, $org)  replace $match by $replace in $org  

***
open file str.php in folder str.php  
```php  
public static function replace($match,$replace,$org){
      if(is::regex($match)){
        return preg_replace($match,$replace,$org);
      }else{
        return str_replace($match,$replace,$org);
      }
    }
```  
**Description**: The function will replace all the $match in org and replace them with $org. $match can be a regular expression or a string. Function will return a replaced string. 