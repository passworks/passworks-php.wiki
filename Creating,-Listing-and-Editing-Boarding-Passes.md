```php
<?php

require 'vendor/autoload.php';

use Passworks\Client;

// Instantiate the Passworks client
$api = new Passworks\Client('your api username', 'your api key');

// upload a asset (background image)
$api->createAsset('background', '/local-path-to-a-image/image.png');
// create a Boarding Pass campaign
$boarding_campaign_args = array(
  'name'              => "createEventTicketCampaign {$time}",
  'icon_id'           => '51838f55-8d40-4554-be22-03ae685a0a32',
  'background_color'  => '#ffffff',
  'text_color'        => '#000000',
  'label_color'       => '#00000' ,
  'transit_type'      => 'air'
);
$boarding_campaign = $api->createBoardingCampaign($boarding_campaign_args);
print_r($boarding_campaign);

// fetching all boarding passes as an array
print_r($api->getBoardingCampaigns()->toArray());

// add an boarding ticket to the the boarding campaign
$boarding_ticket_args = array(
  'back_fields' => array(
    array(
      'value' => 'Marques de Pombal, Portugal',
      'key'   => 'address',
      'label' => 'Addess'
    )
  )
);
$boarding_pass = $api->createBoardingPass($boarding_campaign->id, $boarding_ticket_args);
print_r($boarding_pass);

// fetch a specific boarding pass
print_r($api->getBoardingPass($boarding_campaign->id, $boarding_pass->id));

// boarding pass data to update the pass
$boarding_pass_update_params  = array(
  'back_fields' => array(
    array(
      'value' => 'Av. da Liberdade, 230',
      'key'   => 'address',
      'label' => 'Addess'
    )
  )
);
$extra = array('push' => false);
$updated_boarding_pass = $api->updateEventTicket($boarding_campaign->id, $boarding_pass->id, $boarding_pass_update_params, $extra);
print_r($updated_boarding_pass);
```