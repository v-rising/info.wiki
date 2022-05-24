Type: Epic.OnlineServices.Platform.WindowsOptions:
	Base Class: 
		System.Object

	Interfaces:

	Field: <Reserved>k__BackingField
		Type: System.IntPtr
		Offset in Defining Type: 0x10
		Has Default: False

	Field: <ProductId>k__BackingField
		Type: System.String
		Offset in Defining Type: 0x18
		Has Default: False

	Field: <SandboxId>k__BackingField
		Type: System.String
		Offset in Defining Type: 0x20
		Has Default: False

	Field: <ClientCredentials>k__BackingField
		Type: Epic.OnlineServices.Platform.ClientCredentials
		Offset in Defining Type: 0x28
		Has Default: False

	Field: <IsServer>k__BackingField
		Type: System.Boolean
		Offset in Defining Type: 0x30
		Has Default: False

	Field: <EncryptionKey>k__BackingField
		Type: System.String
		Offset in Defining Type: 0x38
		Has Default: False

	Field: <OverrideCountryCode>k__BackingField
		Type: System.String
		Offset in Defining Type: 0x40
		Has Default: False

	Field: <OverrideLocaleCode>k__BackingField
		Type: System.String
		Offset in Defining Type: 0x48
		Has Default: False

	Field: <DeploymentId>k__BackingField
		Type: System.String
		Offset in Defining Type: 0x50
		Has Default: False

	Field: <Flags>k__BackingField
		Type: Epic.OnlineServices.Platform.PlatformFlags
		Offset in Defining Type: 0x58
		Has Default: False

	Field: <CacheDirectory>k__BackingField
		Type: System.String
		Offset in Defining Type: 0x60
		Has Default: False

	Field: <TickBudgetInMilliseconds>k__BackingField
		Type: System.UInt32
		Offset in Defining Type: 0x68
		Has Default: False

	Field: <RTCOptions>k__BackingField
		Type: Epic.OnlineServices.Platform.WindowsRTCOptions
		Offset in Defining Type: 0x70
		Has Default: False

	Method: get_Reserved:
		Accessibility: Public
		Return Type: System.IntPtr
		File Offset 0x0060E810
		Ram Offset 0x18060f410
		Virtual Method Slot: 65535

	Method: set_Reserved:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x004AC520
		Ram Offset 0x1804ad120
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.IntPtr
			Default Value: 
	Method: get_ProductId:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x00616DD0
		Ram Offset 0x1806179d0
		Virtual Method Slot: 65535

	Method: set_ProductId:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00879290
		Ram Offset 0x180879e90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_SandboxId:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x00792F40
		Ram Offset 0x180793b40
		Virtual Method Slot: 65535

	Method: set_SandboxId:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00879280
		Ram Offset 0x180879e80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_ClientCredentials:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Platform.ClientCredentials
		File Offset 0x00879260
		Ram Offset 0x180879e60
		Virtual Method Slot: 65535

	Method: set_ClientCredentials:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00879270
		Ram Offset 0x180879e70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.Platform.ClientCredentials
			Default Value: 
	Method: get_IsServer:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00DE3E90
		Ram Offset 0x180de4a90
		Virtual Method Slot: 65535

	Method: set_IsServer:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0082DD50
		Ram Offset 0x18082e950
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: get_EncryptionKey:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x0077D9D0
		Ram Offset 0x18077e5d0
		Virtual Method Slot: 65535

	Method: set_EncryptionKey:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00879910
		Ram Offset 0x18087a510
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_OverrideCountryCode:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x0010D660
		Ram Offset 0x18010e260
		Virtual Method Slot: 65535

	Method: set_OverrideCountryCode:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0087E930
		Ram Offset 0x18087f530
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_OverrideLocaleCode:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x007C9620
		Ram Offset 0x1807ca220
		Virtual Method Slot: 65535

	Method: set_OverrideLocaleCode:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0087E8E0
		Ram Offset 0x18087f4e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_DeploymentId:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x0010D690
		Ram Offset 0x18010e290
		Virtual Method Slot: 65535

	Method: set_DeploymentId:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0087E920
		Ram Offset 0x18087f520
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_Flags:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Platform.PlatformFlags
		File Offset 0x0087E890
		Ram Offset 0x18087f490
		Virtual Method Slot: 65535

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
	Method: get_CacheDirectory:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x0010D680
		Ram Offset 0x18010e280
		Virtual Method Slot: 65535

	Method: set_CacheDirectory:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0087E8B0
		Ram Offset 0x18087f4b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_TickBudgetInMilliseconds:
		Accessibility: Public
		Return Type: System.UInt32
		File Offset 0x019EF5B0
		Ram Offset 0x1819f01b0
		Virtual Method Slot: 65535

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
	Method: get_RTCOptions:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Platform.WindowsRTCOptions
		File Offset 0x007E8010
		Ram Offset 0x1807e8c10
		Virtual Method Slot: 65535

	Method: set_RTCOptions:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x014E88B0
		Ram Offset 0x1814e94b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.Platform.WindowsRTCOptions
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x000C8910
		Ram Offset 0x1800c9510
		Virtual Method Slot: 65535
