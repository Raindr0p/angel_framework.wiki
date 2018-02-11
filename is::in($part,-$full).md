## is::in($part, $full)  Check if $part is a part of $full  

***
open file is.php in folder ./is  
```php
public static function in($part,$full) {
      $flag = false;
      if(is::ary($full)){
        foreach ($full as $key=>$value) {
          if(is::regex($part)){
            if(preg_match($part,$value)){
              $flag = true;
            }
          }else{
            if(!(strpos($value,$part)===false)){
              $flag = true;
            }
          }
        }
      }else{
        if(is::regex($part)){
          if(preg_match($part,$full)){
            $flag = true;
          }
        }else{
          if(strpos($full,$part)!=false){
            $flag = true;
          }
        }
      }
      return $flag;
    }
```  
**Summary**: Function accepts two parameters and returns true if the first parameter is a part of the second parameter.  
**Description**: If $full is an array, function will loops over $full and check if $part is a part of a value in the array.  If $full is not an array and $part is a regular expression, function will check if $part and $full perform a regular expresssion match. If $full is not an array and $part is not a regular expression, function will assume they are strings and check if $part is a substring of $full.  