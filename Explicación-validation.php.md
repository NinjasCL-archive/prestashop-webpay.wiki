# Validation.php

Este es la explicación del algoritmo que utiliza *validation.php* (el que se encuentra junto a *webpaykcc.php*)

El plugin funciona utilizando los archivos dentro del directorio * lib-webpaykcc * y las funciones internas de prestashop.


Las primeras líneas incluyen los archivos necesarios para el funcionamiento del plugin.

En la línea 23 se definen los archivos a incluir.

```php

// Archivos Prestashop
include(dirname(__FILE__).'/../../config/config.inc.php');
include(dirname(__FILE__).'/../../init.php');

// Biblioteca de funciones de utilidad
include_once (_PS_MODULE_DIR_ . 'webpaykcc/lib-webpaykcc/webpay.php');

// Clase principal del plugin
include_once (_PS_MODULE_DIR_ . 'webpaykcc/webpaykcc.php');

```

Luego dentro del método * confirm() * se ejecuta toda la lógica que debe tener para validar el pago. Las primeras líneas son usadas para definir variables y métodos necesarios para la ejecución del algoritmo. Además de verificar si las variables necesarias tienen valores o están vacías.

Un método de utilidad es el definido en la línea 161. El cual permite obtener el monto total del carro de compra que está guardado en la base de datos de prestashop.

```php

$getOrderTotalAmount = function($cart) {
	$order_total = 0;
	
	if($cart) {
		// Redondea el valor del monto a cero decimales
		$order_total = Tools::ps_round(floatval(
		$cart->getOrderTotal(true, Cart::BOTH)), 0);
	}

	return $order_total;
};
```

El proceso de validación comienza en la línea 175. Ejecuta diversas comprobaciones como la respuesta entregada, la existencia de la orden y carro de compra.

```php

// Response must be OK

if(!is_null($response) && $response == KCC_OK_RESPONSE) {

	$logger("Response OK");

	// Cart and Order must exist
	if(isset($order->id) && isset($cart->id)) {
		 $logger("Cart and Order Exists");
		 ...
```

Luego continúa con la comprobación del archivo cache generado al momento de creación del carro de compra. Verificando que las variables entregadas vía *POST* son iguales a las almacenadas en el archivo de caché. Esto comienza en la línea 185. En ésta versión solamente se utiliza *exec*, la opción de perl todavía no está implementada.

```php

    // Now we must check the log file
        if(isset($session_id) && file_exists($tbk_log_path)) {

          $logger("Log path File Exists");

          // Open the log file
          $tbk_log = fopen($tbk_log_path, 'r');

          // Put everything inside in a string
          $tbk_log_string = fgets($tbk_log);

          fclose($tbk_log);

          // $tbk_details is an array
          // separated by semicolon
          $tbk_details = explode(';', $tbk_log_string);

          // Detail count must be > 0
          if (isset($tbk_details) && count($tbk_details) >= 1) {

            $logger("TBK Details exists");

            // Check kcc path
            if(!(is_null($kccPath) || $kccPath == '')) {

              // We must check with the cgi
              // so we need to create a cache
              // with all the $_POST params

              $tbk_total = $tbk_details[0];

              $tbk_order_id = $tbk_details[1];

              $tbk_cache = fopen($tbk_cache_path, 'w+');

              // Write all the vars to cache
              foreach ($_POST as $tbk_key => $tbk_value) {

                fwrite($tbk_cache, "$tbk_key=$tbk_value&");
              }

              fclose($tbk_cache);

              // Execute the CGI Check Script
              $logger("Start CGI Verification Process");

              if(KCC_USE_EXEC) {

                $logger("Using Exec");

                // Store the result in $tbk_result
                // executing the script with the log cache file
                // as param

                $command = $kccPath . KCC_CGI_CHECK . ' ' . $tbk_cache_path;

                exec($command , $tbk_result);


              } else {
                // Use perl
                // TODO: Implement Perl Someday
                $logger("Using Perl");
              }

              // Check the result
              if (isset($tbk_result[0]) && $tbk_result[0] == KCC_VERIFICATION_OK) {

                $logger("CGI Verification OK");

```

Finalmente en la línea 255 se verifica que la orden y carro esten correctas e iguales a las almacenadas en cache. verifica tambien que el carro de compra tenga el monto igual a lo almacenado en la base de datos.

```php

 // Check Order

                if(isset($order->id) &&
                   trim($order_id) == trim($tbk_order_id) &&
                   trim($cart->id) == trim($tbk_order_id)) {

                  $logger("Orders are Equal");

                  // Check Amount

                  $order_amount = $getOrderTotalAmount($cart);

                  // Needed 00 at the end
                  $tbk_order_amount = $order_amount . '00';

                  if(isset($tbk_total) &&
                     isset($tbk_total_amount) &&
                     $tbk_total == $tbk_order_amount &&
                     $tbk_total == $tbk_total_amount &&
                     $tbk_total_amount == $tbk_order_amount) {

                      // Everything is OK
                      $result = KCC_ACCEPTED_RESULT;
                      $error_message = null;

											$basic_check_completed = true;

											$logger("Amount are Equal");
											$logger("SHOULD ACCEPT RESULT");

```

 Si el estado no esta pagado (esperando pago). El algoritmo continúa cambiando el estado del carro de compra a pagado o fracaso, dependiendo del resultado de las comprobaciones previas, en la línea 374.

```php


// This is the last step of verification
if($order->current_state == $order_waiting_payment) {
	$order->setCurrentState($order_status);

```

La última comprobación es realizada en la línea 468, donde verifica que el resultado final es aceptado. Si este no es aceptado se verifica la respuesta entregada por Transbank. Si la respuesta está entre -8 y -1 el resultado final debe ser ACEPTADO (no importando si el estado del carro fue fracaso).

```php

// Send transbank the result
    if($result == KCC_ACCEPTED_RESULT) {

      $logger("SUCCESS");

    } else {

      // If the final result is not accepted
      // Check the response.

      // Result must be Accepted
      // if there is a response
      // but its value is not OK (0)
      // and between -8 and -1
      $message = "FAILURE";

      if(isset($response) && 
         is_numeric($response) && 
         $response >= -8 &&
         $response <= -1) {
         	
            $result = KCC_ACCEPTED_RESULT;
            $message .= " with ACCEPTED RESULT (Response != 0) Response: $response";
      }

      $logger($message);

    }

```
