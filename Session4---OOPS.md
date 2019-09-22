OOPS - Object and Class
 Object Oriented Programming Structure -> Focus is on Object (Object Oriented) and not on Class

 Real World
 ----------
 What is an Object ?
 Anything which you can see and touch is an Object :)
 Object is a real time entity (Something which exists in reality) !!
 eg: Laptop, Chair, Fan, Mobile, Shoe etc...

 What is Class ?
 Class is drawing of an Object !! i.e. representation of Object 

 OOPS Principle
 	1. Think of an Object
 	2. Create its Drawing
 	3. From Drawing Create the Real Object 

 Wrong:
 Chair, Table, Dice are Objects and class is Furniture ( No Good :(	)
 Why ?
 Chair has its own drawing which is different from Table :)

 Saying them as Furniture is Generalization. This may be an example of Inheritance in OOPS !!


 Computer Science
 ----------------

 What is an Object ?
 It is a Multi Value Container ( Box containing Data :) )
 	It can contain data of same type i.e. Homogeneous Container
 	It can contain data of diff type i.e. Hetrogeneous Container

 What is Class ?
 Class is a textual representation how an object will look like in memory
 i.e. what is will hold in it we will code the same in class !!

 
 We wish to create an e-Commerce Web App :)

 Requirements from Client:
 User Selects from a List of Products. Adds as many as products with quantity into the Cart.
 Finally proceed to pay i.e. chcekout by paying !!

OOPS Principle:
 1. Identify Objects from Requirements
 2. Identify Data which should go in Object
 3. Create its Class i.e. textual representation of Object (MVC)
 4. From the class create real object in memory

 Step 1: Identify
 	How to identify ? : Just see the terms which may have lot of data associated with them

 	User, Product, Cart and Order

 
 Step 2: Associate Data
	Associate as much as data we can. Why ? More the data more easier problem can be solved !!

 	1. User
 		name
 		phone
 		email
 		gender
 		age
 		address

 	2. Product
 		id
 		name
 		brand
 		price
 		size
 		weight
 		color

 	3.	Cart	
 		 countOfProducts
 		 ArrayOfProducts

 	4. Order
 		 status
 		 paymentMethod
 		 invoice	 

 Step 3: Write Class
 	class User{
 		// Data which will be present in Object
 		// Attributes or Data Memebers or State | Below things in class belongs to Object
 		String name;
 		String phone;
 		String email;
 		char gender;
 		int age;
 		String address;
 	} 	

 Step 4: Create Object
 	Go to the main method and write Object Construction Statement
 	 User uRef1 = new User();
