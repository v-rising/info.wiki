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
		File Offset 0x00C71E30
		Ram Offset 0x180c73030
		Virtual Method Slot: 4

	Method: set_ClientData:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00C81A60
		Ram Offset 0x180c82c60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Object
			Default Value: 
	Method: get_LocalUserId:
		Accessibility: Public
		Return Type: Epic.OnlineServices.EpicAccountId
		File Offset 0x00C71E40
		Ram Offset 0x180c73040
		Virtual Method Slot: 65535

	Method: set_LocalUserId:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00C751B0
		Ram Offset 0x180c763b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.EpicAccountId
			Default Value: 
	Method: get_PrevStatus:
		Accessibility: Public
		Return Type: Epic.OnlineServices.LoginStatus
		File Offset 0x00D29A80
		Ram Offset 0x180d2ac80
		Virtual Method Slot: 65535

	Method: set_PrevStatus:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00D7A390
		Ram Offset 0x180d7b590
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.LoginStatus
			Default Value: 
	Method: get_CurrentStatus:
		Accessibility: Public
		Return Type: Epic.OnlineServices.LoginStatus
		File Offset 0x00DBDC70
		Ram Offset 0x180dbee70
		Virtual Method Slot: 65535

	Method: set_CurrentStatus:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00DBDB10
		Ram Offset 0x180dbed10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.LoginStatus
			Default Value: 
	Method: GetResultCode:
		Accessibility: Public
		Return Type: System.Nullable`1<Epic.OnlineServices.Result>
		File Offset 0x00C796F0
		Ram Offset 0x180c7a8f0
		Virtual Method Slot: 5

	Method: Set:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x02EFA5D0
		Ram Offset 0x182efb7d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: System.Nullable`1<Epic.OnlineServices.Auth.LoginStatusChangedCallbackInfoInternal>
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02EFA1A0
		Ram Offset 0x182efb3a0
		Virtual Method Slot: 6

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C796E0
		Ram Offset 0x180c7a8e0
		Virtual Method Slot: 65535
