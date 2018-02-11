## is::empty($in_p=null) Check if anything is empty  

***

open is.php in folder ./is  
```php
public static function empty($in_p=null) {
      $flag = false;
      if(is::ary($in_p)){
        if(array_key_exists('error',$in_p)){
          if($in_p['error'] === UPLOAD_ERR_NO_FILE){
            $flag = true;
          } //if $_FILES is empty
        }elseif(empty($in_p)){
          $flag = true; //if array as whole is empty
        }else{
          foreach ($in_p as $value) {
            if(empty($value)){
              $flag = true;
            }
          } //if array item is empty
        }
      }else{
        if(empty($in_p)){
          $flag = true;
        } //if str is empty
      }
      return $flag;
    }
```

**Summary**: Function accepts an array or a string and returns a boolean.  
**Description**: If the user inputs an array, function will check if $_FILES is empty, if array as whole is empty, and if any array item is empty. If the user inputs a string, function will check if the string is an empty string.  
**Note**: Function returns false if $in_p is not an array or a string. 