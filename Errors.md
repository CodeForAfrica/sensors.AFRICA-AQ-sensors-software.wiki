> Previous page: [Installing firmware](Installing-firmware) - Next page: [Assembly of components (circuit)](Assembly-of-components-(circuit))

### Known errors

<details>
    <summary>
        WARNING: library LiquidCrystal_I2C-1.1.3 claims to run on (avr) architecture(s) and may be incompatible with your current board which runs on (esp8266) architecture(s).
    </summary>

    Arduino: 1.8.5 (Linux), Board: "NodeMCU 1.0 (ESP-12E Module), 80 MHz, 4M (1M SPIFFS), v2 Lower Memory, Disabled, None, Only Sketch, 115200"

    WARNING: library LiquidCrystal_I2C-1.1.3 claims to run on (avr) architecture(s) and may be incompatible with your current board which runs on (esp8266) architecture(s).
    /home/cft/CfA/AQ.software/airrohr-firmware/airrohr-firmware.ino: In function 'void sendData(const String&, int, const char*, int, const char*, const char*, const String&)':
    airrohr-firmware:1874: error: no matching function for call to 'Adafruit_FONA::HTTP_POST_start(char*, const __FlashStringHelper*, String&, uint8_t*, size_t, uint16_t*, uint16_t*)'
        if (!fona.HTTP_POST_start((char *) gprs_url, F("application/json"), gprs_request_head, (uint8_t *) gprs_data, strlen(gprs_data), &statuscode, (uint16_t *)&length)) {
                                                                                                                                                                        ^
    /home/cft/CfA/AQ.software/airrohr-firmware/airrohr-firmware.ino:1874:166: note: candidate is:
    In file included from /home/cft/CfA/AQ.software/airrohr-firmware/airrohr-firmware.ino:79:0:
    /home/cft/Arduino/libraries/Adafruit_FONA-1.3.3/Adafruit_FONA.h:172:11: note: boolean Adafruit_FONA::HTTP_POST_start(char*, FONAFlashStringPtr, const uint8_t*, uint16_t, uint16_t*, uint16_t*)
    boolean HTTP_POST_start(char *url, FONAFlashStringPtr contenttype, const uint8_t *postdata, uint16_t postdatalen,  uint16_t *status, uint16_t *datalen);
            ^
    /home/cft/Arduino/libraries/Adafruit_FONA-1.3.3/Adafruit_FONA.h:172:11: note:   candidate expects 6 arguments, 7 provided
        exit status 1
  
</details>

