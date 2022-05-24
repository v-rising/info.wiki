Type: Epic.OnlineServices.Achievements.OnUnlockAchievementsCompleteCallbackInfo:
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

	Field: <UserId>k__BackingField
		Type: Epic.OnlineServices.ProductUserId
		Offset in Defining Type: 0x20
		Has Default: False

	Field: <AchievementsCount>k__BackingField
		Type: System.UInt32
		Offset in Defining Type: 0x28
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
	Method: get_UserId:
		Accessibility: Public
		Return Type: Epic.OnlineServices.ProductUserId
		File Offset 0x00C74570
		Ram Offset 0x180c75770
		Virtual Method Slot: 65535

	Method: set_UserId:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00C75F50
		Ram Offset 0x180c77150
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.ProductUserId
			Default Value: 
	Method: get_AchievementsCount:
		Accessibility: Public
		Return Type: System.UInt32
		File Offset 0x00C76B10
		Ram Offset 0x180c77d10
		Virtual Method Slot: 65535

	Method: set_AchievementsCount:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00E48A10
		Ram Offset 0x180e49c10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.UInt32
			Default Value: 
	Method: GetResultCode:
		Accessibility: Public
		Return Type: System.Nullable`1<Epic.OnlineServices.Result>
		File Offset 0x035E2170
		Ram Offset 0x1835e3370
		Virtual Method Slot: 5

	Method: Set:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x035E2420
		Ram Offset 0x1835e3620
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: System.Nullable`1<Epic.OnlineServices.Achievements.OnUnlockAchievementsCompleteCallbackInfoInternal>
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x035E21C0
		Ram Offset 0x1835e33c0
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
