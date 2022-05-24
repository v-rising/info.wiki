Type: Epic.OnlineServices.KWS.QueryPermissionsCallbackInfo:
	Base Class: 
		System.Object

	Interfaces:
		Epic.OnlineServices.ICallbackInfo
		Epic.OnlineServices.ISettable

	Field: <ResultCode>k__BackingField
		Type: Epic.OnlineServices.Result
		Offset in Defining Type: 0x10
		Has Default: False

	Field: <ClientData>k__BackingField
		Type: System.Object
		Offset in Defining Type: 0x18
		Has Default: False

	Field: <LocalUserId>k__BackingField
		Type: Epic.OnlineServices.ProductUserId
		Offset in Defining Type: 0x20
		Has Default: False

	Field: <KWSUserId>k__BackingField
		Type: System.String
		Offset in Defining Type: 0x28
		Has Default: False

	Field: <DateOfBirth>k__BackingField
		Type: System.String
		Offset in Defining Type: 0x30
		Has Default: False

	Field: <IsMinor>k__BackingField
		Type: System.Boolean
		Offset in Defining Type: 0x38
		Has Default: False

	Method: get_ResultCode:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x00C71E00
		Ram Offset 0x180c73000
		Virtual Method Slot: 65535

	Method: set_ResultCode:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00DCC620
		Ram Offset 0x180dcd820
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.Result
			Default Value: 
	Method: get_ClientData:
		Accessibility: Public
		Return Type: System.Object
		File Offset 0x00C71E40
		Ram Offset 0x180c73040
		Virtual Method Slot: 4

	Method: set_ClientData:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00C751B0
		Ram Offset 0x180c763b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Object
			Default Value: 
	Method: get_LocalUserId:
		Accessibility: Public
		Return Type: Epic.OnlineServices.ProductUserId
		File Offset 0x00C74570
		Ram Offset 0x180c75770
		Virtual Method Slot: 65535

	Method: set_LocalUserId:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00C75F50
		Ram Offset 0x180c77150
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.ProductUserId
			Default Value: 
	Method: get_KWSUserId:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x00C71F40
		Ram Offset 0x180c73140
		Virtual Method Slot: 65535

	Method: set_KWSUserId:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00C81A80
		Ram Offset 0x180c82c80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_DateOfBirth:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x00C71E20
		Ram Offset 0x180c73020
		Virtual Method Slot: 65535

	Method: set_DateOfBirth:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00C80FC0
		Ram Offset 0x180c821c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_IsMinor:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00D7FCD0
		Ram Offset 0x180d80ed0
		Virtual Method Slot: 65535

	Method: set_IsMinor:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00E60D30
		Ram Offset 0x180e61f30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: GetResultCode:
		Accessibility: Public
		Return Type: System.Nullable`1<Epic.OnlineServices.Result>
		File Offset 0x028EFE80
		Ram Offset 0x1828f1080
		Virtual Method Slot: 5

	Method: Set:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x028EFFB0
		Ram Offset 0x1828f11b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: System.Nullable`1<Epic.OnlineServices.KWS.QueryPermissionsCallbackInfoInternal>
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x028EFED0
		Ram Offset 0x1828f10d0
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
