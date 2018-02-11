## regex($input) check if the input matches a regular expression  

***

opens is.php in folder ./is  
```php  
public static function regex($input) {
      return @preg_match($input,'')!==false?true:false;
    }
```

**Summary**:  Function returns true if the input matches a regular expression and returns false if the input does not match a regular expression  