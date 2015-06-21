# WidgetForm
This widget is used to show a form to the user, or to die trying...

## Functionnality 


It can be readonly, if it is the case it will show label in the form of labels, non modifiable.
Controls are changed to a button asking if the user want to change form data

On the other mode it show inputs as specified. 
Controls are 2  : reset and send data to server. 

To use this widget you have to disable csrf tokens (aïe aïe :(), until it fixed. (to not be used in real word :))

One day it will have a no controls mode and some custom controls (it really need require.js or some home made includes). 

Columns / Fields / Positions are all modulables.
Max column: 3.

## Data 
It accepts data in this format 
```javascript
           var inputs = [
                {name:"name", type:"email", value:"Edouard",label:"Nom", readonly:false, hidden:false, required:false, autocomplete:false, autosave:true, placeholder:"un petit mail"},
                {name:"test2", type:"checkbox", column:2, value:"Oui",label:"Il faut cocher", readonly:false, hidden:false, required:false, autocomplete:false, autosave:true, placeholder:"NO"},
                {name:"test3", type:"text", value:"Jean",label:"Prenom", readonly:false, hidden:false, required:false, autocomplete:true, autosave:true, placeholder:"really strong"},
                {name:"special", value:"modalTest", column:3},
                {name:"test5", type:"email", value:"",label:"Entrez un mail", readonly:false, hidden:false, required:false, autocomplete:false, autosave:true, placeholder:"entrer le mail", column:2},
                {name:"special", value:"modalToto", column:1}];
                
            
            var specialInputs = [
                {
                 id:"modalTest",   
                 header: {
                   title:"un mini test", key:"text", value:"valeur"
                   },
                  data: [{id:"one", key:"vdfv", value:"valeur"},{id:"two", key:"vvfd", value:"valeur"},{id:"vvvv", key:"text", value:"vsdv"},{id:"four", key:"text", value:"vsd"}]
                },
                {
                 id:"modalToto",   
                 header: {
                   title:"toto osef", key:"text", value:"valeur"
                   },
                 data: [{id:"one", key:"n'importe quoi", value:" on s'en fiche"}, {id:"two", key:"text", value:"valeur"}]
                }
            ];
            
                var formData = {
                    id: "formTest",
                    nbColumn : 3,
                    inputs : inputs,
                    specialInputs : specialInputs,
                    readonly : true
                    
                }
```

## Java side traitement 

As it is a bit complexe a particular java side was made for it. 
There are 2 methods to generate forms 

### Method 1 

Create a class extending Form and a parser to an object

```java


public class UserAdminProfilForm extends Form<User> {


    public UserAdminProfilForm(String id) {
        super(id);
        this.setNbColumn(3);
        this.setReadOnly(true);
    }


    public void parseUser(User user) {
        Input in = new TextField("firstName", "Prénom de l'utilisateur", "Entrez un prénom");
        in.setValue(user.getFirstName());
        this.addInput(in, 1);

        in = new TextField("lastName", "Nom de l'utilisateur", "Entrez un nom");
        in.setValue(user.getLastName());
        this.addInput(in, 2);


        in = new MailField("mail", "Email de 'utilisateur", "Entrez un e-mail");
        in.setValue(user.getMail());
        this.addInput(in, 2);


        in = new CheckBoxField("validated", "L'utilisateur est validé ?");
        in.setValue(user.getValidated().toString());
        in.optional();
        this.addInput(in, 3);
    }


}

```


And to use it

* Send data to page 
```java
form = new UserAdminProfilForm("userProfil");
//simple mapping between form and yourClass object
form.parseYourClass(youClassObject);
form.setPath("/path/to/whatever/you/want");
model.addAttribute("form", form);
```
* Get it back 
To use mapping you have to extend Form<YouClass>
```java
YouClass class = form.mapToObject(view, u)
```
  
### Method two

This is an annotation driven method
The object from which the form is generated
*(Yeah, attributes should REALLY be public)*
```java
/**
 * Created by MikaSez on 21/06/2015.
 */
@Form(id = "UserProfilView", nbColumn = 2, readOnly = true, path = "/profil")
public class UserProfilView {

    @Field(name = "firstName", column = 1)
    @Placeholder(text = "Entrez votre prénom")
    @Label(text = "Votre prénom")
    public String firstName;

    @Field(name = "lastName", column = 2)
    @Placeholder(text = "Entrez votre nom")
    @Label(text = "Votre nom")
    public String lastName;

    @Field(name = "login", column = 1)
    @Label(text = "Votre login")
    @Optional
    @Placeholder(text = "Non obligatoire")
    public String login;

    @Field(name = "mail", column = 2)
    @Label(text = "Votre mail")
    @Mail
    public String mail;

    @Field(name = "admin", column = 2)
    @Text
    @Optional
    @Readonly
    @Label(text = "Etes-vous admin ?")
    public String admin;


    @Field(name = "password", column = 1)
    @Password
    @Optional
    @Label(text = "Votre mot de passe")
    public String password;

    
    public void setFirstName(String firstName) {
        this.firstName = firstName;
    }


    public void setLastName(String lastName) {
        this.lastName = lastName;
    }

    public void setLogin(String login) {
        this.login = login;
    }


    public void setMail(String mail) {
        this.mail = mail;
    }

    public void setPassword(String password) {
        this.password = password;
    }

    public static UserProfilView fromUser(User user) {
        UserProfilView view = new UserProfilView();
        view.firstName = user.getFirstName();
        view.admin = user.getAdmin().toString();
        view.mail = user.getMail();
        view.login = user.getLogin();
        view.lastName = user.getLastName();
        return view;
    }

    public User mergeIntoUser(User u) {
        u.setFirstName(firstName);
        u.setMail(mail);
        u.setLogin(login);
        u.setLastName(lastName);
        u.setPassword(password);
        password = "";
        return u;
    }
}
```
`mergeIntoUser(User u)` is an utility class used before putting data into repository : we never send model class to the view, we pass partial mocks, which are then merged with the real data

In this case : Attributes are used to construct the Form. Setters are used to know which data to look for when getting it from the map.


To create form : 

```java 
 Form<UserProfilView> f = FormProcessor.getInstance().processView(UserProfilView.fromUser(user));
 model.addAttribute("form", f);
```

To get data back:
```java 
        Form<UserProfilView> f = FormProcessor.getInstance().processView(new UserProfilView());
        UserProfilView vv = f.mapToObject(view, UserProfilView.fromUser(user));
        repository.save(vv.mergeIntoUser(user));
```
You can also create a From instead of processing the view for second time (ressource heavy) :

```java
public class UserProfilForm extends Form<UserProfilView> {
    public UserProfilForm(String id) {
        super(id);
    }
}
```

