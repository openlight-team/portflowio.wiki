**So, you've decided to make a theme, huh ?**<br>
You'll see, it's really easy.
***
## Make an html theme
Just make literally anything you want in html, just make sure that your cards can go under each other correctly.
And make sure there's no bugs in your code. Make sure there's a title and a description in meta tags (if you want it official).
**Also, don't forget to put it in php format one you're done**.

Made this as an example :<br>
![code](https://i.imgur.com/2SpuUwI.png)
***
## Making it ready for production
At the moment where cards should start to loop, add this before your card : `<?php while($selection = $select_content->fetch()) {?>`<br>
When your card ends : add this : `<?php } ?>`

So right now, should look like this (i've made an example)<br>
![code](https://i.imgur.com/RFYBJuQ.png)

Now we have beautiful cards, let's make them dynamic !<br>
Put `<?php echo $selection['title']; ?>` where the title should appear.<br>
Put `<?php echo $selection['description']; ?>` where the description should appear.<br>
Put `<?php echo $selection['link']; ?>` where the link should appear (in your code).<br>
Put `<?php echo $selection['btnname']; ?>` where the name of the link/button should appear (only if you have a visible link/button).

Our code should look like that :<br>
![code](https://i.imgur.com/IakSoYE.png)
***
## Title and description
They should appear multiple times

### 1. Meta tags
Just add these tags at their place : `<?php echo $website_name; ?>`, `<?php echo $website_icon; ?>`, `<?php echo $website_color; ?>` and `<?php echo $website_description; ?>`<br>
![code](https://i.imgur.com/odMZyUc.png)

### 2. Anywhere else
Use the same tags and put them where you need, like this :<br>
![code](https://i.imgur.com/CO1L0AG.png)
***
## Your theme is done !
Just put it in **themes** folder of your Portflowio installation, set your theme in config.php, and enjoy your amazing theme !

Here's what I did, but I'm sure you can do really better :<br>
![code](https://i.imgur.com/njJUEpY.png)
