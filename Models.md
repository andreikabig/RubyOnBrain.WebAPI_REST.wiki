The ASP.NET Core framework with C# (.NET) programming language was chosen to develop the web service.

The project was created on an empty ASP.NET Core Empty template provided by Microsoft, which allows some flexibility to customize and develop the web service.

The first step was to define and describe the data and its location.

The following data set is sufficient for the basic functioning of the educational system:
1.	**Course** - course object;
2. **Topic** - an object describing the theme of the course;
3. **Entry** - the content unit Topic;
4. **EntryType** - the type of Entry (how a content item is represented in the user interface, for example: code, text, etc.);
5.	**ProgLang** - the programming language of the course;
6.	**User** - the user object;
7.	**Role** - object that characterizes the user's role in the system;
8.	**UserCourse** - an object that establishes the user's affiliation with certain courses.

A relational database on a separate server Microsoft SQL Server was used to store data.
The data and relations of the objects in the database are presented in the following diagram:

![image](https://user-images.githubusercontent.com/75223737/172843406-34d16fcd-296a-4368-9b25-bdd61243c6b5.png)

The EntityFramework object-oriented data access technology (abbreviated as EF), which was installed through the Nuget batch manager, was used to communicate and create the database.

To use ORM technology, it was necessary to create models with the relationships presented above. In order to isolate and securely interact with the models, a separate project was created in the form of RubyOnBrain.Domain class library.