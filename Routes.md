# Here are all the routes for the API and all their args with their method :

**!!! EVERY PUT / POST / DELETE REQUEST (except '/connect') NEED A TOKEN SENT WHEN CONNECTING !!!**

POST to '/ingredients' : create user : name, picture, description, faith, values

PUT to '/ingredients/:id' : edit user : name, picture, description, faith, values

Only name mandatory

faith : list of faith

values : calories


POST to '/products' : create product : name, picture, description, brand, ings, value

PUT to '/products/:id' : name, picture, description, brand, ings, value

Only name mandatory

value : calories

ings : list of ingredient


POST to '/receipes' : create receipe : The same as product without brand

PUT to '/receipes/:id' : edit receipe : The same as product without brand



POST to '/moments' : create moment : name, description, target_id, date, picture

PUT to '/moments/:id' : edit moment : name, description, target_id, date, picture

Everything mandatory except the picture


POST to '/comments' : create moment : comment, target_id, date, type

PUT to '/comments/:id' : edit moment : description, target_id, date, type

Everything mandatory except the picture



POST to '/users' : create user : firstname, lastname, picture, email, about, role, password

PUT to '/users/:id' : edit user : firstname, lastname, picture, email, about, password

firstname - lastname - email : between 1 and 50 characteres

passowrd :  between 8 and 20 characteres

role : 1 = consumer / 2 = food supplier / 3 = gastronomist / 4 = admin

about - picture : not mandatory



POST to '/users/connect' : connect : RETURN THE TOKEN YOU NEED TO SAVE FOR EVERY REQUEST

POST to '/users/disconnect' : disconnect : REMOVE THE TOKEN IN BDD (you have to remove the token in the 
session if doesn't fail)



DELETE to '/ingredients/:id'

DELETE to '/products/:id'

DELETE to '/receipes/:id'

DELETE to '/moments/:id'

DELETE to '/comments/:id'


DELETE request just need the token and don't return anything in case of succes (code 204)

PUT request need some args (see up) and sent back the user in json + code 200 in succes

POST request need some args (see up) and sent back the user in json + code 201 in succes


GET doesn't need any args except URL variable :

app.get('/ingredients/:id', Ingredient.getIngredientById);

app.get('/ingredients/name/:name', Ingredient.getIngredientByName);

app.get('/ingredients/:id/values', Ingredient.getIngredientValues);




app.get('/products/:id', Product.getProductById);

app.get('/products/name/:name', Product.getProductByName);

app.get('/products/ingredient/:name', Product.getProductByIngredientName);




app.get('/receipes/:id', Receipe.getReceipeById);

app.get('/receipes/name/:name', Receipe.getReceipeByName);




app.get('/moments/:id', Moment.getMomentById);

app.get('/moments/owner/:id', Moment.getMomentByOwnerId);

app.get('/moments/target/:id', Moment.getMomentByTargetId);



app.get('/comments', Comment.getAllComments);

app.get('/comments/:id', Comment.getCommentById);

app.get('/comments/owner/:id/type/:type', Comment.getCommentByOwnerId);

app.get('/comments/target/:id/type/:type', Comment.getCommentByTargetId);


getCommentByTargetId will return something like that : [{moment},[{comment, user}], user] which is an array where every case contains a moment, an array of comments and the owner user related, and the owner user of the moment. 


app.get('/users/:id', User.getUserById);

app.get('/users/mail/:email', User.getUserByEmail);

app.get('/users/name/:name', User.getUserByName);
