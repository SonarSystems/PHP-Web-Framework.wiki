# Forum Class

This class provides a forum system.

This class extends the **__Error** class which provides an easy to use error system.

## Contents

1. <a href="#constructor">Constructor</a>
2. <a href="#getsections">GetSections</a>
3. <a href="#getcategories">GetCategories</a>
4. <a href="#getquestions">GetQuestions</a>
5. <a href="#getsection">GetSection</a>
6. <a href="#getcategory">GetCategory</a>
7. <a href="#getquestion">GetQuestion</a>
8. <a href="#insertquestion">InsertQuestion</a>
9. <a href="#count">Count</a>
10. <a href="#isquestionliked">IsQuestionLiked</a>
11. <a href="#isquestiondisliked">IsQuestionDisliked</a>
12. <a href="#likequestion">LikeQuestion</a>
13. <a href="#dislikequestion">DislikeQuestion</a>
14. <a href="#countquestionlikes">CountQuestionLikes</a>
15. <a href="#countquestiondislikes">CountQuestionDislikes</a>
16. <a href="#countquestionoveralllikes">CountQuestionOverallLikes</a>
17. <a href="#favouritequestion">FavouriteQuestion</a>
17. <a href="#isquestionfavourited">IsQuestionFavourited</a>
18. <a href="#getfavourites">GetFavourites</a>
19. <a href="#editquestion">EditQuestion</a>

<h2>Constructor</h2>

This simply constructs the class.

### Example Usage:

```
$forum = new Sonar\Forum( );
```

<h2>GetSections</h2>

This method retrieves all the forum top level sections from the database.

### Usage

```
$forum->GetSections( $forceLoad = true );
```

**$forceLoad** is whether or not you want to load the data again from the database, by default it is true. It should always be true the first time being called on a page, it is also optional.<br /><br />

<h2>GetCategories</h2>

This method retrieves all the categories for a particular section in the forum from the database.

### Usage

```
$forum->GetCategories( $id, $forceLoad = true );
```

**$id** is the section ID which you would like to retrieve all the categories for.<br /><br />
**$forceLoad** is whether or not you want to load the data again from the database, by default it is true. It should always be true the first time being called on a page, it is also optional.<br /><br />

<h2>GetQuestions</h2>

This method retrieves all the questions for a particular category in the forum from the database.

### Usage

```
$forum->GetQuestions( $id, $forceLoad = true );
```

**$id** is the category ID which you would like to retrieve all the categories for.<br /><br />
**$forceLoad** is whether or not you want to load the data again from the database, by default it is true. It should always be true the first time being called on a page, it is also optional.<br /><br />

<h2>GetSection</h2>

This method retrieves a single forum section from the database.

### Usage

```
$forum->GetSection( $id );
```

**$id** is the ID of the section which you would like to retrieve.<br /><br />

<h2>GetCategory</h2>

This method retrieves a single forum category from the database.

### Usage

```
$forum->GetCategory( $id );
```

**$id** is the ID of the category which you would like to retrieve.<br /><br />

<h2>GetQuestion</h2>

This method retrieves a single forum question from the database.

### Usage

```
$forum->GetQuestion( $id );
```

**$id** is the ID of the question which you would like to retrieve.<br /><br />

<h2>InsertQuestion</h2>

This method inserts a question into the database.

### Usage

```
$forum->InsertQuestion( $title, $description, $categoryID );
```

**$title** is the title/heading of the question.<br /><br />
**$description** is the question description/body.<br /><br />
**$categoryID** is the ID of the category in which the question was posted.<br /><br />

<h2>Count</h2>

This method returns the number of items last loaded from the database.

### Example Usage

```
$forum->Count( );
```

<h2>IsQuestionLiked</h2>

This method checks if a question is liked and returns true or false.

### Example Usage

```
$forum->IsQuestionLiked( $id );
```

**$id** is the ID of the question to check.

<h2>IsQuestionDisliked</h2>

This method checks if a question is disliked and returns true or false.

### Example Usage

```
$forum->IsQuestionDisliked( $id );
```

**$id** is the ID of the question to check.

<h2>LikeQuestion</h2>

This method likes a Question.

_If the question is already liked it simply removes the like, similar to YouTube. But if the question is disliked then the dislike is remove and the question is liked._

### Example Usage

```
$forum->LikeCQuestion( $id );
```

**$id** is the ID of the question to like.

<h2>DislikeQuestion</h2>

This method dislikes a question.

_If the question is already disliked it simply removes the dislike, similar to YouTube. But if the question is liked then the like is remove and the question is disliked._

### Example Usage

```
$forum->DislikeQuestion( $id );
```

**$id** is the ID of the question to dislike.

<h2>CountQuestionLikes</h2>

This method returns the number of likes a question has received.

### Example Usage

```
$forum->CountQuestionLikes( $id );
```

**$id** is the ID of the question that you would like a count of likes for.

<h2>CountQuestionDislikes</h2>

This method returns the number of dislikes a question has received.

### Example Usage

```
$forum->CountQuestionDislikes( $id );
```

**$id** is the ID of the question that you would like a count of dislikes for.

<h2>CountQuestionOveralllikes</h2>

This method returns the difference between the total number of likes and dislikes.

### Example Usage

```
$forum->CountQuestionOveralllikes( $id );
```

**$id** is the ID of the question that you would like a overall like count for.

<h2>FavouriteQuestion</h2>

This method favourites a question for the user.

### Example Usage

```
$forum->FavouriteQuestion( $id );
```

**$id** is the ID of the question that you would like to favourite.

<h2>IsQuestionFavourited</h2>

This method checks if a question is favourited by the user and returns true or false.

### Example Usage

```
$forum->IsQuestionFavourited( $id );
```

**$id** is the ID of the question to check.

<h2>GetFavourites</h2>

This method checks gets all the favourites for a particular user.

### Example Usage

```
$forum->GetFavourites( $userid );
```

**$userid** is the ID of the user to retrieve all the favourites for.

<h2>EditQuestion</h2>

This method edits/updates a question.

### Example Usage

```
$forum->EditQuestion( $id, $title, $description );
```

**$id** is the ID of the question to edit/updates.<br /><br /><br />
**$title** is the new/updated title.<br /><br /><br />
**$description** is the new/updates description.<br /><br /><br />