> **Important:** This documentation is still under construction, methods and/or properties may be missing  or not fully documented

<br>

This is the method to allow to [Form::options()](https://github.com/jprieton/jpwp-toolkit/wiki/Form-class#formoptions) method to add a shorthand to options. In this example add a shorthand to fill a select with several colors options.

## Using a class (recomended)

Create a class to handle the shorthand

```php
// Load the OptionsHandler interface
use JPToolkit\HtmlHelper\Interfaces\OptionsHandler as InterfaceOptionsHandler;

/**
 * Add the `colors` shorthand to the Form:.options method
 */
class OptionsColorsHandler implements InterfaceOptionsHandler {

  /**
   * Adds OptionsHandler methods
   */
  use \JPToolkit\HtmlHelper\Traits\OptionsHandler;

  /**
   * The options handler name
   *
   * @var     string
   */
  private $handler = 'colors';

  /**
   * Parse the shorthand
   *
   * @param   string $options The options handler.
   * @return  array
   */
  public function parse_shorthand_handler( $options ) {
    $colors = [
        '#FFFFFF' => __( 'White', 'your-textdomain' ),
        '#808080' => __( 'Gray', 'your-textdomain' ),
        '#000000' => __( 'Black', 'your-textdomain' ),
        '#FF0000' => __( 'Red', 'your-textdomain' ),
        '#FFFF00' => __( 'Yellow', 'your-textdomain' ),
        '#008000' => __( 'Green', 'your-textdomain' ),
        '#0000FF' => __( 'Blue', 'your-textdomain' ),         
    ];

    return $colors;
  }

}
```

In your `functions.php`

```php
// Is assumed that is included the class file
function add_form_options_handler() {
   new OptionsColorsHandler();
}
add_action( 'init', 'add_form_options_handler' );
```

## Using a filter

```php

```





In your template

```php
use JPToolkit\HtmlHelper\Form;

echo Form::select( 'colors' );
```



