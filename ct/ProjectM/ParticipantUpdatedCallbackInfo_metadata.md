Type: Epic.OnlineServices.RTCAudio.ParticipantUpdatedCallbackInfo:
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
		Type: Epic.OnlineServices.ProductUserId
		Offset in Defining Type: 0x18
		Has Default: False

	Field: <RoomName>k__BackingField
		Type: System.String
		Offset in Defining Type: 0x20
		Has Default: False

	Field: <ParticipantId>k__BackingField
		Type: Epic.OnlineServices.ProductUserId
		Offset in Defining Type: 0x28
		Has Default: False

	Field: <Speaking>k__BackingField
		Type: System.Boolean
		Offset in Defining Type: 0x30
		Has Default: False

	Field: <AudioStatus>k__BackingField
		Type: Epic.OnlineServices.RTCAudio.RTCAudioStatus
		Offset in Defining Type: 0x34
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
		Return Type: Epic.OnlineServices.ProductUserId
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
			Type: Epic.OnlineServices.ProductUserId
			Default Value: 
	Method: get_RoomName:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x00C74570
		Ram Offset 0x180c75770
		Virtual Method Slot: 65535

	Method: set_RoomName:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00C75F50
		Ram Offset 0x180c77150
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_ParticipantId:
		Accessibility: Public
		Return Type: Epic.OnlineServices.ProductUserId
		File Offset 0x00C71F40
		Ram Offset 0x180c73140
		Virtual Method Slot: 65535

	Method: set_ParticipantId:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00C81A80
		Ram Offset 0x180c82c80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.ProductUserId
			Default Value: 
	Method: get_Speaking:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00D40310
		Ram Offset 0x180d41510
		Virtual Method Slot: 65535

	Method: set_Speaking:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00DCC610
		Ram Offset 0x180dcd810
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: get_AudioStatus:
		Accessibility: Public
		Return Type: Epic.OnlineServices.RTCAudio.RTCAudioStatus
		File Offset 0x00DF27C0
		Ram Offset 0x180df39c0
		Virtual Method Slot: 65535

	Method: set_AudioStatus:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00E6A190
		Ram Offset 0x180e6b390
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.RTCAudio.RTCAudioStatus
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
		File Offset 0x02AC2FF0
		Ram Offset 0x182ac41f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: System.Nullable`1<Epic.OnlineServices.RTCAudio.ParticipantUpdatedCallbackInfoInternal>
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02AC2F10
		Ram Offset 0x182ac4110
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
