# Html and css Documentation:
### HTML Basic Things you Should Follow:

### Tags
![](https://www.tutorialstonight.com/assets/html/html-tag-types.webp)
  * Heading Tags(h1, h2,h3,h4,h5,h6) :
    *  Always use `h1` in top of the page for its good for SEO purpose.
    *  There is only one `h1` in one page
![](https://i.ytimg.com/vi/40U_CIvIMGU/maxresdefault.jpg)
  * Paragraph Tag (p):
    * The `p` element defines a paragraph : Always define paragraph in `p` tag
![](https://miro.medium.com/max/897/1*7wzysqclJLByh6qT1yqAnQ.png)
### Formatting Elements

  `b` - defines bold text, without any extra importance.
  `strong` - strong importance
  `i` - Italic text
  `em` - Emphasized text
  `mark` - Marked text
  `small` - Smaller text
  `del` - Deleted text
  `ins` - Inserted text
  `sub` - Subscript text
  `sup` - Superscript text

   * Always use `small` tag for smaller text
   * Always use `mark` tag instead of <span> for highlighting text
   * Always use `address` tag instead of li or p tag

### Semantic elements
   Semantic elements have meaningful names which tells about type of content. 
   For example header, footer, table, … etc. HTML5 introduces many 
   semantic elements as  mentioned below which make the code easier to write and understand for the developer as well as instructs the browser 
   on how to treat them. 

![](https://i.ytimg.com/vi/dMAdBe4_2u4/maxresdefault.jpg)

**Use `Semantic` elements for main sections instead of `div`**

## img Tag**
  The <img> tag has two required attributes:
  * src - Specifies the path to the image
  * alt - Specifies an alternate text for the image, if the image for some reason cannot be displayed

## button Tag
   * Inside a `button` element you can put text (and tags like `i`, `b`, `strong`, `br`, `img`, etc.). That is not possible with a button 
   created with the `input` element!
   * when create button only using button tag not div tag and avoid to give height very very needed u can give hight otherwise use padding

## HTML Tables
   HTML tables allow web developers to arrange data into rows and columns
   ### Table Colspan & Rowspan
   To make a cell span over multiple columns, use the colspan attribute

## list
   * Use ul and li tags to create listing not used div or span ## 

# CSS Basic Things you Should Follow
### Naming Conventions
   * instead of this .cardBox use .card-box.
### CSS Selectors
   * use ID selector The element on the page with the specified ID.
   On a given HTML page, each id value should be unique.
### Class Naming
* Use meaningful or generic class names
* Names that are specific and reflect the purpose of the element should be preferred as these are most understandable and the least likely to change.
### Best Practice
* Avoid using `!important` declarations. Use `!important` when there no other way to overwrite the css.
* Suppose if you are using bootstrap you can use bootstrap inline classes as you can use (eg: margin, padding, height etc.)
* Don't use your own custom class in `row`, `container`, give your own custom class after row or container
### Use of Media Query
![](https://miro.medium.com/max/1400/1*wbzR91Dii_SN9_GBEKeg1Q.png)
* If you are using @media (min-width: 576px) - this means all css properties will be reflect greater than and equal to 576px
* If you are using @media (max-width: 576px) - this means all css properties will be reflect less than and equal to 576px
### Flexbox and Grid
![](https://res.cloudinary.com/practicaldev/image/fetch/s--QberGicR--/c_imagga_scale,f_auto,fl_progressive,h_900,q_auto,w_1600/https://ishadeed.com/assets/grid-flex/grid-vs-flexbox-1.png)
* [Flexbox](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_Flexible_Box_Layout) is a one-dimensional layout method for arranging items in rows or columns. Items flex (expand) to fill additional space or shrink to fit into smaller spaces
### Why Flexbox ?
The following simple layout designs are either difficult or impossible to achieve with such tools in any kind of convenient, flexible way
* Vertically centering a block of content inside its parent.
* Making all the children of a container take up an equal amount of the available width/height, regardless of how much width/height is available.
### SCSS
* If you are developing a new project from scratch, make sure you are define varaibles. Suppose you are changing your theme color so you only need change variable color only in one place that change will be reflect in whole project.
* Use inheritance method of scss to avoid repeating css. In every project one or two button will have same design so.
* Use mixins for avoiding repeating common UI.

