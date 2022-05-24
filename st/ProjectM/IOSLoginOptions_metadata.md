Type: Epic.OnlineServices.Auth.IOSLoginOptions:
	Base Class: 
		System.Object

	Interfaces:

	Field: <Credentials>k__BackingField
		Type: Epic.OnlineServices.Auth.IOSCredentials
		Offset in Defining Type: 0x10
		Has Default: False

	Field: <ScopeFlags>k__BackingField
		Type: Epic.OnlineServices.Auth.AuthScopeFlags
		Offset in Defining Type: 0x18
		Has Default: False

	Method: get_Credentials:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Auth.IOSCredentials
		File Offset 0x0060E810
		Ram Offset 0x18060f410
		Virtual Method Slot: 65535

	Method: set_Credentials:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x006664C0
		Ram Offset 0x1806670c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.Auth.IOSCredentials
			Default Value: 
	Method: get_ScopeFlags:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Auth.AuthScopeFlags
		File Offset 0x005DA200
		Ram Offset 0x1805dae00
		Virtual Method Slot: 65535

	Method: set_ScopeFlags:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x005DA210
		Ram Offset 0x1805dae10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.Auth.AuthScopeFlags
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x000C8910
		Ram Offset 0x1800c9510
		Virtual Method Slot: 65535
