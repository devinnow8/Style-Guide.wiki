# Html and css Documentation:
### HTML Basic Things you Should Follow:

### Tags

  * Heading Tags(h1, h2,h3,h4,h5,h6) :
    *  Always use `h1` in top of the page for its good for SEO purpose.
    *  There is only one `h1` in one page
  
  * Paragraph Tag (p):
    * The `p` element defines a paragraph : Always define paragraph in `p` tag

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
### Important Declarations
* Avoid using !important declarations. 
### Media query in CSS
* If you write this media query @media (max-width: 576px) - this means all css changes will comes under 576px
* If you write this media query @media (min-width: 576px) - this means all css changes will reflect after 576px
* If you write this media query @media (min-width: 576px) and (max-width: 576px) - this means changes will be reflect from 576 to 992