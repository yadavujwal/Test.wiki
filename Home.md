DECLARE
   l_json   JSON_OBJECT_T;
   l_keys   JSON_KEY_LIST;
   l_key    VARCHAR2(4000);
   l_value  VARCHAR2(4000);
BEGIN
   -- Assuming the json_column has valid JSON data
   FOR rec IN (SELECT json_column FROM your_table) LOOP
      -- Parse the JSON object
      l_json := JSON_OBJECT_T(rec.json_column);
      
      -- Get all keys from the JSON object
      l_keys := l_json.get_keys;
   
      -- Loop through each key and print the key and corresponding value
      FOR i IN 1 .. l_keys.COUNT LOOP
         l_key := l_keys(i);
         l_value := l_json.get_string(l_key);
         DBMS_OUTPUT.PUT_LINE('Key: ' || l_key || ' Value: ' || l_value);
      END LOOP;
   END LOOP;
END;