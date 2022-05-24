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
		File Offset 0x02727190
		Ram Offset 0x182728390
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: set_SandboxId:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02727280
		Ram Offset 0x182728480
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: set_ClientCredentials:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02726EE0
		Ram Offset 0x1827280e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.Platform.ClientCredentials
			Default Value: 
	Method: set_IsServer:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02727040
		Ram Offset 0x182728240
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: set_EncryptionKey:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02726FD0
		Ram Offset 0x1827281d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: set_OverrideCountryCode:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x027270B0
		Ram Offset 0x1827282b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: set_OverrideLocaleCode:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02727120
		Ram Offset 0x182728320
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: set_DeploymentId:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02726F60
		Ram Offset 0x182728160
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
		File Offset 0x02726E70
		Ram Offset 0x182728070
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
		File Offset 0x02727200
		Ram Offset 0x182728400
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.Platform.WindowsRTCOptions
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02726B00
		Ram Offset 0x182727d00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.Platform.WindowsOptions
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02726DE0
		Ram Offset 0x182727fe0
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02726A30
		Ram Offset 0x182727c30
		Virtual Method Slot: 5
