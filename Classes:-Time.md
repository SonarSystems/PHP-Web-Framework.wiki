# Time Class

This class provides functionality to handle time. The class methods are static so does not need an object for usage.

## Contents

1. <a href="#epochtodatetime">EpochToDateTime</a>
2. <a href="#converttoseconds">ConvertToSeconds</a>
3. <a href="#converttomilliseconds">ConvertToMilliseconds</a>
4. <a href="#addzero">AddZero</a>

<h2>EpochToDateTime</h2>

This method converts epoch time (in milliseconds) to a human readable format.

### Usage:

```
Sonar\Time::EpochToDateTime( $epoch, $type = "fulldatetime" );
```

**$epoch** is the epoch time in millisecond.<br /><br />
**$type** is the format type, by default it is fulldatetime.<br /><br />

### Format Types:

**fullDateTime**    returns in the format of   **Fri Jul 22 2016 10:41:50 GMT+0100 (BST)**
**fullTime**        returns in the format of   **10:41:50**
**fullDate**        returns in the format of   **22 July 2016**
**day**             returns in the format of   **22**
**month**           returns in the format of   **July**
**year**            returns in the format of   **2016**
**hour**            returns in the format of   **10**
**minute**        	returns in the format of   **41**
**second**          returns in the format of   **50**

<h2>ConvertToSeconds</h2>

This method converts a number time value to second.

### Usage:

```
Sonar\Time::ConvertToSeconds( $unit, $type );
```

**$unit** is the time value.<br /><br />
**$type** is the format type of the value being submitted.<br /><br />

### Format Types:

**minutes**    
**hours**      
**fullDate**   
**days**       
**weeks**      
**months**     
**years**

<h2>ConvertToMilliseconds</h2>

This method converts a number time value to milliseconds.

### Usage:

```
Sonar\Time::ConvertToMilliseconds( $unit, $type );
```

**$unit** is the time value.<br /><br />
**$type** is the format type of the value being submitted.<br /><br />

### Format Types:

**minutes**    
**hours**      
**fullDate**   
**days**       
**weeks**      
**months**     
**years**

<h2>AddZero</h2>

This method converts a value below 10 such as 9 to 09

### Usage:

```
Sonar\Time::AddZero( $number );
```

**$number** is the number to add a zero to.<br /><br />