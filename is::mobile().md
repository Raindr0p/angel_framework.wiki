## is::mobile()   Check the user's agent is a computer or a mobile phone.  

***
open file is.php in folder ./is  
```php  
public static function mobile() {
      $agent = strtolower(user::agent());
      return strpos($agent, 'mobile') || strpos($agent, 'android') || strpos($agent, 'iphone');
    }
```
**Description**: Function transform the user's agent string into lower letters then check if it contains 'mobile', 'android', or 'phone' to determine what agent the user is using. 