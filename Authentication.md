

All four following API authentication parameters MUST be always present in the API call:
  - `api_key`
  - `api_timestamp`
  - `api_nonce`
  - generated `api_signature`

#### api_key
Your account API key. Example: `XOqEAfxj`

#### api_timestamp
```php
$args['api_timestamp'] = time();
```

#### api_nonce
```php
$args['api_nonce'] = str_pad(mt_rand(0, 99999999), 8, STR_PAD_LEFT);
```

#### api_signature
```php
$args['api_signature'] = $this->_sign($args);
```

```php
// Sign API call arguments
        private function _sign($args) {
            ksort($args);
            $sbs = "";
            foreach ($args as $key => $value) {
                if ($sbs != "") {
                    $sbs .= "&";
                }
                // Construct Signature Base String
                $sbs .= $this->_urlencode($key) . "=" . $this->_urlencode($value);
            }

            // Add shared secret to the Signature Base String and generate the signature
            $signature = sha1($sbs . $this->_secret);

            return $signature;
        }
```

![image](https://cloud.githubusercontent.com/assets/12876929/15869874/d7794c54-2cb3-11e6-8dcc-20fa97e42593.png)


### Reference:

- https://developer.jwplayer.com/jw-platform/reference/v1/authentication.html