Type: Epic.OnlineServices.Auth.LoginStatusChangedCallbackInfo:
	Base Class: 
		System.Object

	Interfaces:
		Epic.OnlineServices.ICallbackInfo
		Epic.OnlineServices.ISettable

	Field: <ClientData>k__BackingField
		Type: System.Object
		Offset in Defining Type: 0x10
		Has Default: False

	Field: <LocalUserId>k__BackingField
		Type: Epic.OnlineServices.EpicAccountId
		Offset in Defining Type: 0x18
		Has Default: False

	Field: <PrevStatus>k__BackingField
		Type: Epic.OnlineServices.LoginStatus
		Offset in Defining Type: 0x20
		Has Default: False

	Field: <CurrentStatus>k__BackingField
		Type: Epic.OnlineServices.LoginStatus
		Offset in Defining Type: 0x24
		Has Default: False

	Method: get_ClientData:
		Accessibility: Public
		Return Type: System.Object
		File Offset 0x0060E810
		Ram Offset 0x18060f410
		Virtual Method Slot: 4

	Method: set_ClientData:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x006664C0
		Ram Offset 0x1806670c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Object
			Default Value: 
	Method: get_LocalUserId:
		Accessibility: Public
		Return Type: Epic.OnlineServices.EpicAccountId
		File Offset 0x00616DD0
		Ram Offset 0x1806179d0
		Virtual Method Slot: 65535

	Method: set_LocalUserId:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00879290
		Ram Offset 0x180879e90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.EpicAccountId
			Default Value: 
	Method: get_PrevStatus:
		Accessibility: Public
		Return Type: Epic.OnlineServices.LoginStatus
		File Offset 0x004BFA40
		Ram Offset 0x1804c0640
		Virtual Method Slot: 65535

	Method: set_PrevStatus:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00D7E250
		Ram Offset 0x180d7ee50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.LoginStatus
			Default Value: 
	Method: get_CurrentStatus:
		Accessibility: Public
		Return Type: Epic.OnlineServices.LoginStatus
		File Offset 0x012E6010
		Ram Offset 0x1812e6c10
		Virtual Method Slot: 65535

	Method: set_CurrentStatus:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x012E6020
		Ram Offset 0x1812e6c20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.LoginStatus
			Default Value: 
	Method: GetResultCode:
		Accessibility: Public
		Return Type: System.Nullable`1<Epic.OnlineServices.Result>
		File Offset 0x0061B9F0
		Ram Offset 0x18061c5f0
		Virtual Method Slot: 5

	Method: Set:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x04C25920
		Ram Offset 0x184c26520
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: System.Nullable`1<Epic.OnlineServices.Auth.LoginStatusChangedCallbackInfoInternal>
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04C254F0
		Ram Offset 0x184c260f0
		Virtual Method Slot: 6

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x000C8910
		Ram Offset 0x1800c9510
		Virtual Method Slot: 65535
