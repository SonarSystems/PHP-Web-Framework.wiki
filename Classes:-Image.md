# Image Class

This class provides a system for image manipulation and retrievel.

This class extends the **__Error** class which provides an easy to use error system.

## Contents

1. <a href="#constructor">Constructor</a>
2. <a href="#gifsearch">GifSearch</a>
3. <a href="#giftrendingsearch">GifTrendingSearch</a>
4. <a href="#gifrandomsearch">GifRandomSearch</a>
5. <a href="#getallgifresults">GetAllGifResults</a>
6. <a href="#getallgifurls">GetAllGifURLs</a>


<h2>Constructor</h2>

This simply constructs the class.

### Example Usage:

```
$image = new Sonar\Image( );
```

<h2>GifSearch</h2>

This method searches for Gif's based on a search query.

### Usage

```
$image->GifSearch( $searchQuery, $limit = 5 );
```

**$searchQuery** is the query to search Gif's for.<br /><br />
**$limit** is an optional maximum limit for the number of search results.<br /><br />

### Example

```
$image->GifSearch( "star wars", 50 );
```

<h2>GifTrendingSearch</h2>

This method searches for trending Gif's.

### Usage

```
$image->GifTrendingSearch( $limit = 5 );
```

**$limit** is an optional maximum limit for the number of search results.<br /><br />

### Example

```
$image->GifTrendingSearch( 50 );
```

<h2>GifRandomSearch</h2>

This method searches for a random Gif.

### Usage

```
$image->GifRandomSearch( $tag = "" );
```

**$tag** is an optional tag to filter the random results.<br /><br />

### Example

```
$image->GifRandomSearch( "gaming" );
```

<h2>GetAllGifResults</h2>

This method gets a decoded JSON array of all the results.

### Usage

```
$image->GetAllGifResults(  );
```

<h2>GetAllGifURLs</h2>

This method gets all the URLS of the Gif's.

### Usage

```
$image->GetAllGifURLs( $size = "original" );
```

**$size** is an optional parameter to change the size of the image, valid parameters are "small" and "original".<br /><br />

### Example

```
$image->GetAllGifURLs( "small" );
```