Welcome to the LAB_6 wiki!


In this lab we created a CRUD API for customer data and adding methods for adding, removing, updating and listing the customers.
In the app.js file
Declaring the option as the command line arguments as below

![](https://user-images.githubusercontent.com/60241219/75927739-933f5b00-5e32-11ea-8ff4-3683d48283bb.png)
 
Declaring the command operations we are passing through the command line
 
![](https://user-images.githubusercontent.com/60241219/75927741-93d7f180-5e32-11ea-8245-9284642a3bef.png)

In the note.js file 
Implementing the methodology for the implementing the operations required on the customer data and importing them to the app.js file
 
![](https://user-images.githubusercontent.com/60241219/75927742-93d7f180-5e32-11ea-8dcf-f38ce8951a05.png)

Here we have the command to add customers, we give command line arguments –i as the customer ID , -n as name of the customer, -e as email address of the customer
Below are the commands and outputs for the different operations on customer data
Adding new customer: node .\app.js add -i 1 -n test -e test@gmail.com
After adding a JSON file is created to store the data of the customers.
Output:
 
![](https://user-images.githubusercontent.com/60241219/75927743-93d7f180-5e32-11ea-9673-f3f8c3f3ef59.png)
 
![](https://user-images.githubusercontent.com/60241219/75927744-93d7f180-5e32-11ea-91dd-25166f8bdbd1.png)
 

In the below we list all the customer details added by giving the argument command as ‘list’
After the file name.
Output: 
![](https://user-images.githubusercontent.com/60241219/75927745-94708800-5e32-11ea-9d52-09d84fd7f387.png)
Here we are updating the details of the existing customer and pushing the details to the json file where the details are stored.
node .\notes.js update -i 1 -n test4 -e test4@mail.com

By giving remove as the command line argument with the customer we are trying to delete the existing the customer from the data.
If the customer doesn’t exist it throws an error message.
![](https://user-images.githubusercontent.com/60241219/75927746-94708800-5e32-11ea-9fa8-f0208267ed2e.p)
 
Or else it shows the data after deletion and throws success message.

 ![](https://user-images.githubusercontent.com/60241219/75927747-94708800-5e32-11ea-8209-69472cc8a279.png)

If we try to add the customer who already exists it throws an error message as we are not allowing duplicate data with regards to customer ID.

 ![](https://user-images.githubusercontent.com/60241219/75927748-94708800-5e32-11ea-9f48-5726fdb591a7.png)

Below is the json file which is created and modified.


![](https://user-images.githubusercontent.com/60241219/75927749-95091e80-5e32-11ea-8906-e27057683428.png)






 

