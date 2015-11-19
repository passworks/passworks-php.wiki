```php
<?php

require 'vendor/autoload.php';

use Passworks\Client;

// Instantiate the Passworks client
$api = new Passworks\Client('your api username', 'your api key');

// upload a asset (background image)
$api->createAsset('background', '/local-path-to-a-image/image.png');

// create a event campaign
$generic_campaign_args = array(
  'name'              => "My Event Ticket Campaign",
  'icon_id'           => '51838f55-8d40-4554-be22-03ae685a0a32',
  'background_color'  => '#ffffff',
  'text_color'        => '#000000',
  'label_color'       => '#00000'
);
$generic_campaign = $api->createGenericCampaign($generic_campaign_args);
print_r($generic_campaign);

// list all generic campaigns
print_r($api->getGenericCampaigns()->toArray());


// add a pass (coupon) to the coupon campaign
$generic_pass_args = array(
  'back_fields' => array(
    array(
      'value' => 'Marques de Pombal, Portugal',
      'key'   => 'address',
      'label' => 'Addess'
    )
  )
);
$generic_pass = $api->createGenericPass($generic_campaign->id, $generic_pass_args);
print_r($generic_pass);

// get a specific event ticket
print_r($api->getGenericPass($generic_campaign->id, $generic_pass->id));


// update the event ticket
$generic_campaign_update_params  = array(
  'back_fields' => array(
    array(
      'value' => 'Av. da Liberdade, 230',
      'key'   => 'address',
      'label' => 'Addess'
    )
  )
);
$extra              = array('push' => false);
$updated_generic_pass = $api->updateGenericPass($generic_campaign->id, $generic_pass->id, $generic_campaign_update_params, $extra);
print_r($updated_generic_pass);
```