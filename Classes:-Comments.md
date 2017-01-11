# Comments Class

This class provides commenting functionality on a some sort of item like a blog post, it is indended to be used alongside other features.

This class extends the **__Error** class which provides an easy to use error system.

## Contents

1. <a href="#constructor">Constructor</a>
2. <a href="#setmaxnestinglevel">SetMaxNestingLevel</a>
4. <a href="#getmaxnestinglevel">GetMaxNestingLevel</a>
7. <a href="#getcommentsforpostid">GetCommentsForPostID</a>
8. <a href="#getcommentsforuserid">GetCommentsForUserID</a>
9. <a href="#getcommentsforparentid">GetCommentsForParentID</a>
10. <a href="#getcommentsforid">GetCommentsForID</a>
11. <a href="#count">Count</a>
12. <a href="#insertcomment">InsertComment</a>
13. <a href="#editcomment">EditComment</a>
14. <a href="#iscommentliked">IsCommentLiked</a>
15. <a href="#iscommentdisliked">IsCommentDisliked</a>
16. <a href="#likecomment">LikeComment</a>
17. <a href="#dislikecomment">DislikeComment</a>
18. <a href="#countcommentlikes">CountCommentLikes</a>
19. <a href="#countcommentdislikes">CountCommentDislikes</a>
20. <a href="#countcommentoveralllikes">CountCommentOverallLikes</a>

<h2>Constructor</h2>

This simply constructs the class.

### Example Usage:

```
$comments = new Sonar\Comments( $commentsTableName, $likesTableName, $postID );
```

**$commentsTableName** is the table inside of the database that the comments will be stored.<br /><br />
**$likesTableName** is the table inside of the database that the comment likes will be stored.<br /><br />
**$postID** is the post/item that the comments are linked to such as a blog post.

<h2>SetMaxNestingLevel</h2>

This method sets how many levels you can keep commenting down on.

### Example Usage

```
$comments->SetMaxNestingLevel( $maxLevel );
```

**$maxLevel** is the maximum number of nest, including the final nest which can't be commented on.

<h2>GetMaxNestingLevel</h2>

This method returns the maximum number of nesting levels for the comments.

### Example Usage

```
$comments->GetMaxNestingLevel( );
```

<h2>GetCommentsForPostID</h2>

This method returns all comments for a particular post.

### Example Usage

```
$comments->GetCommentsForPostID( $postID, $forceLoad = true );
```

**$postID** is the post to retrieve the comments for.<br /><br />
**$forceLoad** is whether or not you would like to retrieve the comments again from the database. By default this is set to true, you should always force load the first time this is called on a page/view.

<h2>GetCommentsForUserID</h2>

This method returns all comments for a user.

### Example Usage

```
$comments->GetCommentsForUserID( $userID, $forceLoad = true );
```

**$userID** is the user to retrieve the comments for.<br /><br />
**$forceLoad** is whether or not you would like to retrieve the comments again from the database. By default this is set to true, you should always force load the first time this is called on a page/view.

<h2>GetCommentsForParentID</h2>

This method returns all nested comments for a parent comment.

### Example Usage

```
$comments->GetCommentsForParentID( $parentID, $forceLoad = true );
```

**$parentID** is the parent to retrieve the nested comments for.<br /><br />
**$forceLoad** is whether or not you would like to retrieve the comments again from the database. By default this is set to true, you should always force load the first time this is called on a page/view.

<h2>GetCommentForID</h2>

This method returns a single comment based on the unique comments table ID column.

### Example Usage

```
$comments->GetCommentForID( $id, $forceLoad = true );
```

**$id** is the id of the comment you want to retrieve.<br /><br />
**$forceLoad** is whether or not you would like to retrieve the comment again from the database. By default this is set to true, you should always force load the first time this is called on a page/view.

<h2>Count</h2>

This method returns the number of comments for the Post ID that the comments objects was initialised with.

### Example Usage

```
$comments->Count( );
```

<h2>InsertComment</h2>

This method inserts a comment into the database that the comments object was initialised with.

### Example Usage

```
$comments->InsertComment( $comment, $parentID = 0 );
```

**$comment** is the comment to insert into the database.<br /><br />
**$parentID** is whether or not the comment is a comment for another comment. By default this is set to 0 which means it isn't, if it is then set it to the parent comments ID.

<h2>EditComment</h2>

This method edits an existing comment.

### Example Usage

```
$comments->EditComment( $id, $comment );
```

**$id** is the ID of the comment to update.<br /><br />
**$comment** is the new and updated comment.

<h2>IsCommentLiked</h2>

This method checks if a comment is liked and returns true or false.

### Example Usage

```
$comments->IsCommentLiked( $id );
```

**$id** is the ID of the comment to check.

<h2>IsCommentDisliked</h2>

This method checks if a comment is disliked and returns true or false.

### Example Usage

```
$comments->IsCommentDisliked( $id );
```

**$id** is the ID of the comment to check.

<h2>LikeComment</h2>

This method likes a comment.

_If the comment is already liked it simply removes the like, similar to YouTube. But if the comment is disliked then the dislike is remove and the comment is liked._

### Example Usage

```
$comments->LikeComment( $id );
```

**$id** is the ID of the comment to like.

<h2>DislikeComment</h2>

This method dislikes a comment.

_If the comment is already disliked it simply removes the dislike, similar to YouTube. But if the comment is liked then the like is remove and the comment is disliked._

### Example Usage

```
$comments->DislikeComment( $id );
```

**$id** is the ID of the comment to dislike.

<h2>CountCommentLikes</h2>

This method returns the number of likes a comment has received.

### Example Usage

```
$comments->CountCommentLikes( $id );
```

**$id** is the ID of the comment that you would like a count of likes for.

<h2>CountCommentDislikes</h2>

This method returns the number of dislikes a comment has received.

### Example Usage

```
$comments->CountCommentDislikes( $id );
```

**$id** is the ID of the comment that you would like a count of dislikes for.

<h2>CountCommentOveralllikes</h2>

This method returns the difference between the total number of likes and dislikes.

### Example Usage

```
$comments->CountCommentOveralllikes( $id );
```

**$id** is the ID of the comment that you would like a overall like count for.