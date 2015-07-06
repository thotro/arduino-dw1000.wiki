### Features and design intentions:
 * Fully _encapsulated SPI communication_ with the chip

 * Fully _encapsulated interrupt handling_ by means of custom callback handlers; available is
   * on sent (a message has been successfully sent)
   * on receive (a message has been successfully received and its transmitted data is available)
   * on receive error (something in between message detection and decoding went wrong)
   * on receive timeout (only useful if timeouts are enabled and enabling timeouts is still a TODO :-)
   * on receive timestamp available (might be useful for ranging applications)

 * Simple device status querying

 * Simple and _comprehensible configuration API_ general for the device, RX and TX

 * _Automatic tuning_ of the chip (i.e. according to device configuration and as indicated at the various places in the spec)

 * Simple control over _multiple connected modules_ with one Arduino

 * Dedicated API for _timestamp handling_ (i.e. for delayed sending, timestamp based computations, etc.)