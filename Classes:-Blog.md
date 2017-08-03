# Blog Class

This class provides simple blog functionality, it is not intended to replace the blogging capabilities of something like WordPress.

This class extends the **__Error** class which provides an easy to use error system.

## Contents

1. <a href="#constructor">Constructor</a>
2. <a href="#insertpost">InsertPost</a>
3. <a href="#getallposts">GetAllPosts</a>

<h2>Constructor</h2>

This simply constructs the class.

### Example Usage:

```
$blog = new Sonar\Blog( );
```

<h2>InsertPost</h2>

This method inserts a post into the database.

### Example Usage

```
$blog->InsertPost( $title, $highlight, $body );
```

**$title** is the heading/title of the blog post.<br /><br />
**$highlight** is a highlight which can be used to feature a blog post. Can be left empty like so "".<br /><br />
**$body** is the main text of the blog post.

<h2>GetAllPosts</h2>

This method retrieves all the blog posts from the database.

### Example Usage

```
$blog->GetAllPosts( $order, $forceLoad = true );
```

**$order** is how you would like to order the posts, either by ascending or descending order using the following parameters "asc" or "desc" respectively.<br /><br />
**$forceLoad** is whether or not you want to retrieve the posts from the database again. By default it is set to true forcing the retrieval of posts from the database every time.