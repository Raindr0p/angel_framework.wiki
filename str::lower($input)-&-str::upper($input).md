## str::lower($input)  Change all strings in input to lower case  

open file str.php in folder ./str  
```php  
public static function lower($input) {
      if(is::ary($input)){
        return ary::map($input,function($key,$value){
          return strtolower($value);
        });
      }else{
        return strtolower($input);
      }
    }
```  
**Summary**: Function accepts a string and returns that string in lower case or accepts an array of strings and returns that array of strings in lower case.  

***
## str::upper($input)  Change all strings in input to lower case  

open file str.php in folder ./str  
```php  
public static function upper($input) {
      if(is::ary($input)){
        return ary::map($input,function($key,$value){
          return strtoupper($value);
        });
      }else{
        return strtoupper($input);
      }
    }
```  
**Summary**: Function accepts a string and returns that string in upper letters or accepts an array of strings and returns that array of strings in lower letters.  