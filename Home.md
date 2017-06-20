<p align="center"><img src="https://my.mixtape.moe/ciqpsv.png"/><br>
Welcome to the <a href="http://satania.moe">satania.moe</a> translation wiki!</p>

***

If you wanna translate the website into another language... Then I guess you're at the right place...

Translating this website is both easy and simple (since these two words mean the same thing) and doesn't require you to know anything about programming. You don't need a GitHub account either.

## Getting the files

You only need two softwares to start translating:
 * [Node.js](https://nodejs.org/en/download/) (You'll want the "LTS" version)
 * An IDE, an IDE is a text editor made for programming, they have many uses outside of programming, so chances are, you already have one, you can use whatever you like, if you don't have an IDE, [you can use Atom](http://atom.io/)

Then you need the source code! It's available freely to everyone!

### [Click here to download the source](https://github.com/Pizzacus/satania.moe/archive/master.zip)

**Or, if you know how to use GitHub**, you should fork this project to your account, then clone that fork to your computer, so you can do a pull request later on, this is more convenient for me, but it's outside the scope of this tutorial, so if you don't know how to do it, don't do it.

Then extract the .zip anywhere you want, of course.

## Preparing the translation

Open a command line in the folder of the project, to do do, go in the folder with the explorer, then click on "File" on the top left, and then click on "Open command prompt".

Once you're there, you just have a few commands to type, and you'll be ready to translate!

Type `npm install --global gulp-cli` and once it's done, type `npm install`, this will download a bunch of files over the internet to prepare the project. If it says that npm is not recognized as a command, you installed node.js wrong, try again.

Then, the last step is to run `gulp add-language`, then enter the name of the language you want to add and everything will be done automagically! If it says that gulp is not recognized as a command, close the command window and open it again...

Once that completes, you're done, you can start translating!

First, you can type `gulp serve` in the command line to run a local version of the website, once you've done that, it should automagically open inside your browser, if it doesn't, go to <http://127.0.0.1:3000/>, the page will reload itself whenever you change something, so it's very convenient!

To translate, go in the `locale` folder inside the `src` folder (not the `dist` folder, do not mix them up), there should be a JSON file named with the two letter abbreviation of your language, open it with your IDE (that's Atom if you downloaded it sooner).

Normally, Atom should be in the "Open with..." submenu, if it's not, you can always open it by launching Atom from your start menu, and then by going into "File" and "Open file..."

## How to edit JSON

JSON is the format we use to store the translation, and it's easy to edit!

A JSON file like ours look like that (note: JSON is more complicated than that, but I'm only showing what you need to know)

```javascript
{
	"value": "This is something you need to translate",
	"HTMLTag": "There <b>might</b> be HTML tags<br>Ignore them",
	"already-out-of-idea": "Err... Idk what else to add",
	"object" : {
		"look": "Ooooo, look, an object!",
		"what-are-objects": "Objects are containers made to group values",
		"way-more-uses": "Well, actually, they have way more uses in programming, but we only use them for that",
		"another-object": {
			"mama-mia": "It's another object, amazing!",
			"infinity": "We can theorically have objects inside objects indefinitly"
		}
	}
}
```

Now, on many lines, you have something like that:
```
"name": "value"
```

All you have to do is to edit the second value **and leave the first one as it is**, and that's it!

Now, in the JSON, you're going to encounter some HTML tags, do not touch them too much, you don't really need to.

A common tag, for example, would be `<b>` which makes a text bold, or `<br />` which returns the line or even `<i class=\"mdi mdi-something\">` which adds icons, you don't need to know them, well, except this one...

## Non-breaking space

You might have noticed that some words have  `&nbsp;` between them instead of regular spaces, this is normal, take a look at this

<p align="center">
<img height="230" width="400"src="https://my.mixtape.moe/iobjeh.png"/>
<img height="230" width="400" src="https://my.mixtape.moe/vobshh.png"/>
</p>

The image on the left has some non-breaking spaces, the image on the right doesn't, it uses the default line-breaking system, and I think we'll all agree that the image on the left is more pleasing to read, that's normal.

Non-breaking spaces look like spaces but behave differently, you know spaces allow words to line-break, well, the non-breaking space... Doesn't do that! It's like glue between the words, they'll always be next to each other...

You should try to use that to balance the lines and, only if possible, to put related words on the same line, like how I made it so "stop saying that" is its own line.

## Once the translation is done

Just send the JSON file to me using discord!

Or do a pull request if you forked the project, that's more convienent for me, but you don't have to.

***

Well, that's it! You're on your way to becoming [Mr.Worldwide](https://my.mixtape.moe/kjqbif.jpg)!