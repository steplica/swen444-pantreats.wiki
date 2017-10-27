## Schema

### Notes about Firebase:

* Firebase does not store arrays. It will accept them but will automatically convert them to objects, using the indices as key names.
* Flattened structures are preferred due to the way queries work ~(you cannot query grandchildren)~ **Edit:** Apparently you can now. Give this a read: https://firebase.google.com/docs/database/web/structure-data.
* Firebase stores users separately from the Realtime Database and fields are limited to those provided (name, email, and photo). Therefore, it is necessary to link their ID to a user in our own custom `users` collection.

### Recipes

Attribute|Type|*?|Description
---|---|--|--
submitter|String|✓|Firebase key of the user who submitted the recipe.
name|String|✓|Recipe name.
description|String|✓|Recipe description.
ingredients|String[]|✓|List of required ingredients. **Note:** It is currently not clear what ingredient information will be captured (will ingredient quantity be stored here or just included in steps?); see the spike [here](https://tree.taiga.io/project/sypherio-444-pantreats/us/36?milestone=158476).
prepTime|Integer|✓|Time (in minutes) to prepare the recipe.
cookTime|Integer|✓|Time (in minutes) to cook the recipe.
steps|String[]|✓|Preparation instructions.
servings|Integer|✓|Number of servings.
cookware|String[]||Specialized equipment needed to prepare the recipe.
tags|String[]||Tags associated with this recipe (e.g. "gluten-free").
photos|String[]||List of URIs referencing submitter-uploaded photos in Cloud Storage.
reports|Integer||Number of times this recipe has been reported.

```json
"recipes": {
  "RxCOpBQsgWVc5yuoPPK": {
    "submitter": "TxNVpLUsgAZc5yuoGul",
    "name": "Chicken Pot Pie",
    "description": "A delicious chicken pot pie",
    "ingredients": {
      "0": "chicken",
      "1": "flour"
    },
    "steps": {
      "0": "Put chicken in a pie (any kind), and then put that pie in a pot, and put the pot in the oven.",
      "1": "Cook for an hour at 500 degrees."
    },
    "prepTime": 20,
    "cookTime": 60,
    "servings": 5,
    "photos": {
      "0": "gs://bucket/images/RxCOpBQsgWVc5yuoPPK.jpg"
    }
  }
}
```

### Ingredients

**Note:** This may change if we decide to store unit of measurement as well.

Attribute|Type|*?|Description
---|---|--|--
name|String|✓|Ingredient name.

```json
"ingredients": {
  "KxQCdBQsgTMc5yuoWXH": {
    "name": "chicken"
  }
}
```
  
### Reviews

Attribute|Type|*?|Description
---|---|--|--
recipe|String|✓|Firebase key of the recipe with which this review is associated.
reviewer|String|✓|Firebase key of the user who submitted the review.
hasMade|Boolean||Denotes if the user has peronally prepared the recipe.
photo|String||URI referencing a photo in Cloud Storage.
rating|Integer|✓|Star rating of the review, 1-5 inclusively.
review|String||Text content of the review.
upvotes|Integer||Number of people who have upvoted this review.
downvotes|Integer||Number of people who have downvoted this review.
reports|Integer||Number of times this review has been reported.

```json
"reviews" {
  "JrFPdNMsgYUc6puoUIF": {
    "recipe": "RxCOpBQsgWVc5yuoPPK",
    "reviewer": "TxNVpLUsgAZc5yuoGul",
    "hasMade": true,
    "photo": "gs://bucket/images/JrFPdNMsgYUc6puoUIF.jpg",
    "rating": 5,
    "review": "This was a great recipe!",
    "upvotes": 12,
    "downvotes": 2
  }
}
```

### Comments

Attribute|Type|*?|Description
---|---|--|--
review|String|✓|Firebase key of the review with whith the comment is associated.
commenter|String|✓|Firebase key of the user who submitted the commenter.
comment|String|✓|Text content of the comment.
photo|String||URI referencing a photo in Cloud Storage.
reports|Integer||Number of times this comment has been reported.

Add example JSON

### Photos

Attribute|Type|*?|Description
---|---|--|--
type|String|✓|String denoting with what content this photo is associated. Options are `recipe`, `review`, and `comment`.
uri|String|✓|URI referencing a photo in Cloud Storage.
reports|Integer||Number of times this photo has been reported.

Add example JSON

### Users

Do later.

### Pantry

Do later.