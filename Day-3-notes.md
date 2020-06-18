#1. We did a quiz about what we learned last class, and I got two wrong.
 2. ide -   Integrated development environment  
    - access to files
     - line numbering
     - code completion!!! (all in Brackets)
 3. LOS TRES AMIGOS:
    - HTML: The builder of the website, it stands for hyper text markup language
    - CSS: The artist, it stands for cascading style sheets, it's for decorating the website
    - JAVASCRIPT: The language of making a website.(Java and Javascript are not the same)
Below is a detailed explanation of what each step means for the html code in Brackets.
'''
<html>
    
    <head>(#it shows that "head" is part of html)
        <title>Covid-19</title>(#this will appear on the tab and also the uppermost title)
        
        <style> <!-- internal -->
            body {
                font-family: sans-serif;(#to set the text in "Roman" font)
                color: dodgerblue;(#to set the color)
            }
            
            .container {(#we have to add a point before the name of the class)
                margin: 30px;(#set the margin)
                background-color: hotpink;
                color: white;
                padding: 30px;
            }
        </style>
        
    </head>

    <body>
        <h1>Covid-19 Dashboard</h1>(#small title)
        <p class="container">(#to create a class)This software will provide timely info about the pandemic.</p>
        <a href="http://cnn.com" target="_blank">CNN</a><br>(#add a link to another website)
        <img src="pikachu.jpg" style="width:300px;(#the size of the image) padding: 20px"> <!-- inline -->
    </body>

</html>
'''