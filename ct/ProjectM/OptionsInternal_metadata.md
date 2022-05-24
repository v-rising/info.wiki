Type: Epic.OnlineServices.Platform.OptionsInternal:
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
		File Offset 0x01DCA7D0
		Ram Offset 0x181dcb9d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.IntPtr
			Default Value: 
	Method: set_ProductId:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x035E3C80
		Ram Offset 0x1835e4e80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: set_SandboxId:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x035E3D70
		Ram Offset 0x1835e4f70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: set_ClientCredentials:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x035E39D0
		Ram Offset 0x1835e4bd0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.Platform.ClientCredentials
			Default Value: 
	Method: set_IsServer:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x035E3B30
		Ram Offset 0x1835e4d30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: set_EncryptionKey:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x035E3AC0
		Ram Offset 0x1835e4cc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: set_OverrideCountryCode:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x035E3BA0
		Ram Offset 0x1835e4da0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: set_OverrideLocaleCode:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x035E3C10
		Ram Offset 0x1835e4e10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: set_DeploymentId:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x035E3A50
		Ram Offset 0x1835e4c50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: set_Flags:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00E24A80
		Ram Offset 0x180e25c80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.Platform.PlatformFlags
			Default Value: 
	Method: set_CacheDirectory:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x035E3960
		Ram Offset 0x1835e4b60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: set_TickBudgetInMilliseconds:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C82C70
		Ram Offset 0x180c83e70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.UInt32
			Default Value: 
	Method: set_RTCOptions:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x035E3CF0
		Ram Offset 0x1835e4ef0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.Platform.RTCOptions
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x035E3680
		Ram Offset 0x1835e4880
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.Platform.Options
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x035E35F0
		Ram Offset 0x1835e47f0
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x035E3520
		Ram Offset 0x1835e4720
		Virtual Method Slot: 5
