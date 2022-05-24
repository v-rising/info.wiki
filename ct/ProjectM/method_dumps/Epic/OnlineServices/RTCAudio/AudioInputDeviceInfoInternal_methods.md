Type: AudioInputDeviceInfoInternal


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAudio.AudioInputDeviceInfoInternal
	System.Boolean get_DefaultDevice()
		System.Int32 m_DefaultDevice = this.m_DefaultDevice

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAudio.AudioInputDeviceInfoInternal
	System.Void set_DefaultDevice(System.Boolean value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAudio.AudioInputDeviceInfoInternal
	System.String get_DeviceId()
		System.IntPtr m_DeviceId = this.m_DeviceId

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAudio.AudioInputDeviceInfoInternal
	System.Void set_DeviceId(System.String value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAudio.AudioInputDeviceInfoInternal
	System.String get_DeviceName()

		if (constant1 == 0)
		endif
        
		System.IntPtr m_DeviceName = this.m_DeviceName

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAudio.AudioInputDeviceInfoInternal
	System.Void set_DeviceName(System.String value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAudio.AudioInputDeviceInfoInternal
	System.Void Set(Epic.OnlineServices.RTCAudio.AudioInputDeviceInfo other)

		if (other != 0)

		    System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()

		    System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalSet()

		    System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalSet()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAudio.AudioInputDeviceInfoInternal
	System.Void Set(System.Object other)

		if (other == 0)
		else
		    //UNKNOWN CLASS OFFSET READ HERE
		    ulong local3 = 0
		endif
        

		this.Set()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAudio.AudioInputDeviceInfoInternal
	System.Void Dispose()

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()
		return


