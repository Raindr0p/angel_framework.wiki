## ary::flat(array $array)  Put all values in subarrays and values in the given array into one array.

***  
Open ary.php in folder ./ary  
```php
public static function flat(array $array) {
      $out = [];
      foreach($array as $key=>$value) {
        if(is_array($value)){
          $out = array_merge($out,self::flat($value));
        }else{
          $out[] = $value;
        }
      }
      return $out;
    }
```
**Summary**: Accepts an array and returns an array.  
**Description**: Put all the values in the given array and the values in the subarrays together into one array. Then the function returns the new array. Subarrays will not exists in the returned array.  


