# HTML-Theoretical Questions

## Question no 0:
**What is HTML and difference between HTML and HTML5?**

## Answer:

**HTML:** HTML stands for HyperText Markup Language. It is used to create web pages.It is what puts text, links, and images onto a screen.

**HTML5:** is the latest version with new features like audio, video, semantic tags, and better support for mobile.

**code**

```html
<!DOCTYPE html>
<html>
<head>
    <title>My First Page</title>
</head>
<body>

    <h1>Hello World!</h1>
    <p>Welcome to my simple web page.</p>

</body>
</html>
```

```html
<!-- HTML5 example -->
<video controls>
  <source src="video.mp4" type="video/mp4">
</video>
```

 ## Question no 1:
 **What are semantic HTML tags?**
## Answer:
Semantic HTML tags are tags that describe the meaning of the content clearly.
important in html:
these tags are important in html because they make code easy to understand.they improve SEO.
EXAMPLE:
```html
<header>
<footer>
<section>
```

## Question no 2:
**Difference between ```<div> and <span>```?**
## Answer:
```<div> and <span>``` are both container tags but they work differently.
```<div>```
it is a block level element.
it take full width
used for large section of a web page.
```<span>```
it is an inline elememt.
it takes only required width.
Used for small text styling.

## Question no 3:
**Explain the difference detween Block-level elements vs Inline elements?**
## Answer:
Block elements start on a new line and take full width (e.g. div, p).

Inline elements do not start on a new line and take only needed space (e.g. span, a).
## Question no 4:
**What is the Purpose of the  DOCTYPE declaration in html?**
## Answer:
DOCTYPE tells the browser which version of HTML is being used.it help the browser display the webpage correctly.

example:
```<!DOCTYPE html>```

## Question no 5:
**What is the difference between id and class attributes?**
## Answer:
id =id is unique and used for one element only.
class = reusable and You can apply the exact same class name to multiple elements on the same page.

Example:

```
<div id="header">Header</div>
<div class="box">Box 1</div>
<div class="box">Box 2</div>
```

## Question no 6:
**How do you create a form in HTML? Which input types are commonly used?**
## Answer:
Forms are used to take user input.
Common inputs: text, password, email, button.

Example:

```
<form>
  <input type="text" placeholder="Name">
  <input type="email" placeholder="Email">
  <input type="password" placeholder="Password">
  <button>Submit</button>
</form>
```

## Question no 7:
**What are meta tags in HTML and why are they used?**
## Answer:
Meta tags give information about the webpage.

Used:

SEO, charset, responsive design.

## Question no 8:
**Explain the purpose of the alt attribute in the <img> tag?**
## Answer:
The alt shows text if image doesn’t load and helps screen readers.used when image does not load and a screen reader is used.

Example:

```<img src="pic.jpg" alt="A beautiful scenery">```

## Question no 9:
**How do you make an image clickable in HTML?**
## Answer:
Wrap image inside <a> tag.

Example:

```
<a href="https://google.com">
  <img src="image.jpg" alt="Click image">
</a>
```

## Question no 10:
**What is the difference between JPG, PNG, SVG, and WebP image formats in web development?**
## Answer:
JPG : small size, good for photos and compressed image.
PNG : supports transparent background.
SVG : vector image format that does not lose quality.
WebP : modern format with smaller size and good quality.

## Question no 11:
**What are semantic tags introduced in HTML5 such as``` <header>, <footer>, <section>, and <article>```?**
## Answer:
Semantic tags in html5 describe different parts of a webpage.

Tags like:
```
<header> : top section
<footer> : bottom section
<section> : page section
<article> : independent content
They make structure clear.
```

## Question no 12:
**What is the difference between ```<script>```, async, and defer in HTML?**
## Answer:
script = normal loading and stops html loading until the script loads.

async = loads the script parallel and runs immediately.

defer = loads parallel but runs after HTML.html is fully loaded.


## Question no 13:
**How do you embed audio and video in HTML5?**
## Answer:
Html5 provide audio and video tags in embed media.

Examples:
```
AUDIO EXAMPLE:
<audio controls>
  <source src="audio.mp3" type="audio/mp3">
</audio>

VIDEO EXAMPLE:
<video controls>
  <source src="video.mp4" type="video/mp4">
</video>
```

## Question no 14:
**What is the difference between relative paths and absolute paths in HTML?**
## Answer:
Relative = used local folder location.
Absolute = used full URLs.

relative example:
```
<img src="images/pic.jpg">  
```

Absolute example:
```
<img src="https://site.com/pic.jpg">
```

## Question no 15:
**What are data attributes in HTML (data-*)? Where are they used?**
## Answer:
Used to store custom data in HTML.they are commonly used in java script.

Example:
```
<div data-user="123">User Profile</div>
```

## Question no 16:
**What is the purpose of the viewport meta tag in responsive web design?**
## Answer:
Makes website responsive on mobile.

```
<meta name="viewport" content="width=device-width, initial-scale=1.0">
```

## Question no 17:
**How can you improve SEO using HTML?**
## Answer:
SEO can be improved in html by:
Use semantic tags
Add meta description
Use alt text
Use proper headings

```
<meta name="description" content="Learn HTML easily">
<h1>HTML Guide</h1>
```

## Question no 18:
**What are accessibility best practices in HTML?**
## Answer:
Accessibility best practice in html include:
Use alt text
Use semantic tags
Good contrast
Keyboard navigation support

## Question no 19:
**What is the difference between ```<strong> vs <b> and <em> vs <i>``` tags?**
## Answer:
```<strong>``` = important text (SEO + bold)
```<b>``` = only bold
```<em>``` = emphasized (italic meaning)
```<i>``` = italic only

Example:
```
<strong>Important</strong>
<b>Bold text</b>
<em>Emphasis</em>
<i>Italic</i>
```













