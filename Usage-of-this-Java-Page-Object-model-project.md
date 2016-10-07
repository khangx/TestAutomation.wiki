### Page Object Model Design
***
As the style of this project suggest, it is based on page object model. If you do not understand what this means, it means that we will be modeling our test project to align with the web application we are testing against.
Each page we see on the Web, will have it's own Java Page Object class. This class is an object representation of the Web page we are looking at. We can also segment out the page into smaller sections. I like to refer to these segmentation as widgets within the page. By doing this, we can get modular with test flows in automated scripts.

We do not store locators within the java class, but in a properties file within the resource directory. _Naming conventions must be followed for the project to work._ The reason is because we are making use of Java's native ResourceBundle, and taking advantage of the classloader. Java can automagically locate a resource properties file based on the page object name if they are named the same, but with different a file extension. Properties file are also easy to read and use, as it is simply a key => value paired set of data. This also keeps the Object Models smaller in file size, and clean of clutter.

Each page object should have another class associated, a verify class. This is also to isolate test execution codes from verification codes. Makes for an easier time to peruse and debug / fix issues as they arise. 

***
### Why the skeleton interfaces you may ask
Well, the skeleton form is there for structure and to enforce that certain functionality remain on the page object. If a Jr. engineer comes in and starts changing parameters that doesn't adhere to the skeleton design, Java will start throwing errors, which is good defensive coding. Of course, this doesn't mean everything needs a skeleton, just that we can use this mechanism to build a skeleton for methods that is desired to remain intact, methods that could be considered to be there for a long time such as verifying page title. And we can do this as a quick standard setup. Sr. Engineer can build the skeleton and hand it off to a peer to implement as a task.

This also allows us to do the documenting in the interfaces instead of the actual page object class. Thus keeping our class clutter free, easier to debug and do code reviews.