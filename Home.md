## Getting the NANA DB Up & Running

1.  Clone the NANA repo to your userspace  
    at your command prompt:  `git clone https://github.com/BethanyG/NANA.git`  
  
2.  Download and install postgres  
    [*Instructions for Windows*](https://www.postgresql.org/download/windows/) ||  [*Instructions for Mac*](https://gist.github.com/sgnl/609557ebacd3378f3b72) || [*Instructions for Linux*](https://wiki.postgresql.org/wiki/Detailed_installation_guides) || [*Instructions for Windows w/o Admin Privileges*](https://dba.stackexchange.com/questions/30722/privileges-required-to-install-postgresql)  
  
3.  Start the postgres server  
    [*Windows*](https://stackoverflow.com/questions/36629963/how-to-start-postgresql-on-windows) || [*Mac*](https://stackoverflow.com/questions/7975556/how-to-start-postgresql-server-on-mac-os-x) || [*Linux*](http://suite.opengeo.org/docs/latest/dataadmin/pgGettingStarted/firstconnect.html)  
  
4.  Create a USDA_Nutrition db & DB user  
    at your command prompt:  
    `createdb -O USDA_Nutrition <_your selected username here_>`  
  
5.  Login to psql  
    at your command prompt:  
    `psql USDA_Nutrition`  (prompt should change to _**USDA_Nutrition=#**_)

6.  Run Table Create Script  
    at `USDA_Nutrition=#` prompt:
    
    **Mac:** \i <_path to where the repo is_>/NANA/db/USDA_data_files/sr27asc/USDA_create_table_script.sql  
    **Windows:** \i '<_path to where the repo is_>/NANA/db/USDA_data_files/sr27asc/USDA_create_table_script.sql'
    
    *Note: On Windows, surround your path with single-quotes and use forward-slashes, not back-slashes.*

7.  Verify table create  
    at `USDA_Nutrition=#` prompt:  **\d**  
    should print:

     Schema |               Name               |   Type   |     Owner     
     -------|----------------------------------|----------|-------------
     public | data_derivation_codes            | table    | yourusername
     public | food_descriptions                | table    | yourusername
     public | food_group_descriptions          | table    | yourusername
     public | footnotes                        | table    | yourusername
     public | langual_factor_descriptions      | table    | yourusername
     public | langual_factors                  | table    | yourusername
     public | langual_factors_langual_id_seq   | sequence | yourusername
     public | nutrient_data                    | table    | yourusername
     public | nutrient_data_food_nutrient_seq  | sequence | yourusername
     public | nutrient_definitions             | table    | yourusername
     public | source_codes                     | table    | yourusername
     public | sources_of_data                  | table    | yourusername
     public | sources_of_data_link             | table    | yourusername
     public | sources_of_data_link_link_id_seq | sequence | yourusername
     public | user_nutrients                   | table    | yourusername
     public | weights                          | table    | yourusername
     public | weights_weight_id_seq            | sequence | yourusername
     (17 rows)  
  
8.  Prepare Data Import Script  

    * open **NANA/db/USDA_data_files/sr27asc/USDA_data_import_script.sql**  
    * change all _**db/USDA_data_files/sr27asc/**_ references to reflect the **full path** to where you cloned NANA.  
       **e.g.**  _'db/USDA_data_files/sr27asc'_ to  _**'C:/Users/mruser/NANA**/db/USDA_data_files/sr27asc'_  
    * Save file. 


9.  Run Data Import Script  
    at `USDA_Nutrition=#` prompt:  
    
    **Mac:** \i <_path to where the repo is_>/NANA/db/USDA_data_files/sr27asc/USDA_data_import_script.sql   
    **Windows:** \i '<_path to where the repo is_>/NANA/db/USDA_data_files/sr27asc/USDA_data_import_script.sql'

10.  Verify data import  
     at `USDA_Nutrition=#` prompt: **select * from food_group_descriptions limit 10;**  
     should print:

     fdgrp_cd  |         fdgrp_desc          
     ----------|-----------------------------
      0100     | Dairy and Egg Products
      0200     | Spices and Herbs
      0300     | Baby Foods
      0400     | Fats and Oils
      0500     | Poultry Products
      0600     | Soups, Sauces, and Gravies
      0700     | Sausages and Luncheon Meats
      0800     | Breakfast Cereals
      0900     | Fruits and Fruit Juices
      1000     | Pork Products
      (10 rows)  



