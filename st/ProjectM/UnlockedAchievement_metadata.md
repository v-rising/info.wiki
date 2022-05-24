Type: Epic.OnlineServices.Achievements.UnlockedAchievement:
	Base Class: 
		System.Object

	Interfaces:
		Epic.OnlineServices.ISettable

	Field: <AchievementId>k__BackingField
		Type: System.String
		Offset in Defining Type: 0x10
		Has Default: False

	Field: <UnlockTime>k__BackingField
		Type: System.Nullable`1<System.DateTimeOffset>
		Offset in Defining Type: 0x18
		Has Default: False

	Method: get_AchievementId:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x0060E810
		Ram Offset 0x18060f410
		Virtual Method Slot: 65535

	Method: set_AchievementId:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x006664C0
		Ram Offset 0x1806670c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_UnlockTime:
		Accessibility: Public
		Return Type: System.Nullable`1<System.DateTimeOffset>
		File Offset 0x00D4CE20
		Ram Offset 0x180d4da20
		Virtual Method Slot: 65535

	Method: set_UnlockTime:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0478E6D0
		Ram Offset 0x18478f2d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Nullable`1<System.DateTimeOffset>
			Default Value: 
	Method: Set:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x0478E360
		Ram Offset 0x18478ef60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: System.Nullable`1<Epic.OnlineServices.Achievements.UnlockedAchievementInternal>
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0478E4D0
		Ram Offset 0x18478f0d0
		Virtual Method Slot: 4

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
