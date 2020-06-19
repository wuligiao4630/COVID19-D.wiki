# * We reviewed from last class and did a quiz.
  * Google Material Design: the goal is to make every button dynamic and like paper.
  * https: Hypertext transfer protocol secure, without the "s", this website will not be secured.
  * We also learned a [Third materialize party](https://materializecss.com/grid.html)
  * '''
<html>
    
    <head>
        <title>Covid-19</title>
        
        <!-- Compiled and minified CSS -->
        <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/materialize/1.0.0/css/materialize.min.css">

        <!-- Compiled and minified JavaScript -->
        <script src="https://cdnjs.cloudflare.com/ajax/libs/materialize/1.0.0/js/materialize.min.js"></script>
        
        <link href="https://fonts.googleapis.com/icon?family=Material+Icons" rel="stylesheet">
        
        <style>
            .nav-wrapper {
                background-color: grey;
                padding-left: 20px;
            }
        </style>

</head>
'''
* We made a lot of changes based on our index.html code from last class.
* We copy pasted a lot of things from [materialize](https://materializecss.com/getting-started.html), but we can also rewrite or modify them on our own, however, it will be a bit more difficult than it seems.
* For the new codes, we are basically adding the background and the heading of the website to decorate it.
* "nav" stands for navigation and it's part of the content section of the website.
'''
 <body>
        
        <nav>
            <div class="nav-wrapper">
              <a href="#" class="brand-logo"><i class="material-icons">android</i></a>
              <ul id="nav-mobile" class="right hide-on-med-and-down">
                <li><a href="sass.html">Sass</a></li>
                <li><a href="badges.html">Components</a></li>
                <li><a href="collapsible.html">JavaScript</a></li>
              </ul>
            </div>
        </nav>
        
        <div class="row">
          <div class="col s12 m3 l3 red">List</div>
          <div class="col s12 m6 l6 orange">Map</div>
          <div class="col s12 m3 l3 yellow">Graph</div>
        </div>
        
        <h1>Covid-19 Dashboard</h1>
        <p class="container">This software will provide timely info about the pandemic.</p>
        <a href="http://cnn.com" target="_blank">CNN</a><br>
        <img src="pikachu.jpg" style="width:300px; padding: 20px"> <!-- inline -->
    
        <footer class="page-footer">
          <div class="container">
            <div class="row">
              <div class="col l6 s12">
                <h5 class="white-text">Footer Content</h5>
                <p class="grey-text text-lighten-4">You can use rows and columns here to organize your footer content.</p>
              </div>
              <div class="col l4 offset-l2 s12">
                <h5 class="white-text">Links</h5>
                <ul>
                  <li><a class="grey-text text-lighten-3" href="#!">Link 1</a></li>
                  <li><a class="grey-text text-lighten-3" href="#!">Link 2</a></li>
                  <li><a class="grey-text text-lighten-3" href="#!">Link 3</a></li>
                  <li><a class="grey-text text-lighten-3" href="#!">Link 4</a></li>
                </ul>
              </div>
            </div>
          </div>
          <div class="footer-copyright">
            <div class="container">
            © 2014 Copyright Text
            <a class="grey-text text-lighten-4 right" href="#!">More Links</a>
            </div>
          </div>
        </footer>
    
    </body>

</html>
'''
* the class of "brand logo" is just what it literally is, and we can also create a logo by ourselves, but it will be a little bit harder.
* badge is the "floating 3d" button, and in Google, sometimes it's an add button.
* "right hide-med-and-down": it means the buttons on the right top side will disappear when the website's width is at a certain length.
* Next, we created a lot of classes. For example, "page-footer", "row", "column" and so on.
'''
<div class="row">
          <div class="col s12 m3 l3 red">List</div>
          <div class="col s12 m6 l6 orange">Map</div>
          <div class="col s12 m3 l3 yellow">Graph</div>
        </div>
'''
* Here, this means that the middle column will always be the widest no matter how big the website or the screen is. 
* We can also use rows and columns to organize the footer, but usually in the footer, there will be the copyright. In this code, we have a 2014 copyright text.
