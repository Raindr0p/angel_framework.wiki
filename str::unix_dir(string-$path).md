## str::unix_dir(string $path)  Change a unix path to a windows path  

***
open file str.php in folder ./str  
```php  
public static function unix_dir(string $path){
      $path = str_replace( '\\', '/', $path );
      $path = preg_replace( '|(?<=.)/+|', '/', $path );
      if ( ':' === substr( $path, 1, 1 ) ) {
          $path = ucfirst( $path );
      }
      return $path;
    }
```  
**Summary**:  Function accepts a unix path and returns an equavalent windows path.  
**Description**: Function seeks for specific characters in unix path and replace them with equavalent characters in windows path. Then returns the modified path.