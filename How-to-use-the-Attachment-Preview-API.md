# What is the attachments preview API? 

Well, My initial thoughts were, it's cool I can grab the entire HTML output of [osTicket](http://osticket.com/), convert it into a [DOMDocument](http://php.net/manual/en/class.domdocument.php) structure, then run my changes in that, then output it.
Cool, works. Pretty fast and safe (no regexes for main functions). 

Yeah.

Ok, what about other plugins? What if someone decides they like my idea, and wants to copy it?
Now we've got two shutdown functions running, two times the entire DOM needs to be rebuilt in memory and then output.. what if the admin decides to install three/four/10 of these plugins? Well (*^&, that could get really slow really fast!
It's probably much better/performant to simply expose this "DOMination" via the Signals system in osTicket. 

Signals are cheap, they only do things when someone connects to the other end. Much like the internals of operating systems or other large programs. 

So, this plugin also exposes a Signal: 'attachments.wrapper', which lets other plugins send it "jobs". Little changes they want to make to the DOMDocument. Could be anything!

## Here's how you'd use it.

Make a normal plugin (folder in /include/plugins/your_plugin)
Add plugin.php (normal plugin.php, just tell osTicket about your plugin, which class to instantiate and where that is etc)
Add your Class YourPlugin.php etc (with the minimum methods).
Inside YourPlugin::bootstrap() you'll want something like this:

```php
 // Create the new element to insert
  $dom = new DOMDocument();
  $element = $dom->createElement('script');
  $element->nodeContent = "var something = {type: 'Thing',}; alert('I can\'t believe that you\'ve done this!?');"; 
 
  // Build a structure to send to the plugin with everything we should need.
  $structure = (object)[
  'element' => $element, // The DOMElement to replace/inject etc.
  'locator' => 'tag', // EG: tag/id/xpath
  'replace_found' => FALSE, // default
  'expression' => 'body' // which tag/id/xpath etc.
  ];
  // Which pages do we operate on? Your plugin will have to decide. If you just want it on tickets, you can use the exposed function from the attachment preview function:
  if(!AttachmentPreviewPlugin::isTicketsView()){ return; }
// Ok, we're good, let's send our structure and edit the dom
  $sendable = array($structure); // You might wish to send multiple structures. You can send many changes in one go
  Signal::send('attachments.wrapper', $this, $sendable);
  ?>
```

## What can I edit? What do those options mean?
The structure object is passed via an array to the `attachments.wrapper` signal. Meaning we can send multiple changes to multiple parts of a page with every signal. The wrapper will process each in turn, so get in first! (or last if you want your's to edit other plugins changes). The documentation for the structure is included in the class, but I'll regurgitate it here, for posterity, and so I can't/won't/don't end up changing it! :D 

Basically, build an object (stdClass) to send in an array to the wrapper.

The object requires certain MINIMUM properties:
* `locator`: "What method do we use to find the insertion point? Options are: xpath,tag,id
* `$structure->locator = "xpath";` Uses a full DOMXPath search through the DOM, so, have a valid expression in [PHP DOMXPath](http://php.net/manual/en/class.domxpath.php) format.
* `$structure->locator = "id";` Uses a custom/hacky html ID search similar to jQuery, except you don't need the #. `//*[@id='{$structure->expression}']` yup. 
* `$structure->locator = "tag";` Simply finds ALL tags that have that name, works fastest when there is only one matching tag, obviously, but can be pretty extensible
* `expression`: "What is the expression we are sending to the Method for the Locator.. ie: if using xpath locator, you need to set the xpath expression here. If you are using 'tag' locator, then simply set the tag here.
* `element`: Required if you are not using `setAttribute`, otherwise there will be nothing to add/replace.

Example: 
To make All links open in a new window you could use 
```php
$s = new stdClass();
$s->locator = 'tag'; 
$s->expression = 'a'; 
$s->setAttribute(array('target'=>'_blank'));
$sendable[] = $s; // pack before sending
```

There are also additional properties:
* `replace_found`: boolean, are we finding and replacing a tag or appending (default). 
* `setAttribute`: array, if you are simply changing an attribute or two, simply set them in here and we'll use the locator/expression to find the item you want to change, ie: 
    ```php 
$structure->setAttribute(array('class'=>'newClass', 'data-thing' => 'New Value!', 'style','border:1px solid black'));
```

Full example: 
```php
// Create an element to inject (the simple/lazy way)
$my_html = <<<HTML
<div class="myclass">
    <span id="something">Words!</span>
    <select id="SELECTOR"><option value="1">Select This</option></select>
</div>
<style>
    div.myclass { margin: 100px; background-color: blue; }
</style>
<script>alert("I can't believe you'd just run this example.. :-)");</script>
<p>Yup, apparently anything will work in here, as long as you balance the tags.</p>
HTML;
$dom = new DOMDocument();
@$dom->loadHTML($my_html);
$structure = (object)[
  'element' => $dom->parentElement,
  'locator' => 'tag',
  'replace_found' => TRUE,
  'expression' => 'body' // Yup, our code will now replace the entire <body> Hope that's what you wanted.
];
$sendable = array($structure); // You might wish to send multiple structures. You can send many changes in one go
Signal::send('attachments.wrapper', $this, $sendable);
```

You can (and should) bundle multiple changes together, rather than sending multiple signals. 
This is because your second signal will override the first! You can only send one per page-request per sending class. I use the class_name($object) of the sender to enforce this, and to ensure that each sender get's their slice. 

My own plugins (custom,public and private!) use this exact mechanism, so it works.