```php
<?php

require 'vendor/autoload.php';

use Passworks\Client;

// Instantiate the Passworks client
$api = new Passworks\Client('your api username', 'your api key');

// upload a asset (background image)
$api->createAsset('background', '/local-path-to-a-image/image.png');
  // create a store card / loyalty campaign
  $store_campaign_args = array(
    'name'              => "My Store card / Lotalty campaign",
    'icon_id'           => '51838f55-8d40-4554-be22-03ae685a0a32',
    'background_color'  => '#ffffff',
    'text_color'        => '#000000',
    'label_color'       => '#00000'
  );
  $store_campaign = $api->createStoreCardCampaign($store_campaign_args);
  print_r($store_campaign);

  // list all store card campaigns
  print_r($api->getStoreCardCampaigns()->toArray());


  // add a pass (store card) to the store card campaign
  $store_card_args = array(
    'back_fields' => array(
      array(
        'value' => 'Marques de Pombal, Portugal',
        'key'   => 'address',
        'label' => 'Addess'
      )
    )
  );
  $store_card = $api->createStoreCard($store_campaign->id, $store_card_args);
  print_r($store_card);

  // get a specific store card pass
  print_r($api->getStoreCard($store_campaign->id, $store_card->id));

  // update the store card pass
  $store_update_params  = array(
    'back_fields' => array(
      array(
        'value' => 'Av. da Liberdade, 230',
        'key'   => 'address',
        'label' => 'Addess'
      )
    )
  );
  $extra              = array('push' => false);
  $updated_store_card = $api->updateStoreCard($store_campaign->id, $store_card->id, $store_update_params, $extra);
  print_r($updated_store_card);

?>
```