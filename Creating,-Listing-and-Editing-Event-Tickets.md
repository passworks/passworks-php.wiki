```php
<?php

require 'vendor/autoload.php';

use Passworks\Client;

// Instantiate the Passworks client
$api = new Passworks\Client('your api username', 'your api key');

// upload a asset (background image)
$api->createAsset('background', '/local-path-to-a-image/image.png');
// create a event campaign
$event_campaign_args = array(
  'name'              => "createEventTicketCampaign {$time}",
  'icon_id'           => '51838f55-8d40-4554-be22-03ae685a0a32',
  'background_color'  => '#ffffff',
  'text_color'        => '#000000',
  'label_color'       => '#00000'
);
$event_campaign = $api->createEventTicketCampaign($event_campaign_args);
print_r($event_campaign);

// fetch all events campaigns as an array
print_r($api->getEventTicketCampaigns()->toArray());


// add a pass (event ticket) to the event ticket campaign campaign
$event_card_args = array(
  'back_fields' => array(
    array(
      'value' => 'Marques de Pombal, Portugal',
      'key'   => 'address',
      'label' => 'Addess'
    )
  )
);
$event_card = $api->createEventTicket($event_campaign->id, $event_card_args);
print_r($event_card);

// get a specific event ticket
print_r($api->getEventTicket($event_campaign->id, $event_card->id));


// update the event ticket
$event_campaign_update_params  = array(
  'back_fields' => array(
    array(
      'value' => 'Av. da Liberdade, 230',
      'key'   => 'address',
      'label' => 'Addess'
    )
  )
);
$extra              = array('push' => false);
$updated_event_ticket = $api->updateEventTicket($event_campaign->id, $event_card->id, $event_campaign_update_params, $extra);
print_r($updated_event_ticket);
```