# imanidavid-plsql_pdb_and_oem_manipulation_david_imani_nzeyimana
imanidavid/plsql_pdb_and_oem_manipulation

## Imani Nzeyimana David
## Id: 27896
## PL/SQL Assignment – PDB Creation, Deletion & OEM Configuration
### Overview:
This project demonstrates the use of Oracle Multitenant Architecture by:
1. Creating a new Pluggable Database (PDB).
2. Creating and then deleting another PDB.
3. Configuring Oracle Enterprise Manager (OEM) and verifying database status.
## Tasks:
## Task 1: Create a New PDB
* PDB Name: da_pdb_27896
* Admin User: david_plsqlauca_27896
* Password: (simple password chosen for the lab)

* command used:

CREATE PLUGGABLE DATABASE da_pdb_27896 
ADMIN USER pdb_admin IDENTIFIED BY Oracle123 
FILE_NAME_CONVERT = ( 
'C:\ORACLE21C\ORADATA\ORCL\PDBSEED\', 
'C:\ORACLE21C\ORADATA\ORCL\da_pdb_27896\' 
);
ALTER PLUGGABLE DATABASE da_pdb_27896 OPEN;
ALTER PLUGGABLE DATABASE da_pdb_27896 SAVE STATE;

## Task 2:
* New pdb name: da_to_delete_pdb_27896
* Commands:
* Creating:

CREATE PLUGGABLE DATABASE da_to_delete_pdb_27896
    ADMIN USER temp_admin IDENTIFIED BY **********
    FILE_NAME_CONVERT = (
       'C:\ORACLE21C\ORADATA\ORCL\PDBSEED\', 'C:\ORACLE21C\ORADATA\ORCL\da_to_delete_pdb_27896\'
    );

* Deleting:

** ALTER PLUGGABLE DATABASE da_to_delete_pdb_27896 CLOSE IMMEDIATE;
** DROP PLUGGABLE DATABASE da_to_delete_pdb_27896 INCLUDING DATAFILES;

## Task 3: Oracle Enterprise Manager (OEM)

OEM port enabled using:
EXEC DBMS_XDB_CONFIG.SETHTTPSPORT(5500);
Accessed via:  https://localhost:5500/em

Issues Encountered & Solutions

- SSL Browser Warning (“Your connection is not private”)
  ➝ Bypassed by selecting Advanced → Proceed to localhost.
Conclusion
All tasks were successfully completed:
- A main PDB (da_pdb_27896) was created and configured for coursework.
- A temporary PDB (da_to_delete_pdb_27896) was created and dropped.
- Oracle Enterprise Manager was enabled and verified.




