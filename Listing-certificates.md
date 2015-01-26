```php
<?

// Fetch a list of all the certificates.
$certificates = $api->getCertificates();

// Print out every one of them.
foreach($certificates as $certificate){
  print_r($certificate);
}

?>
```