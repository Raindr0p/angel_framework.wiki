## ary::filter(array $array, $method)  Get elements that satisfy a given method from a given array.

***
Open file ary.php in folder ./build 
```php
public static function filter(array $array, $method) {
      if(gettype($method)==='object'){
        $out = [];
        foreach ($array as $key=>$value) {
          if(call_user_func_array($method,[$key,$value])){
            $out[$key] = $value;
          }
        }
        return $out;
      }else{
        system::add_error('ary::filter()','missing_function','second parameter must be a function object');
      }
    }
```
**Summary**:  Function accepts an array and a method then return an array  
**Description**:  Function inputs all keys and values from the given array into the given method then puts all the elements make the method return true into a new array.   
**Note**:  Function will output an error if the given method is invalid.   
  