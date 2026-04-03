

MongoDb is the database which stores the data In JSON format called BSON, It is also a document base database. Where we store the data in collection and the stored data is called document.

Also In document the data is stored in the form of key : Value pairs and the Mongo DB is shameless Databases where we can store any kind of data.

For example :-

		`{
			name:"Aarav",
			Age:20,
			Skills:"QA and Devops"
		};`


SQL vs MongoDb

1. SQL uses rational database to store the data, On other hand MongoDB uses non-rational database.

2. SQL database uses table format so we can apply the joins to connect the databases, On the other hand in MongoDb we can use many alternatives like `$update`,`$updateMany` to update the table and add the data whatever we need or also we can use `$lookup` to join the multiple documents.

3. Also in MongoDb there is a operator `$group` which groups the doc acc to the conditions which makes the things easier also we can make the data more clear with the help of `$project`,  projections and function/method `pretty()`.

----------------------

# Installation of MongoDb

To download MongoDb we have to install 2 things
1. Install MongoDb Shell (MSI version for windows)
2. Install MongoDb Compass - That is the GUI of the database we can connect and see the collections, databases, and we can perform many operation by that too.

After installing the MongoDb shell we have to verify that our MongoDb server is started or not if not than start it

After that run the mongosh shell and type `mongodb://localhost:27017` to run the mongo server.

and after that open the GUI (MongoDb Compass) and connect the database with it.

-----------

# Some Basic Commands of MongoDb

At first you will see the terminal which is looks like this -

![!\[\[Pasted image 20260327101549.png|696\]\]](<Images/Pasted image 20260327101549.png>)

And  at initial you can write these commands -
1. `show dbs` - This command will show all the databases present in the mongo server 27017 
2. `use Test1` - Now this command works in two ways it's main work is to use the database which named as Test1 but if the database doesn't exist than it will create the database first and then it will switch to it.
3. `db.createCollection("Students")` - This will create the collection named Students in the database.
4. `show collections` - To verify that our collection is created or not.
5. `db.Students.find()` - This is the find command, when we insert the data in the collection then we can use this command to check whether the data is inserted or not.

---------
# CRUD Options 

**C** - Create (`$insertOne`and `$insertMany`)
**R** - Read (`$find`and `$findMany`)
**U** - Update (`$updateOne`and `$updateMany`)
**D** - Delete (`$deleteOne`and `$deleteMany` )

1.  **Create Operator** - To insert/Create the data and insert it into the collection.

	Syntax -
		
		`db.Students.insertOne({_id:1,name:"Aarav",age:20})`

	This is the `insertOne` command to insert the single data to the collection. Nut if we want to insert the multiple data at the same time than we can use 

		`db.Students.insertMany([{_id:1,name:"Aarav",age:20},                                     {_id:2,name:"Kabir",age:22}])`

	Now in insert operator we can add many things like we can add the array, nested document and nested array document too like

	This is the array -
	
		`db.Students.insertOne({name:"Aarav",age:21,hobbies:['Anime','Reading Books']})`

	This is the doc -

		`db.Students.insertOne({name:"Aarav",age:21,Marks:                                        {Math:88,Science:90,English:85}})`

	This is the mixture of array and the doc -

		`db.students.insertOne({name:"Aarav",age:21,hobbies:                                      [{name:"Coding",level:"Advanced"},{name:"Gaming",level:"Intermediate"}]})`

2. **Read Operator** - This is to read the data from the collections 

	Syntax -

		`db.Studnets.find()`

	This is used to get all the values that we are inserted in the collections. But if the amount of doc more than 20 than we have to press `it` to print the rest of the output. If we want to print the collection in one go we can use the two ways - 

		`db.Students.find().forEach(x => printjson(x))`

						or

		`db.Students.find().limit(30).toArray()`

	Now if we want to print only single value at a time with some condition we can use 

		`db.Studnets.findOne({name:"Aarav"})`
	
	This filter can also applicable on `find()`and	`findMany()` both.

3. **Update Operator** - This is the update operator use to update the 

	Syntax - 

		`db.students.updateOne({name:"Aarav"},{name:"Kabir"})`

	This is how we can change the name of Aarav to Kabir and we can update change or even add that field which is not exist but can be created also we can add the array, nested docs and nested array docs anything . But if we want to update more than one field or every data than we can use 

		`db.students.updateMany({},{age:21})`

Now this {}, will update every field or if we want to update the 2 field than we have to find the similar condition and put it in this {} like we are updating the user which has age higher than 21 has eligible

		`db.students.updateMany({Age:{$gte:21}},{$set:{Eligible:[{hasAdhar:true},                  {hasPancard:true}]}})`

4. **Delete Operator** - This is use to delete the data from the collection 

	Syntax - 

		`db.students.deleteOne({name:"Tappu"})`

	By this the field `Tappu` will be deleted from the collection. But now I have to delete the data whose age are less than 20 so we can use the `deleteMany` operator to do this like -

		`db.students.deleteMany({Age:{$lte:20}})`

	So by this command the data will be deleted whose age is less than 20. 

-----
# Projection 

Write the command that prints the output based on the requirements like

		`db.students.find({},{name:1,_id:0,Age:1})`
	
By this command you can print the output at your wish like name:1 so name will come and _id:0 so the id will not shown and Age:1 will also print.

---------
# Data Types

In MongoDb there are so many data types like
1. Text/ String
2. Boolean
3. Number - Integer, Number Long, Number  decimal
4. Object ID
5. ISO Date
6. Time Stamp
7. Array
8. Nested document/Emb document

	Syntax for all -

		`db.students.insertOne({name:"Anazom", isFunded:true                                       ,funding:94984498444844487151, employees:[{name:"Vipul",age:25},                         {name:"Ashit",age:28}],foundedOn:new Date(),foundOnTimeStamp:new Timestamp()})`

To check all the data types now we can use this -

`typeof db.students.findOne().name`

-----
# Delete Database

1. This is used to delete database and it also includes deleting the collection from the database like if we want to keep the database but delete the collections

	Syntax - 

		`db.droprdatabase()`

	This will delete the database as well as the collections

		`db.students.drop()`

	This will delete the collection not the database this will only delete the students database not other.
	

---------
# Ordered options in insert Command

1. As we all know that `_id` is the unique and act as primary key and we can add that in our database too, but what if we add the data including the same `_id` it is obvious that it will give the error but further in insert command the data which has the unique id will also fails to avoid this we can use this method -

		`db.books.insertMany([{_id:1,bookname:"A",},{_id:2,bookname:"B"},                          {_id:3,bookname:"C"},{_id:4,bookname:"D"}])`

	So now if the book id is 1 already inserted so rest will also fail to avoid this we use -	
	
		`db.books.insertMany([{_id:1,bookname:"A",},{_id:2,bookname:"B"},                           {_id:3,bookname:"C"},{_id:4,bookname:"D"}],{ordered:false})`

	By this order will false and fails one will fail and rest will insert without any error

----
## 10. Schema Validation

- Ensures data follows **specific structure** like if the name should be string so we can write string only none of the other data type will work

###  Example

`db.createCollection("nonfiction", {`  
  `validator: {` 
   ` $jsonSchema: {`  
    `  required: ["name", "price"],`  
   `   properties: {`  
    `    name: {`  
  `        bsonType: "string",`  
    `      description: "must be string"`  
   `     },`  
    `    price: {`  
   `       bsonType: "number",`  
    `      description: "must be number"`  
    `    }`  
      `}`  
    `}`  
  `},`  
`  validationAction: "error"`  
`})`

---

### Important

If validation fails →  Error  
Ensures **data consistency**

---

###  Remove Validation

`db.runCommand({`  
  `collMod: "nonfiction",`  
  `validator: {}`  
`})`

---------
# Comparison Operators

These are used to compare values in MongoDB.

1. `$eq` → equal
2. `$ne` → not equal
3. `$lt` → less than
4. `$lte` → less than equal
5. `$gt` → greater than
6. `$gte` → greater than equal
7. `$in` → matches values in array
8. `$nin` → not in array

## `$eq` (Equal)

	`db.students.find({age:{$eq:20}})`

This will print documents where age is exactly 20.

## `$ne` (Not Equal)

	`db.students.find({age:{$ne:20}})`

This will print documents where age is not equal to 20.

## `$lt` (Less Than)

	`db.students.find({age:{$lt:20}})`

This will print documents where age is less than 20.

## `$lte` (Less Than Equal)

	`db.students.find({age:{$lte:20}})`

This will print documents where age is less than or equal to 20.

## `$gt` (Greater Than)

	`db.students.find({age:{$gt:20}})`

This will print documents where age is greater than 20.

## `$gte` (Greater Than Equal)

	`db.students.find({age:{$gte:20}})`

This will print documents where age is greater than or equal to 20.

## `$in` (Match Values in Array)

	`db.students.find({age:{$in:[18,20,22]}})`

This will print documents where age is either 18, 20, or 22.

## `$nin` (Not In Array)

	`db.students.find({age:{$nin:[18,20,22]}})`

This will print documents where age is not 18, 20, or 22.

##  Combined Example

	`db.students.find({age:{$gt:18,$lt:25}})`

This will print documents where age is between 18 and 25.

--------
# Logical Operators

These are used to apply **multiple conditions together** in MongoDB.

1. `$and` → all conditions must be true
2. `$or` → at least one condition must be true
3. `$not` → reverse the condition
4. `$nor` → none of the conditions should be true

## `$and` (All Conditions True)

Used when we need data that satisfies **all conditions**.

	`db.students.find({  
		$and:[{age:21},{name:"Sneha"}]  
	})`

This will print documents where age is 21 **and** name is Sneha.

## `$or` (Any One Condition True)

Used when we need data that satisfies **at least one condition**.

	`db.students.find({  
		$or:[{age:20},{age:25}]  
	})`

This will print documents where age is 20 **or** 25.

## `$not` (Reverse Condition)

Used to **negate a condition**.

	`db.students.find({  
		age:{$not:{$lt:18}}  
	})`

This will print documents where age is **not less than 18**.

## `$nor` (None of the Conditions True)

Used when **all conditions must be false**.

	`db.students.find({  
		$nor:[{age:20},{age:25}]  
	})`

This will print documents where age is neither 20 nor 25.

##  Important Concept

Wrong way:

	`db.students.find({age:{$gt:18},age:{$lt:25}})`

This checks only last condition 

Correct way:

	`db.students.find({  
		age:{$gt:18,$lt:25}  
	})`

OR

	`db.students.find({  
		$and:[{age:{$gt:18}},{age:{$lt:25}}]  
	})`

##  Combined Example

	`db.students.find({  
		$or:[  
			{age:{$lt:18}},  
			{name:"Rahul"}  
		]  
	})`

This will print students whose age is less than 18 **or** name is Rahul.

-------

# Write Concern

Write Concern is used to control **acknowledgement of write operations** in MongoDB.

It tells MongoDB **how many nodes must confirm the write** before considering it successful.
## Options in Write Concern

1. `w` → number of nodes that must acknowledge
2. `j` → write must be written to journal
3. `wtimeout` → maximum time to wait (in ms)
## Syntax

	`db.collection.insertOne(  
		{data},  
		{writeConcern:{w:1,j:true,wtimeout:5000}}  
	)`
## Example

	`db.books.insertOne(  
		{name:"MongoDB"},  
		{writeConcern:{w:1,j:true,wtimeout:5000}}  
	)`
## Explanation

- `w:1` → only primary node confirms
- `j:true` → data is written to journal (safe)
- `wtimeout:5000` → waits max 5 seconds
## Different Values of `w`

- `w:0` → no acknowledgement (fast but unsafe)
- `w:1` → only primary confirms
- `w:"majority"` → majority of nodes confirm (safe)

##  Important Point

- Higher write concern → more safety ✅
- Lower write concern → more speed ⚡

-----
Regex - This is used to print the names of the documents that satisfies the regular expressions and
follow up the conditions

Syntax:

`db.Students.find({name:{$regex:/^A/}}) or db.Students.find({name:{$regex:/A/}})`
This will print the names which starts with letter A.

`db.Students.find({name:/sh/})`
`db.Students.find({name:{$regex:/sh/i}})`
Here 'i' is the pointing that that sh is can be present anywhere 
like Shyam sh is not together but still comes in the output
This will print the names which contains the `'sh'` in the document.

`db.Students.find({name:a$})`
This will print the name which ends the the letter a

Creating Text Indexing in the documentaion

Why it is good
Like if we search like - I am a youtuber than 
we have to write the syntax to find it like

db.Students.find({bio:'I am am a youtuber})
then it will rpint that

but in type operator u just have to search youtuber or actor than it will come

Syntax of text operator

`db.Students.createIndex({bio:'text'})`

output - `bio_text`

`db.Students.find({$text:{$search:'youtube actor'}})`
This will also work the words should be matched.

$ Mod operator 

It is used to check remainder of the divisions

like if I want to find the the even age only then we can use - 

`db.Students.find({age:{$mod:[2,0]}})`
This will divide the age values by 2 and print only when the remainder is 0

For od we can do this
`db.Studnets.find({age:{$mod:[2,1]}})`

$all opertaor it is used when we need all the data which is exist , order doesnt matter

syntax : 
 `db.Students.find({hobbies:{$all:['Walking','Reading']}})`

`$ elemMatch` which is basically used to perform search in an array where we need to search the product , also not only search it is used to perform the conditions also

which satisfy more than two conditions like if 

`db.opt.find({$and:[{"products.name":'apple'},{"product.quantity":{$gt:11}}]})`

than this will print apple existence and any fruit which has the qauntity grater than 11 but this is 
not user want so we will use elemMatch

syntax:
`db.opt.find({products:{$elemMatch:{quantity:{$gt:11},name:'apple'}}})`
this will print an array which only has the apple and the quantity is greater than 11 


Sorting

suppose we have a list of teachers with the fields - name , age and gender

if we want to sort the list with the age like age should be ascending order -

`db.opt.find().sort({age:1})`

if we want in descending order - 
`db.opt.find().sort({age:-1})`

But what if the age also same , so we can sort them by the name too (Alphabatically sorting).
like-
`db.opt.find().sort({age:1,name:1})`

if the we want to print the list which is greater than 20 we have to write it there to print further 
but what if I want to see full list then we can use `ForEach(x => printjson(x))`

like -
`db.opt.find().sort({age:1,name:1}).forEach(x => printjson(x))`

there is another operator named as skip in sorting like if we want to skip some doc in list 
Syntax:
`db.opt.find().skip(20) -> This will skip 20 documents and print rest`
`db.opt.find().limit(2) -> This will only print 2 docs`

Advance Update operators like `inc,min,max,mul,unset,rename and upsert`

1. `$inc` operator - It is define as incrementing the values in the document 

like incrementing the age of every person in the collection 

Syntax:

To increment the age of the students we use - 

	`db.opt.updateMany({},{$inc:{Age:2}})`

So from this commands the age should be incremented by 2 

Now if we want to increment only one student's age then -

	`db.opt.updateOne({name:'Siya'},{$inc:{Age:2}})`

or if u want to decrement the age by 2 ten we use this
	`db.opt.updateOne({name:'Siya'},{$inc:{Age:-2}})`
						or	
	`db.opt.updateMany({},{$inc:{Age:-2}})`

2. `$max` and `$min` - This update operator is used when we have to increase the value to certain amount if it is not that mush or it will not increase if the value is bigger than max also this can be used in `upateOne` and `updateMany`

	like - If we want to increase the age of a particular student from 20 to 25 than we can use max

	Syntax:
	To increase the age of a student we use
		`db.opt.updateOne({name:'Siya'},{$max:{Age:25}})`
	
	To Decrease the age back to 20 we use

		`db.opt.updateOne({name:'Siya'},{$min:{Age:20}})`

3. `$mul` It is use to update the number by multiplying specific value into the document, it is used in `updateOne`and `updateMany`

	like multiplying the age twice in the document 

	Syntax:
		
		`db.opt.updateOne({name:'Siya'},{$mul:{Age:2}})`

4. `$unset` It is used to remove the section completely from the document
	again it can be used in `updateOne`and `updateMany`
	
	like Removing the age section completely from the document 

	 Syntax:
	
		 `db.opt.updateOne({name:'Siya'},{$unset:{Age:20}})`
		
	We can write any number inside age it doesn't matter.

5. `$rename` It is used to rename the field 
	It is used in `updateOne` and `updateMany`

	like Changing the name of Age to age
	
	Syntax
		
		`db.opt.updateMany({},{$renamr{Age:'age'}})`

6. `$upsert` It is used when we update the collection but the document which we want to update is not exist so `upsert` first add the doc than update it

	like If I want to a add the age section in the student doc named Golu but the doc does not exist so the update will fail

	Syntax:
		
		`db.opt.updateOne({name:'Golu'},{$set:{age:20}},{upsert:true})`


## Suppose 
If we want add any field in an array so how can we do that 

1. **Condition** - A user want create a list where he want to add a field in an array where a person only has 1 year of experience , we want to add a field on that data that neglect : true. 
	Syntax are:-
	
		`db.opt.updateMany({experiences:{$elemMatch:{duration:{$lte:1}}}},            {$set:{"experiences.$.neglect":true}})`
	
	This will add new field in the document which follow this conditions

1. Now lets say we have to neglect everyone then what we will do -

		`db.opt.updateMany({experiences:{$elemMatch:{duration:{$lte:1}}}},           {$set:{"experiences.$[].neglect":1}})`

	This will update or add in all the fields
	**Note** - This will only update the filed where we apply the filter not all the elements of the collection will follow if the filter is not applicable on them.

--------

Now we want to push/ or add new data without deleting it, the data into the document 
then we use `$push` operator :-

		`db.opt.updateOne({name:'Ram'},{$push:{experiences:                           {company:'Meta',duration:2}}})`

but in `$push` operator there is one drawback that it will allow duplications like we can add the same data multiple times

To avoid this mistake we can use `$addToSet` operator this also work same but not allow duplications in the documents

the Syntax are :-

		`db.opt.updateOne({name:'Sneha'},{$addToSet:{expenses:                        {company:'Meta',duration:2}}})`

Now Suppose if we add the filed by mistake so how can we remove it 

We can use `$pull` operator, it is used to remove the particular filed with the help of filter 

Syntax are :-

		`db.opt.updateOne({name:'Sneha'},{$pull:{experiences:                          {name:'Meta',duration:2}}})`

Now suppose we have to remove the last company and experience from the collection from the array , what can we do , we can use the `$pop` operation

It removes the entry by the number if we write 1 it removes the last feild or -1 for the first filed.

Syntax:

		`db.opt.updateOne({name:'Sneha'},{$pop:{}expreiences:1})`

This will remove the last field
		
		`db.opt.updateOne({name:'Sneha'},{$pop:{}expreiences:-1})`

This will remove the first filed.


-----
# Indexing

# Single field indexing

To Create an Index we can create it by using any values like if we have a data -
name, age, hobbies than we can create an index using age section 

Syntax of creating an index and taking the age in Ascending order :

		db.opt.createIndex({ age: 1 })

- `{ age: 1 }` → ascending
- `{ age: -1 }` → descending

To see if the index is created or not we can use this command -

		`db.opt.getIndexes()`

To Remove the index we can use this commands - 

		`db.opt.dropIndex("Index_name")`

This is called single field indexing 
It reduces the time to execute, but Indexing only make scenes if u performing it on  
large datasets and the data sets is not upgrade frequently.

# Compound indexing 

But what if the age of some teachers are same than ? 
To sort it we can use compound indexing 

It uses more than on field to create the index like

		`db.opt.createIndex({"age":1,"gender":1})`

Indexing also helps in sorting.

Now since u have created the indexing of the age so that data either in ascending or descending is stored and that data is only used if u try to use sort 

The place where the data is stored after indexing is called B-Tree (Balanced tree).

Also we can apply some filters also to increase more performance like

-----

1. we can use this command if we do not want same/duplicate names -
		
		`db.opt.createIndex({name:1},{unique:true})`
	
	This will create index of those which has unique name the same name teachers will not come more than 1 time
### This is Allowed

{ name: "Aman", age: 25 }  
{ name: "Rohit", age: 30 }

### Not allowed:

{ name: "Aman", age: 25 }  
{ name: "Aman", age: 28 }  ERROR

2. we can use this command too if we want to create index of more than 22 years age group

		`db.opt.createIndex({age:1},{partialFilterExpression:{age: {$gt:22}}})`

This is the filter which tells the age is stored in an ascending order and the age will be stored above 22.

3. we can use this command too if we want to add only those candidates whose gender exist in the document 

		`db.opt.createIndex({name:1},{partialFilterExpression:{gender:{$exists:true}}})`

-------
Now If we want to delete the index by particular moment of time than we can use this command -

		`db.opt.createIndex({Date:1},{expireAfterSeconds:3600})`

This will delete the index after 3600 seconds 
Pls keep that in mind that the date field or any field is the date only here nothing else.

-----------

In case of multiple indexes for the same query , means creating the index of the field twice like

- With only name
- With name and age

and then run the query like

		`db.opt.find({name:'Mark'})`

Then what index should be used ?

In case of multiple indexes MongoDb checks the performance of the index on a sample of documents once the queries is run and set it as winning plan

meaning MongoDB does this internally:

 It tries multiple options (on a small sample):

1. Use `{ age: 1 }`
2. Use `{ gender: 1 }`
3. Use `{ age: 1, gender: 1 }`
Then it chooses:

The fastest one → called **Winning Plan**

After the second run of the same case Winning plan is saved in cache and used again and again

A cache can store up to 100 writes after that it will reset.
To check we can use 

		`db.teachers.find({name:'Mike'}.explain("allPlanExecution"))`

This shows the rejection plan and winning plan.

---
# Multi- key Indexing

A multi-Key indexing is an index that can be created on an array field.
Mongo Db creates a separate index for separate element of an array

Syntax:

		`db.opt.createIndex({hobbies:1})`

This will create the index of an hobbies array 


		`db.opt.find({hobbies},{hobbies:1,_id:0}).explain()`

----
# Text Index

Text index is like a search engine like if I write one word then all the docs which contains that text should appear there 

Also Text Index can be created once per collection
It perform Tokenization and Stemming like NLP which removes the ending word like singing -> sing, Playing -> Play like that so that it would be easy to find out what user want to display

Now The Syntax:

		`db.opt.createIndex({name:"text",bio:"text"})`

This will create the text index 

		`db.opt.find({$text:{$search:"youtube"})`

This will print all the docs which contains the term YouTube in  bio section

Now how mush term YouTube is present in the doc will come on top basically this is based on Relative Score to check the score Syntax is -

		`db.opt.find({$text:{$search:"youtube"}},{hamarascore:{$meta:"textScore"}})`

This will print the score.

If only want YouTube not other like actor than we use

		`db.opt.find({$text:{$search:"youtube -actor"}})`

-------
## Dropping old index

`db.students.dropIndex("name_text_bio_text")`

Removes old text index  
Needed because MongoDB allows **only ONE text index per collection**
## Creating new text index with priority

`db.students.createIndex({ name: "text", bio: "text" },  { weights: { name: 10000, bio:1}})`
## What this means

 You are telling MongoDB:

|Field|Importance|
|---|---|
|name|🔥 VERY HIGH (10000)|
|bio|low (1)|

###  Simple meaning:

If search word matches **name**, it is MUCH more important than bio

-----

# Important Concept

## Aggregation in MongoDB 

The Aggregation process in MongoDb has several stages , in each stage transformation of the data is performed.

The output of the one stage will work as the input for the another stage this process continues until the final stage produces the desired or needed output/result.

Mongodb provides the several built in aggregation pipelines for various operation like `$sum`,`$avg`, `$group`, `$min`, `$max`, etc. 

		`db.collection.aggregate(pipeline, options)` 

This basically is the **syntax** used to perform aggregation in MongoDB.

-------

If user want to print all the values from the collection in single run if the size of the collection is more than 20 than user can do these two operations - 

		`db.teachers.find().limit(30).toArray()`

					or
		`db.teachers.find().forEach(x => printjson(x))`	

---

First lets find out all the male teachers using the aggregation pipeline way -

		`db.teachers.aggregate([{$match:{gender:'male'}}])`

This will print all the male teachers of every age group

Now lets lets group the teachers by age groups, the syntax is -

		`db.teachers.aggregate([{$group:{_id:"$age"}}])`

We have to add the `$` sign to tell the id that this is the field  and `$group` will make the new document for each age field Well this only pushes the age which is not very useful 

So lets add the name field to so the data actually be useful to do that we can use `$push` operator to push all the names into the all the docs 

The syntax are:

		`db.teachers.aggregate([{$group:{_id:"$age",names:{$push:"$names"}}}])`

###  Now next task Group teachers by age and also show complete doc per age group

To do that we use **`$$ROOT`** to select all the document, the syntax are -

		`db.teachers.aggregate([{$group:{_id:"$age",puriDoc:{$push:'$$ROOT'}}}])`

### Now Give a count per age of male teachers 

To do this we have to create two operations in a pipeline, the syntax are -

		`db.teachers.aggregate([{$match:{gender:"male"}},{$group:                                  {_id:"$age",countOfTeachersInThisAgeGroup:{$sum:1}}}])`

### Give the count per age of male teachers/ female teachers and sort them by count in descending/ascending manner

To do this we have to apply three operators in a pipeline, the syntax are -

1. For Male teachers  in descending manner -

		`db.teachers.aggregate([{$match:{gender:"male"}},{$group:                                  {_id:"$age",NumberofTeachersOfThisAgeGroup:{$sum:1}}},{$sort:                             {NumberofTeachersOfThisAgeGroup:-1}}])`

2. For Female teachers in ascending manner -  
		`db.teachers.aggregate([{$match:{gender:"female"}},{$group:                        {_id:"$age",NumberofTeachersOfThisAgeGroup:{$sum:1}}},{$sort:                    {NumberofTeachersOfThisAgeGroup:1}}])`

### Now lets take the other database with full of students with arrays and make the group using age and adding the age of the group and print it in the document

1. First we have to add the age section to the group then we apply the operator called as **`$toDouble`** to add the ages.

	Syntax is -

		`db.students.aggregate([{$group:{_id:"$age",SumOfSameAgeGroups:{$sum:                     {$toDouble:"$age"}}}}])`

and now suppose we have to add the options like I want that `SumOfSameAgeGroups` whose sum is greater than 80 so at the end we write this command -

		`db.students.aggregate([{$group:{_id:"$age",SumOfSameAgeGroups:{$sum:                     {$toDouble:"$age"}}}},{$match:{age:{$gte:80}}}])`

## Find Hobbies per age group

To perform this we can create a group with taking age and add all the student's in same group and print there hobbies acc, the syntax is -    

		`db.Students.aggregate([{$group:{_id:"$age",Hobbies:{$push:"$hobbies"}}}])`

Printing the hobbies using **`$unwind`** operator

		`db.Students.aggregate([{$unwind:"$hobbies"}, { $group: { _id: "$age", Hobbies:{          $push: "$hobbies" }, NumberOfStudents: { $sum: 1 } } }] )`

`$unwind` is an aggregation stage used to **deconstruct an array field** from input documents and output a separate document for each element of the array.

## Find number of students per each hobbies

		`db.Students.aggregate([{$unwind:"$hobbies"},{$group:{_id:"$hobbies",count:               {$sum:1}}}])`

## Find average age of all the students

		`db.Students.aggregate([{$group:{_id:null,numberOfStudents:                               {$push:"$name"},AverageAge:{$avg:"$age"}}}])`

## Find the total number of hobbies for all the students in a collection

To find the total number of hobbies of all students from the collection we can use this command -

		`db.Students.aggregate([{$unwind:"$hobbies"},{$group:{_id:null,NumberOfHobbies:           {$sum:1}}}])`

## If we want to print the hobbies 

`db.Students.aggregate([{unwind:"$hobbies"},{$group:{_id:null,Hobbies:{$push:"$hobbies.name"}}}])`

But this also prints the duplicates so to avoid it we can use

`db.Students.aggregate([{unwind:"$hobbies"},{$group:{_id:null,Hobbies:{$addTOSet:"$hobbies.name"}}}])`

This removes the duplications.

-----

## Filter

 `$filter` is used to **filter elements inside an array field**

#  Syntax (IMPORTANT)

`{`  
  `$filter: {`  
    `input: <array>,`  
    `as: <variable>,`  
    `cond: <condition>`  
  `}`  
`}`
#  Meaning of each part

|Field|Meaning|
|---|---|
|`input`|Array you want to filter|
|`as`|Variable name (like loop variable)|
|`cond`|Condition to check|

#  Simple Example

###  Data

`{`  
  `name: "Aarav",`  
  `hobbies: [`  
    `{ name: "coding", level: "advanced" },`  
    `{ name: "gaming", level: "beginner" }`  
  `]`  
`}`
## Query

`db.Students.aggregate([`  
  `{`  
    `$project: {`  
      `hobbies: {`  
        `$filter: {`  
          `input: "$hobbies",`  
          `as: "h",`  
        ``  cond: { $eq: ["$$h.level", "advanced"] }`  
      `  }`  
    ``  }`  
   `` }`  
 ` } ` 
`])`
#  Output

`{`  
  `hobbies: [`  
    `{ name: "coding", level: "advanced" }`  
  `]`  
`}`

--------
# Bucket

Bucket is very important in sorting the data according to there properties like
If I want to store the data acc to there properties like I want a group which stores the data of the teachers of age 0-30 , 30-40, and above 40 so we can use bucket.

The syntax of the bucket is 

		`{ $bucket:{groupby:"$age",boundaries:[0,30,40],default:Greate than 40 vala               Group,output:{count:{$sum:1}}}}`

SO lets start with the code -

		`db.teachers.aggregate([{$match:{gender:"male"}},{$bucket:                                {groupBy:"$age",boundaries:[0,30,40],default:"Greater than 40 vala                        group",output:{count:{$sum:1},names:{$push:"$name"}}}}])`

This is the real syntax

------------
# `$lookup` in MongoDB

##  Definition

 `$lookup` is an aggregation stage used to **perform a left outer join between two collections**, allowing documents from one collection to be combined with documents from another collection.
## Simple Words

`$lookup` is used to **join data from another collection**
#  Example Line 

It joins documents from another collection based on a matching field.
##  Basic Syntax 

1. This is the **left join** where we connect the customer table to the order table

		`db.customer.aggregate([{$lookup:{from:"order",localField: "id(from                 customer)",foreignField:"C-id(from order)",as:"order"}}])`

2. This is the **right join** where we connect the order table to the customer table

		`db.order.aggregate([{$lookup:{from: "customer", localField: "cutomer_id",          foreignField:"_id",as:"Order Details"}}])`

3. This is the inner join  where we first apply lookup operator then use unwind operator to remove the empty list/array from the table/document 

		`db.cust.aggregate([{$lookup:{from: "order",localField:                             "_id",foreignField:"customer_id,as:"order details""}},{$unwind:"order                Details"}])`

-----
## $project Operator

This is the operator which is used to print the output of the aggregate operator like we can change the field name whatever we want at least in the output only and what field we want we can write that.

The Basic syntax of `$project` operator is -

		`db.emp.aggregate([{$project:{firstName:1 ,depart:"$department",                     lastName:1,age:1}}])`

--------

## $ pretty Operator

 

-----

## capped Collection in mongoDB

Suppose I want to build the collection which contains only 4 documents and wherever I try to insert the 5th one the oldest one would delete, this is also useful when we know the list should be long and if the old data is not useful after completion of it's task we can delete it so we can delete it using this capped option.

Syntax - 

1. If the database already has the collection and has the data then we cannot capped it, to do this we need to delete the collection first
	
		`db.opt.drop()`

2. Then we will create the collection using `capped`, `max` and sometimes `size` 

		`db.createCollection("opt",{capped:true, max:4 ,size:100000})`

The size is 100000 bites, if the data is filled before the 4 docs than also the data will delete.

3. If we enter the fifth docs now, the oldest data will remove and so on u enter new element the old data gets removed by it's own.

-----------

Authentication ensures that only valid users can access the database.

---
# **Authentication and authorizations** 

### Basic Syntax (Login using mongosh)

1. Login using username and password

		`mongosh -u <username> -p <password> --authenticationDatabase <db>`

Example:

		`mongosh -u admin -p admin123 --authenticationDatabase admin`

---
2. Secure login (without showing password)

		`mongosh -u admin --authenticationDatabase admin`

---
3. Login inside shell using `db.auth()`

use admin  

		`db.auth("admin","admin123")`

---
##  Create User in MongoDB

This is used to create a new user with roles.
### Basic Syntax

		`db.createUser({`  
		  `user: "username",`  
		  `pwd: "password",`  
		  `roles: [`  
		    `{ role: "roleName", db: "databaseName" }`  
		  `]` 
		`})`

---
### Example 1: Create Admin User

use admin  
  
		`db.createUser({`  
		  `user: "admin",`  
		  `pwd: "admin123",`  
		  `roles: [`  
		    `{ role: "root", db: "admin" }`  
		  `]`  
		`})`

---
### Example 2: Create ReadWrite User

use test  
  
		`db.createUser({`  
		  `user: "tester",`  
		  `pwd: "test123",`  
		  `roles: [`  
		    `{ role: "readWrite", db: "test" }`  
		  `]`  
		`})`

---
### Example 3: Read Only User

		`db.createUser({`  
		  `user: "viewer",`  
		  `pwd: "view123",`  
		  `roles: [`  
		    `{ role: "read", db: "test" }`  
		  `]`  
		`})`

---
## Get Users

1. Get all users

		`db.getUsers()`

---
2. Get specific user

		`db.getUser("username")`

---
##  Delete User

		`db.dropUser("username")`

---
##  Update User Roles

		`db.updateUser("tester", {`  
		  `roles: [`  
		    `{ role: "read", db: "test" }`  
		  `]`  
		`})`

---
##  Authorization (Roles & Permissions)

Authorization defines what a user can do after login.

---
### Common Roles

|Role|Description|
|---|---|
|`read`|Only read data|
|`readWrite`|Read + insert/update/delete|
|`dbAdmin`|Manage database|
|`userAdmin`|Manage users|
|`root`|Full access|

---
##  Enable Authentication

MongoDB does not enable authentication by default.

### Step 1: Edit Config File

`security:`  
  `authorization: enabled`
### Step 2: Restart MongoDB

net stop MongoDB  
net start MongoDB

----------
## Logout

		`db.logout()`

 Note:

- Logout is **session-based**
- It may not fully remove access if authenticated via `admin`
- Best way: restart shell using `exit`

---

## Check Authentication Status

		`db.runCommand({ connectionStatus: 1 })`

---

##  Common Errors

1. Roles must be array

`roles: [{ role: "readWrite", db: "test" }]`

---

2. Role names are case-sensitive

readWrite - This is correct
ReadWrite - This is wrong

---

3. Missing db field

`{ role: "root", db: "admin" } `

-------
------

# MongoDB Replica Setup 

---
## Installing MongoDB Server

MongoDB server is required to run the database (`mongod`).

- Download MongoDB Server (MSI)
- Install using default settings
- It installs:
    - `mongod.exe` → Database server
    - `mongos.exe` → Sharding router

---
## Installing Mongo Shell (mongosh)

MongoDB shell is used to interact with database.

- Download **mongosh (MSI)** separately
- Install it
- Add path:
    
      `C:\Program Files\MongoDB\mongosh\bin`
    
- Check:
    
      `mongosh --version`
    

---
## Creating Data Folders

MongoDB needs a **dbpath (data directory)** to store data.

Create folders:

	`mkdir C:\data\db1`  
	`mkdir C:\data\db2`  
	`mkdir C:\data\db3`

Each folder = one MongoDB instance

---
## Starting MongoDB Instances

We run multiple MongoDB servers for replica set.

### Instance 1

	`mongod --port 27018 --dbpath "C:\data\db1" --replSet rs1`

### Instance 2

	`mongod --port 27019 --dbpath "C:\data\db2" --replSet rs1`

### Instance 3

	`mongod --port 27020 --dbpath "C:\data\db3" --replSet rs1`

---
## Connecting to MongoDB

Open new terminal:

	`mongosh --port 27018`

---
## Initializing Replica Set

We configure replica set manually:

	`rs.initiate({  
	  _id: "rs1",  
	  members: [  
	    { _id: 0, host: "localhost:27018" },  
	    { _id: 1, host: "localhost:27019" },  
	    { _id: 2, host: "localhost:27020" }  
	  ]  
	})`

---
## Checking Status

	`rs.status()`

Shows:

- PRIMARY node
- SECONDARY nodes
- Health of system

---

## Write and Read Operations

### Write (only PRIMARY)

	`db.users.insertOne({name:"Aarav"})`

### Read (PRIMARY + SECONDARY)

	`db.users.find()`

---

## Enable Read on Secondary

	`rs.secondaryOk()`

OR

	`db.getMongo().setReadPref("secondary")`

---

## Automatic Replication

- Data inserted in PRIMARY
- Automatically copied to SECONDARY nodes

---

## Failover (Important)

If PRIMARY stops:

- One SECONDARY becomes PRIMARY automatically

-------
----------

## Transactions in MongoDB

A **Transaction** is a sequence of operations executed as a single unit.

 Either all operations succeed  
 OR all operations fail (rollback)

---

## Why Transactions are used

Used when multiple operations must be completed together.

Example:

- Bank transfer (A → B)
- Order + Payment system

---

## Starting a Transaction

We use session:

	`const session = db.getMongo().startSession()`

---

## Start Transaction

	`session.startTransaction()`

---

## Abort Transaction (Rollback)

If something goes wrong:

	`session.abortTransaction()`

 All changes are undone

---

## Commit Transaction

To save changes:

	`session.commitTransaction()`

 All operations are permanently saved

---

## End Session

	`session.endSession()`

---

## Transaction Example (Rollback Case)

1. Start transaction
    
     `session.startTransaction()`
    
2. Perform operation
    
     `var custCollection = session.getDatabase("bank").cust`  
     `custCollection.updateOne({_id:1}, {$inc:{bal:-100}})`
    
3. Abort transaction
    
     `session.abortTransaction()`
    
4. End session
    
     `session.endSession()`
    
5. Check data
    
     `db.cust.find()`
    

 Output (No change because aborted):

	`{ "_id" : 1, "name" : "Ram", "bal" : 500 }`  
	`{ "_id" : 2, "name" : "Shyam", "bal" : 0 }`

---

## Transaction Example (Commit Case)

1. Start transaction
    
     `session.startTransaction()`
    
2. Perform operations
    
     `var custCollection = session.getDatabase("bank").cust`  
      
     `custCollection.updateOne({_id:1}, {$inc:{bal:-100}})`  
     `custCollection.updateOne({_id:2}, {$inc:{bal:100}})`
    
3. Commit transaction
    
     `session.commitTransaction()`
    
4. End session
    
     `session.endSession()`
    
5. Check data
    
     `db.cust.find()`
    

 Output (Changes applied):

	`{ "_id" : 1, "name" : "Ram", "bal" : 400 }`  
	`{ "_id" : 2, "name" : "Shyam", "bal" : 100 }`

---

## Important Notes

- Transactions work only in **Replica Set**
- Use session for transactions
- commit → saves changes
- abort → rollback changes
- Ensures data consistency

---

## Key Concept

- Abort → No change
- Commit → Changes applied

---

## Real-life Example

- Bank transfer
- Inventory update
- Payment system


-----

# Date Operators in Mongo Db

1. To implement the date inside the collection in document we can use the `$ISODate` method/function the syntax to use this is -

			db.students.insertOne(dob:ISODate("2000-05-18T12:14:25"))

This is how we can add the date inside the collection.
2000 - year
05 - Month
18 - Day

T - This is the separator which tells this is the time

12:14:25 is the time.


2. Now we can apply the `$gte` operations and `$sort` operation in this too like -

This is the `$gte` operator

		`db.students.find({dob:{$gte:ISODate("2004-12-12")}})`

and this the the `$sort` operator

		`db.students.find().sort({dob:1}).pretty()`

3. We can use this date operator in aggregate also like -

		`db.students.aggregate([{$group:{_id:{$year:"$dob"},names:{$push:"$name"},count:          {$sum:1}}}])`

Now `_id:{$year:"$dob"}` this sets the group acc to the year of the DOB of the students in the collection.

Now there so many more operators like `$year` 

1. `$dayOfMonth` which day from the month
2. `$month` which month
3. `$dayOfYear` 1-365 which day
4. `$hour` 0-23 which hour
5. `$minute` which min
6. `$millisecond` which millisecond

# `$dayofMonth`

Date from the month

		`db.students.aggregate([{$match:{name:"Manju"}},{$project:{Date:                          {$dayOfMonth:"$dob"}}}])`

# `$month`

Which month will be printed

		`db.students.aggregate([{$match:{name:"Manju"}},{$project:{Month:                          {$month:"$dob"}}}])`

# `$dayofYear`

Which day in the year

		`db.students.aggregate([{$match:{name:"Manju"}},{$project:{Year:                          {$year:"$dob"}}}])`

# `$hour`

From 0-23 hour 

		`db.students.aggregate([{$match:{name:"Manju"}},{$project:{hour:                           {$hour:"$dob"}}}])`

# `$minute`

From 0-60 min

		`db.students.aggregate([{$match:{name:"Manju"}},{$project:{min:                           {$minute:"$dob"}}}])`

# `millisecond`

Printing the millisecond

		`db.students.aggregate([{$match:{name:"Manju"}},{$project:{sec:                           {$millisecond:"$dob"}}}])`


------
## **Condition**

1. What if we want to write the current date and time how we can write that so we use the method/function `new Date()`

like this -

		`db.students.insertOne({_id:3,name:"Amit",dob:new Date()})`

This will print the date and time(UTC time zone) with seconds and even with milliseconds .

2. What if we want to change the format of the data and time using aggregate -

like this we can use that -

		`db.students.aggregate([ { $project: { _id: 0, name: 1, dob: { $dateToString: {           format: "%d/%m/%Y %H:%M:%S ", date: "$dob" } } } }] )`


-----------

# Condition 

Suppose if I have the doc which contains the field which is present in limited places so I want only print those values which has them so to so that we use `$ exist` operator.

like this

		`db.students.find({Skills:{$exists:true}})`

This will print only the doc which contains the field `Skills` in it.

Also there is a useful command after creating the index we can check that the index is used or not by this

		`db.students.find({age:21}).explain("executionStats")`