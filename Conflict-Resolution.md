There is a Table with name “**ModelElement**” in AX model database. In
this table we have few important fields as:

 

1\. **ElementType** : this field contains type  ID of data object like
for table fields its value will be 42 and for tables it will be 44.

2\. **AxId** : this field contains actual object ID value which create
conflicts among environments. We have to change this field value, e-g
for AccountNum field of CustTable it could be as 1.

3\. **ParentId** : this field contains parent object ID, like ID of the
table, whose field we are looking at, e-g for AccountNum field of
CustTable it could be as 77, which is table ID for CustTable.

 

***Actual process to resolve ID conflict***

 

1\. Get logged on to SQL Server Management Studio. Get connected to the
target AX environment model database and find “ModelElements” table.

2\. Open a new Query window and write following query in it and execute
it. Note: replace model database name with your target model database
name and ParentId value with target table ID.

This query will return all the fields with their Ids for the given table
ID sorted by field ID .

 

***SELECT
[ElementType],[RootHandle],[ParentHandle],[ElementHandle],[Name],[AxId],[ParentId],[Origin],[PartOfInheritance]***

***  FROM [MicrosoftDynamicsAX\_model].[dbo].[ModelElement]***

***  where [ModelElement].[ElementType] = 42 And
[ModelElement].[ParentId] = 101821 Order by [ModelElement].[AxId]***

 

3\. Get logged on to SQL Server Management Studio and get connected to
the source AX environment model database and find “ModelElements” table
and run the same query as above for the source table.

4\. Now by comparing both, you will find all the fields with conflicted
IDs in both environments.

5\. Open another new query window for target model database and write
following query in it and execute it.

 

***Update [MicrosoftDynamicsAX\_model].[dbo].[ModelElement]***

***               SET  [AxId] = 60039***

***  where [ModelElement].[ElementType] = 42 And
[ModelElement].[ParentId] = 101821***

***    And [ModelElement].[AxId] = 60036***

 

6\. Don’t forget to replace model database name and ParentId value in
above update query. ϑ

7\. Value used for **‘SET [AxId] = nnnn’ **will be value from source
model database for the same field.

8\. Value used for** ‘And [ModelElement].[AxId] = nnnn’ **will be current
ID in target model database for the target field.

9\. We need to do same for all the database objects which will have ID
conflicts.
