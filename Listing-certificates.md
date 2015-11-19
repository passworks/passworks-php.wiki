```php
<?php

require 'vendor/autoload.php';

use Passworks\Client;

// Instantiate the Passworks client
$api = new Passworks\Client('your api username', 'your api key');

// upload a asset (background image)
$api->createAsset('background', '/local-path-to-a-image/image.png');

// Fetch a list of all the certificates.
$certificates = $api->getCertificates();

// Print out every one of them.
foreach($certificates as $certificate){
  print_r($certificate);
}

?>
```