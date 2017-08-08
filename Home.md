# Address Standards
### General Address
* ``AddressLine1 nvarchar(100)``  
* ``AddressLine2 nvarchar(100)``  
* ``AddressLine3 nvarchar(100)``   
* ``PostalCode nvarchar(20)`` 
* ``Province nvarchar(50)`` 
* ``County nvarchar(80)`` 

 
### City
* `` Name nvarchar(30)``  

### State
* `` Name nvarchar(50)``  

# Person Standards
* ``Title nvarchar(8)`` 
* ``Suffix nvarchar(10)``  
* ``FirstName nvarchar(60)``  
* ``LastName nvarchar(60)``   
* ``MiddleName nvarchar(60)``   
* ``DisplayName nvarchar(180)`` 
* ``EmailAddress nvarchar(120)`` 

# General Standards
* ``Name nvarchar(50)`` 
* ``Description nvarchar(256)`` 
* ``Notes nvarchar(512)`` 
* ``Percent decimal(8,4)`` 
* For big Amounts: ``Amount decimal(14,2)``, For General cases: ``Amount decimal(12,2)``
* ``Url nvarchar(1024)`` 
* ``email nvarchar(128)`` 