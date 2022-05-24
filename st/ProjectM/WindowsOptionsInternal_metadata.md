Type: Epic.OnlineServices.Platform.WindowsOptionsInternal:
	Base Class: 
		System.ValueType

	Interfaces:
		Epic.OnlineServices.ISettable
		System.IDisposable

	Field: m_ApiVersion
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: False

	Field: m_Reserved
		Type: System.IntPtr
		Offset in Defining Type: 0x8
		Has Default: False

	Field: m_ProductId
		Type: System.IntPtr
		Offset in Defining Type: 0x10
		Has Default: False

	Field: m_SandboxId
		Type: System.IntPtr
		Offset in Defining Type: 0x18
		Has Default: False

	Field: m_ClientCredentials
		Type: Epic.OnlineServices.Platform.ClientCredentialsInternal
		Offset in Defining Type: 0x20
		Has Default: False

	Field: m_IsServer
		Type: System.Int32
		Offset in Defining Type: 0x30
		Has Default: False

	Field: m_EncryptionKey
		Type: System.IntPtr
		Offset in Defining Type: 0x38
		Has Default: False

	Field: m_OverrideCountryCode
		Type: System.IntPtr
		Offset in Defining Type: 0x40
		Has Default: False

	Field: m_OverrideLocaleCode
		Type: System.IntPtr
		Offset in Defining Type: 0x48
		Has Default: False

	Field: m_DeploymentId
		Type: System.IntPtr
		Offset in Defining Type: 0x50
		Has Default: False

	Field: m_Flags
		Type: Epic.OnlineServices.Platform.PlatformFlags
		Offset in Defining Type: 0x58
		Has Default: False

	Field: m_CacheDirectory
		Type: System.IntPtr
		Offset in Defining Type: 0x60
		Has Default: False

	Field: m_TickBudgetInMilliseconds
		Type: System.UInt32
		Offset in Defining Type: 0x68
		Has Default: False

	Field: m_RTCOptions
		Type: System.IntPtr
		Offset in Defining Type: 0x70
		Has Default: False

	Method: set_Reserved:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00DBD5A0
		Ram Offset 0x180dbe1a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.IntPtr
			Default Value: 
	Method: set_ProductId:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A6F4E0
		Ram Offset 0x184a700e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: set_SandboxId:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A6F5D0
		Ram Offset 0x184a701d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: set_ClientCredentials:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A6F230
		Ram Offset 0x184a6fe30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.Platform.ClientCredentials
			Default Value: 
	Method: set_IsServer:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A6F390
		Ram Offset 0x184a6ff90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: set_EncryptionKey:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A6F320
		Ram Offset 0x184a6ff20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: set_OverrideCountryCode:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A6F400
		Ram Offset 0x184a70000
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: set_OverrideLocaleCode:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A6F470
		Ram Offset 0x184a70070
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: set_DeploymentId:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A6F2B0
		Ram Offset 0x184a6feb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: set_Flags:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01A26E90
		Ram Offset 0x181a27a90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.Platform.PlatformFlags
			Default Value: 
	Method: set_CacheDirectory:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A6F1C0
		Ram Offset 0x184a6fdc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: set_TickBudgetInMilliseconds:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x019EF5C0
		Ram Offset 0x1819f01c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.UInt32
			Default Value: 
	Method: set_RTCOptions:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A6F550
		Ram Offset 0x184a70150
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.Platform.WindowsRTCOptions
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A6EE50
		Ram Offset 0x184a6fa50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.Platform.WindowsOptions
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A6F130
		Ram Offset 0x184a6fd30
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A6ED80
		Ram Offset 0x184a6f980
		Virtual Method Slot: 5
