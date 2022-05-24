Type: AudioOutputDeviceInfo


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAudio.AudioOutputDeviceInfo
	System.Boolean get_DefaultDevice()
		System.Boolean DefaultDevice = this.<DefaultDevice>k__BackingField
		return DefaultDevice



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAudio.AudioOutputDeviceInfo
	System.Void set_DefaultDevice(System.Boolean value)
		this.<DefaultDevice>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAudio.AudioOutputDeviceInfo
	System.String get_DeviceId()
		System.String DeviceId = this.<DeviceId>k__BackingField
		return DeviceId



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAudio.AudioOutputDeviceInfo
	System.Void set_DeviceId(System.String value)
		this.<DeviceId>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAudio.AudioOutputDeviceInfo
	System.String get_DeviceName()
		System.String DeviceName = this.<DeviceName>k__BackingField
		return DeviceName



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAudio.AudioOutputDeviceInfo
	System.Void set_DeviceName(System.String value)
		this.<DeviceName>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAudio.AudioOutputDeviceInfo
	System.Void Set(System.Nullable`1<Epic.OnlineServices.RTCAudio.AudioOutputDeviceInfoInternal> other)

		if ( != 0)

		    T value = .Value

		    System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		    this.<DefaultDevice>k__BackingField = local4

		    T value2 = .Value

		    System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalGet()
		    this.<DeviceId>k__BackingField = local9

		    T value3 = .Value

		    System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalGet()
		    this.<DeviceName>k__BackingField = local13
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAudio.AudioOutputDeviceInfo
	System.Void Set(System.Object other)

		if (constant6 != 0)

		    if ("{il2cpp array field il2cppMethodInfo->}" != other)
                goto INSN_18494162B
            endif
		endif
        

		T value = .Value

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		this.<DefaultDevice>k__BackingField = boolean

		T value2 = .Value
		ulong local6 = 0

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalGet()
		this.<DeviceId>k__BackingField = AudioOutputDeviceInfoInternal

		T value3 = .Value

		System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalGet()
		this.<DeviceName>k__BackingField = AudioOutputDeviceInfoInternal
		return

		INSN_18494162B:



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAudio.AudioOutputDeviceInfo
	System.Void .ctor()

		base..ctor()
		return


