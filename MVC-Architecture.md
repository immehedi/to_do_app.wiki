MVC is a pattern which refers to Model, View, and Controller. The name of the pattern consists of the names of its actors: 

- Model :stores an application data;
- View :renders Model for a client
- Controller: updates Model by reacting on client's actions.

In our todo app the MVC can be shown in below image:

![MVC Architecture](https://ibb.co/dQJCrV)


In our ToDo App, whenever a user interacts or does any operation then the first thing that is called is the method in **controller.js**. Depending on the user’s activity the correspondent method is called in **controller.js**. So **controller.js** works as a Controller of our MVC architecture.

Now methods in **controller.js** always manipulate with stored data. Sometimes it shows all the data, edits any data or creates a new data using **model.js**. Inside model.js all kind of data manipulation occurred. So in our system **model.js** works as Model of MVC.

Now for viewing the data on the user’s end **view.js** is called. **View.js** show those data which are commanded to show by the controller. After any user interaction the view changes and as that is done by **view.js** so, it works as a View in MVC architecture.