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

## <a name="advanced_bluetooth"></a> Creating a Bluetooth Provider and Request
Create a resource provider class to acquire the device address:

	using Material.Infrastructure.Credentials;
	using Material.Metadata;

	namespace Material.Infrastructure.ProtectedResources
	{
		[CredentialType(typeof(BluetoothCredentials))]        
		public partial class MyBluetoothDevice : BluetoothResourceProvider
		{
		}
	}
    
Create a request to access the GATT characteristic. The static classes `BluetoothServices` and `BluetoothCharacteristics` contain the assigned numbers for all approved bluetooth services and characteristics respectively. A conversion function should be written on a characteristic by characteristic basis to convert the raw `byte[]` reading into a string.

    using System;
    using Material.Infrastructure.Bluetooth;
    using Material.Infrastructure.ProtectedResources;
    using Material.Metadata;

    namespace Material.Infrastructure.Requests
    {       
        [ServiceType(typeof(MyBluetoothDevice))]        
        public partial class MyBluetoothDeviceBloodPressureRate : BluetoothRequest
        {
            public override BluetoothSpecification Characteristic => 
                BluetoothCharacteristics.BloodPressureMeasurement;

            public override Func<byte[], string> CharacteristicConverter =>
                (data) => data.ToString();

            public override BluetoothSpecification Service => 
                BluetoothServices.BloodPressure;
        }
    }