Type: Stunlock.Fmod.RuntimeUtils:
	Base Class: 
		System.Object

	Interfaces:

	Static Field: BankExtension
		Type: System.String
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: .bank

	Method: GetCommonPlatformPath:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x02FF7E90
		Ram Offset 0x182ff9090
		Virtual Method Slot: 65535

		Parameter 0:
			Name: path
			Type: System.String
			Default Value: 
	Method: ToFMODVector:
		Accessibility: Public
		Return Type: FMOD.VECTOR
		File Offset 0x02FF8180
		Ram Offset 0x182ff9380
		Virtual Method Slot: 65535

		Parameter 0:
			Name: vec
			Type: UnityEngine.Vector3
			Default Value: 
	Method: To3DAttributes:
		Accessibility: Public
		Return Type: FMOD.ATTRIBUTES_3D
		File Offset 0x02FF7F60
		Ram Offset 0x182ff9160
		Virtual Method Slot: 65535

		Parameter 0:
			Name: pos
			Type: UnityEngine.Vector3
			Default Value: 
	Method: To3DAttributes:
		Accessibility: Public
		Return Type: FMOD.ATTRIBUTES_3D
		File Offset 0x02FF8060
		Ram Offset 0x182ff9260
		Virtual Method Slot: 65535

		Parameter 0:
			Name: transform
			Type: UnityEngine.Transform
			Default Value: 
	Method: GetCurrentPlatform:
		Accessibility: Public
		Return Type: Stunlock.Fmod.FMODPlatform
		File Offset 0x00DADD40
		Ram Offset 0x180daef40
		Virtual Method Slot: 65535

	Method: GetBankPath:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x02FF7DD0
		Ram Offset 0x182ff8fd0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: bankName
			Type: System.String
			Default Value: 
	Method: GetPluginPath:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x02FF7EE0
		Ram Offset 0x182ff90e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: pluginName
			Type: System.String
			Default Value: 
	Method: EnforceLibraryOrder:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02FF7D00
		Ram Offset 0x182ff8f00
		Virtual Method Slot: 65535

	Method: VerifyPlatformLibsExist:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x02FF81C0
		Ram Offset 0x182ff93c0
		Virtual Method Slot: 65535
