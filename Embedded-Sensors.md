## <a name="bluetooth"></a> Bluetooth

    BluetoothCredentials credentials = await new BluetoothApp<Mioalpha>()
                                                    .GetBluetoothCredentialsAsync()
                                                    .ConfigureAwait(false);
                                            
    BluetoothResponse result = await new BluetoothRequester()
                                            .MakeBluetoothRequestAsync<MioHeartRate>(credentials)
                                            .ConfigureAwait(false);

To connect to a custom Bluetooth GATT device, see [Creating a Bluetooth Provider and Request](#advanced_bluetooth)

## <a name="device"></a> Device (SMS/GPS)
To request the current GPS position:

    GPSResponse result = await new GPSRequester()
                                    .MakeGPSRequestAsync()
                                    .ConfigureAwait(false);
                            
(Android only) To request a list of SMS currently in inbox or sent:

    SMSResponse results = await new SMSRequester()
                                        .MakeSMSRequestAsync()
                                        .ConfigureAwait(false);
                            
The SMS results can also be filtered by a date:

    DateTime dateFilter = System.DateTime.Today;
    SMSResponse results = await new SMSRequester()
                    		.MakeSMSRequestAsync(dateFilter)
                    		.ConfigureAwait(false);