ary::map() mapping keys to values by given method <br/>
Open file ary.php in folder ./ary <br/>

`
public static function map(array $array, $method) {
      if(gettype($method)==='object'){
        foreach($array as $key=>$value) {
          $array[$key] = call_user_func_array($method,[$key,$value]);
        }
        return $array;
      }else{
        system::add_error('ary::map()','missing_function','second parameter must be a function object');
      }
    }
`


<br />
Summary: Function accepts an array& a method and returns an array containing mapped values. <br />
Description: Function put all keys and original values into the given method and sets the return values of the method as new values for the given array then returns the new array.<br />
Note: Function will output an error if the user does not give a valid method.<br />
