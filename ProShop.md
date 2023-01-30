````````````
# # # React E-Commerce Website Step-Step.


## ## ## Environment Setup
Create the environment - create a folder for the project.
Create-react-app frontend to create the frontend environment for the site.
Npm start to open the site and create the skeleton react files.

[note: react is a single-page-application framework so initially it creates a single index.html page]
Setup
Cleanup the boilerplate information:

Cleanup unwanted code - eg comments in index.html.
Change <title> to the Project name.
Cleanup App.js - empty the function.
Empty index.css completely.	
Git Setup
Setup the basic Git environment:
Move gitignore file to the root (not frontend) and remove all git files from App folder using rm-rf .git
Add .env to gitignore
In the root folder initiate the git environment:
Git init.
Git add .
Git status
Git commit -m ‘comment’ to push to local repo.
Component Setup
Header & Footer Components

Create a components folder.
Create Header.jsx and RAFCE (React Arrow Function Component) to create a boilerplate.
Do the same for the Footer.jsx			
Install Bootstrap
You can download the CSS file that you want from Bootstrap or from Bootswatch.com - both have a whole framework of styles - copy the CSS file into the SRC folder.

May have a bootstrap.min.css folder to copy into SRC.

Import the file into index.js

Install react Bootstrap by npm i react-bootstrap



App.JS
Setup a <container> as the main section, and import Container from react-bootstrap into App.js  Create a container inside header and footer.

Import Row and Col into App.js and use for formatting Rows and Columns within the container.

Push the footer down by adding CSS in dindex.css <main> - use min.height=80vh.
Header.JS
Copy the NavBar code from Bootstrap or Bootswatch and configure it how you want it.
Index.HTML
Import the fonts CDN - you can download the fonts CDN  for Font Awesome from CDNJS.COM.  Add the code snippet to index.html which is always in the Public folder and applies across the site.
Header.JS
Add icons to the login and cart items in the Navbar using Font Awesome.  
Images
Create an image folder in Public and copy any images that you want to use into Image.
Products.JS
Setup the Product component - create products.js in components. This is a temporary file containing an array of products / and their details 


HomeScreen.JS
Setup a screens folder, and create a Homescreen.JS file.  Boilerplate with RAFCE, and import products from products file.

Within the HomeScreen component we want to bring in a list of the products and present them in columns - so will need to map through the products array.

<h1>Latest Products</h1>
        <Row>
            {products.map(product =>(
                <Col key={product._id} sm={12} md={6} lg={4} xl={3} >
                   <Product product={product} />
                </Col>
            ))}
        </Row>


App.JS
Add Products to App.JS, as a component in your main Apps container.
Product.js
Create the Product function in Products using a Bootstrap CARD - and bring the Product ID and Card Image into the Card function - all the card product details are brought in in this component - image / title.

Review code to make this clear - See the Card function within the Product component - use this to bring in product details onto the cards - image / title / reviews / price.
Rating.JS
Create a Rating component, and boilerplate using RAFCE.  

Import Rating into Product.js - this will bring in the Rating component and allow you to use product.rating

 Create the Rating component - which returns a star based on the score - need to create 5 spans with the various scores and then use the correct bootstrap stars within the score rating.  Quite a neat way to execute this.  

Need to pass the de-structured values into Rating - value, text, color.
React Router
This section was tricky because of the difference between Node 6 and Node 5.  There is a video in the course that outlines the differences - but essentially use ELEMENTS instead of components and wrap everything in <Routes>.

Npm i react-router-dom and react-router-bootstrap
App.JS
Import {BrowserRouter as Router } from react-router-dom.

Wrap the return in <Router> so that it surrounds the entire application.

Create the paths you need - eg route path= ‘/’ element={Homescreen} creates the path to the Home page.


ProductScreen.JS
Create a new component ProdusctScreen.JS and boilerplate RAFCE.

Import this into App.JS and add in a basic <Div>Product </Div> for now.

Add a route in App.JS to Product - <Route path= ‘/product’ element = {ProductScreen}

If you have any ‘a’ tags’ remove them - and utilize Link to instead (will need to import Linl from react-router-dom.  This will make it a true single page application and improve performance.  May see this in Product.JS and Header.JS - eg Cart / Login links.
ProductScreen.JS
Import Link from react-router-dom
Import {Row, Col, Image, ListGroup, Card, Button} from react-bootstrap
Import Rating
Import products

Look at the code - need to set up the ProductScreen to pull through the product details from the json file - the UseParams element does this.

Create a Go back Button in there [see code]

Look at the structure of Row/Col - and how it is used to bring in Product details.

Add the Price and In Stoc / Out of Stock using a Bootstrap Card and ListGroup.Item

Add a Button to Checkout.


