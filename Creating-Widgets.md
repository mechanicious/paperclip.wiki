A widget composes of 3 parts: `localization files`, `logic`,  `view`.

# Localization files
The localization files should follow the traditional "array" conventions, and should be put in the directory `/lang/widgets/{your_widget_name}`. To access your language lines use the `Lang` IoC binding, see [Translator API](http://laravel.com/api/4.2/Illuminate/Translation/Translator.html)

# Logic files
Your widget logic files can be put anywhere inside the project, as far as they get loaded into the project, see [Paperclip Autoloading](https://github.com/mechanicious/paperclip/wiki/Autoloading#auto-loading). An example of a directory structure containing widgets.

![default widgets](http://i.imgur.com/ebNKlyf.png) 

# Logic Implementation
Your widget must implement the `\PaperClip\Support\Contracts\Widget` contract. A typical widget constructor is shown below. Example widget source code: [News Localizator](http://mechanicious.github.io/paperclip/latest/source-class-PaperClip.NewsLocalizer.NewsLocalizer.html)
```php	
public function __construct()
{
	$this->settings = array(
		'title' 			=> 'My Widgets Title',
		'author' 			=> 'John Doe',
		// strictName has to be the same as the class name
		'strictName'			=> 'the name of the declared class',
		'userSettings' 			=> null,
		'description' 			=> '',
		// Viewpath to a file containing widgets html markup
		'bodyTemplateName' 		=> 'path.to.my.widgets.view',
		// A way to identify the user who installs the plugin
		'user_id' 			=> \Auth::id(),
		'previousVersion' 		=> null,
		'currentVersion' 		=> "0.1",
	);

	// Update with the database
	$this->userSettings = $this->getUserSettings();
}
```
# IoC Widget Binding
Register your widget with the IoC Container by creating a `ServiceProvider` and utilize the `Facade` pattern, see [Creating Facades](http://laravel.com/docs/4.2/facades#creating-facades)

# More
[Widget Infrastructure](https://github.com/mechanicious/paperclip/wiki/Widget-Infrastructure)