Preferences is an simple way to work with SharedPreferences and Objects.


1. Initialize Preferences

    final Preferences prefs = new Preferences( activity.getSharedPreferences() );
 
2. Write an object

To serialize an Object it should be Serializable.

    public class MyPrefs implements Serializable { }
    
    MyPrefs entry = new MyPrefs();

Write an Object, use type/class as key:
    prefs.write(entry);


3. Read object

4. Object exists?
