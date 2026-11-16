---
description: This document describes Binary String Functions and Operators in openGauss, covering topics such as String Operators, Other Binary String Functions.
keywords: [openGauss, Binary String Functions and Operators, SQL, String Operators, Other Binary String Functions]
---

# Binary String Functions and Operators<a name="EN-US_TOPIC_0289900418"></a>

## String Operators<a name="en-us_topic_0283137016_en-us_topic_0237121968_en-us_topic_0059778049_s48b25a0eb8364edc885d82ec73d3fdf5"></a>

SQL defines some string functions that use keywords, rather than commas, to separate arguments.

- octet\_length\(string\)

    Description: Specifies the number of bytes in a binary string.

    Return type: int

    Example:

    ```
    openGauss=# SELECT octet_length(E'jo\\000se'::bytea) AS RESULT;
     result
    --------
          5
    (1 row)
    ```

- overlay\(string placing string from int \[for int\]\)

    Description: Replaces substrings.

    Return type: bytea

    Example:

    ```
    openGauss=# SELECT overlay(E'Th\\000omas'::bytea placing E'\\002\\003'::bytea from 2 for 3) AS RESULT;
         result     
    ----------------
     \x5402036d6173
    (1 row)
    ```

- position\(substring in string\)

    Description: Specifies the location of a specified substring.

    Return type: int

    Example:

    ```
    openGauss=# SELECT position(E'\\000om'::bytea in E'Th\\000omas'::bytea) AS RESULT;
     result
    --------
          3
    (1 row)
    ```

- substring\(string \[from int\] \[for int\]\)

    Description: Truncates a substring.

    Return type: bytea

    Example:

    ```
    openGauss=# SELECT substring(E'Th\\000omas'::bytea from 2 for 3) AS RESULT; 
      result  
    ----------
     \x68006f
    (1 row)
    ```

- substr\(string, from int \[, for int\]\)

    Description: Truncates a substring.

    Return type: bytea

    Example:

    ```
    openGauss=# select substr(E'Th\\000omas'::bytea,2, 3) as result;
      result
    ----------
     \x68006f
    (1 row)
    ```

- trim\(\[both\] bytes from string\)

    Description: Removes the longest string containing only bytes from  **bytes**  from the start and end of  **string**.

    Return type: bytea

    Example:

    ```
    openGauss=# SELECT trim(E'\\000'::bytea from E'\\000Tom\\000'::bytea) AS RESULT;
      result  
    ----------
     \x546f6d
    (1 row)
    ```

## Other Binary String Functions<a name="en-us_topic_0283137016_en-us_topic_0237121968_en-us_topic_0059778049_s460ba3376a004239a3cc867b5466c5f5"></a>

openGauss provides common syntax used for calling functions.

- btrim\(string bytea,bytes bytea\)

    Description: Removes the longest string containing only bytes from  **bytes**  from the start and end of  **string**.

    Return type: bytea

    Example:

    ```
    openGauss=# SELECT btrim(E'\\000trim\\000'::bytea, E'\\000'::bytea) AS RESULT;
       result   
    ------------
     \x7472696d
    (1 row)
    ```

- get\_bit\(string, offset\)

    Description: Extracts bits from a string.

    Return type: int

    Example:

    ```
    openGauss=# SELECT get_bit(E'Th\\000omas'::bytea, 45) AS RESULT; 
     result
    --------
          1
    (1 row)
    ```

    >[!NOTE]NOTE
    >
    >The first argument, string, supports only the bit and bytea types.

- get\_byte\(string, offset\)

    Description: Extracts bytes from a string.

    Return type: int

    Example:

    ```
    openGauss=# SELECT get_byte(E'Th\\000omas'::bytea, 4) AS RESULT; 
     result
    --------
        109
    (1 row)
    ```

- set\_bit\(string,offset, newvalue\)

    Description: Sets bits in a string.

    Return type: bytea

    Example:

    ```
    openGauss=# SELECT set_bit(E'Th\\000omas'::bytea, 45, 0) AS RESULT; 
          result      
    ------------------
     \x5468006f6d4173
    (1 row)
    ```

    >[!NOTE]NOTE
    >
    >The first argument, string, supports only the bit and bytea types.

- set\_byte\(string,offset, newvalue\)

    Description: Sets bytes in a string.

    Return type: bytea

    Example:

    ```
    openGauss=# SELECT set_byte(E'Th\\000omas'::bytea, 4, 64) AS RESULT; 
          result      
    ------------------
     \x5468006f406173
    (1 row)
    ```
