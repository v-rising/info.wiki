Type: Epic.OnlineServices.Achievements.UnlockedAchievementInternal:
	Base Class: 
		System.ValueType

	Interfaces:
		Epic.OnlineServices.ISettable
		System.IDisposable

	Field: m_ApiVersion
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: False

	Field: m_AchievementId
		Type: System.IntPtr
		Offset in Defining Type: 0x8
		Has Default: False

	Field: m_UnlockTime
		Type: System.Int64
		Offset in Defining Type: 0x10
		Has Default: False

	Method: get_AchievementId:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x01DC9F70
		Ram Offset 0x181dcb170
		Virtual Method Slot: 65535

	Method: set_AchievementId:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01DCA070
		Ram Offset 0x181dcb270
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_UnlockTime:
		Accessibility: Public
		Return Type: System.Nullable`1<System.DateTimeOffset>
		File Offset 0x01DC9FE0
		Ram Offset 0x181dcb1e0
		Virtual Method Slot: 65535

	Method: set_UnlockTime:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01DCA0E0
		Ram Offset 0x181dcb2e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Nullable`1<System.DateTimeOffset>
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01DC9E70
		Ram Offset 0x181dcb070
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.Achievements.UnlockedAchievement
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01DC9DE0
		Ram Offset 0x181dcafe0
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01DC9D80
		Ram Offset 0x181dcaf80
		Virtual Method Slot: 5
