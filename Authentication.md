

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

#### args
```php
// Add required api_* arguments
        private function _args($args) {
            $args['api_nonce'] = str_pad(mt_rand(0, 99999999), 8, STR_PAD_LEFT);
            $args['api_timestamp'] = time();

            $args['api_key'] = $this->_key;

            if (!array_key_exists('api_format', $args)) {
                // Use the serialised PHP format,
                // otherwise use format specified in the call() args.
                $args['api_format'] = 'php';
            }

            // Add API kit version
            $args['api_kit'] = 'php-' . $this->_version;

            // Sign the array of arguments
            $args['api_signature'] = $this->_sign($args);
						PC::debug( $args, 'args' );
            return $args;
        }
```

![image](https://cloud.githubusercontent.com/assets/12876929/15870493/13745a9e-2cb6-11e6-9b9e-ca85728fd7f5.png)

- **Signature Base String:** `[api_key]&[api_nonce]&[api_timestamp]&[args]`
  - **Example:** `api_key=XOqEAfxj&api_nonce=31508765&api_timestamp=1465325066&result_limit=1`
  - `$signature = sha1($sbs . $secret);`

### Reference:

- https://developer.jwplayer.com/jw-platform/reference/v1/authentication.html