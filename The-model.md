# Creating a model
Making a model is easy. Just extend the `diamond.models.Model` class and make sure you add a static `Table` member, and some static `diamond.models.Field`s. Don't forget to call `diamond.models.create_model(diamond_instance, model)` afterwards.

    from diamond.models import Model, Field
    
    class User(Model):
        Table = "users"
        
        id = Field(int, primary_key = True)
        name = Field(str)
        rank = Field(int)
        password = Field(str)
        email = Field(str)

    create_model(diamond, User)

# Static model methods
    User.get(pk)

Gets an user by the primary key (id in our case).


    User.edit(pk, name="new name", rank = 1, ..)

Edit an user by handing over a primary key (id) and keyword arguments containing the new values of fields.

# Model methods
    User.__init__(name = ..., ..) 

Initializes a new model. 


    user.save()
Saves the model. Updates the fields in the database if the user already exists, otherwise creates an user in the database.



