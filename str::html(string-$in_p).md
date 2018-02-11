## str::html(string $in_p)  Input a string and tranfomr it to html format  

***
open file str.php in folder ./str  
```php  
public static function html(string $in_p) {
      $pro=htmlspecialchars($in_p);
      $pro=preg_replace("/(\\r)+(\\n)+/","<br>",$pro);
      $pro=preg_replace("/(<br>){2,}/","<br><br>",$pro);
      $pro=str_replace(" ","&nbsp;",$pro);
      return preg_replace("/(&nbsp;){2,}/","&nbsp;&nbsp;",$pro);
    }
```  
**Description**: Function will check specific characters and change them to html characters to change the strng to html format. Then the function will return the html format string.  