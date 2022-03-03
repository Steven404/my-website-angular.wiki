# The AngularFire library

Firstly, in order to make the connection with the database I installed the AngularFire library using the `ng add @angular/fire` command.

After that, I copied the firebase config that was provided to me when I initialized the firebase app inside the angular's project enviroment.ts file.

![image](https://user-images.githubusercontent.com/50583433/156670497-029f3973-d016-4d67-a99c-2795c77e6ee4.png)

And at last, I initialized the connection by writing the following inside my app.module.ts.

![image](https://user-images.githubusercontent.com/50583433/156670604-e79cd7d1-6b08-4192-a985-6b77ea2ae0dd.png)

## Fetching data from the real time database.

All the data fetching in my application is done via the FirebaseRtdbService. 

![image](https://user-images.githubusercontent.com/50583433/156671303-78096914-3c94-46b5-9f93-1c367b37fe8b.png)

If a component wants to get something from a database, it subscribes to one of the two functions inside the FirebaseRtdbService (depending on whether the get request refers to an object or an array). It passes as a string parameter the location of the object/array it wants to get and then stores the result inside a property when the component is initialized.

![image](https://user-images.githubusercontent.com/50583433/156672113-0b170811-0c20-40ab-92dd-f9d06549782f.png)

The HTML code for displaying the response:

![image](https://user-images.githubusercontent.com/50583433/156672432-abd4a3fc-8ad3-4487-9249-be5ab0c053c5.png)


Another example of a more complex object being displayed (for example, a project card) will be added in the near future.