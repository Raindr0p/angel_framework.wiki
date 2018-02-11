##  ary::merge(array $array) Merge all subarrays into one array 
Open ary.php in folder ./ary  
```php
public static function merge(array $array) {
      return call_user_func_array('array_merge',$array);
    }
```
##  ary::size(array $array) Get the size of the array  
Open ary.php in folder ./ary  
```php
public static function size(array $array) {
      return sizeof($array);
    }
```

## ary::last(array $array) Get the value of the last element in array  
Open ary.php in folder ./ary  
```php
public static function last(array $array) {
        return array_values(array_slice($array, -1))[0];
    }
```