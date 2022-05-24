Type: Epic.OnlineServices.Achievements.PlayerAchievementInternal:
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

	Field: m_Progress
		Type: System.Double
		Offset in Defining Type: 0x10
		Has Default: False

	Field: m_UnlockTime
		Type: System.Int64
		Offset in Defining Type: 0x18
		Has Default: False

	Field: m_StatInfoCount
		Type: System.Int32
		Offset in Defining Type: 0x20
		Has Default: False

	Field: m_StatInfo
		Type: System.IntPtr
		Offset in Defining Type: 0x28
		Has Default: False

	Field: m_DisplayName
		Type: System.IntPtr
		Offset in Defining Type: 0x30
		Has Default: False

	Field: m_Description
		Type: System.IntPtr
		Offset in Defining Type: 0x38
		Has Default: False

	Field: m_IconURL
		Type: System.IntPtr
		Offset in Defining Type: 0x40
		Has Default: False

	Field: m_FlavorText
		Type: System.IntPtr
		Offset in Defining Type: 0x48
		Has Default: False

	Method: get_AchievementId:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x025AFD10
		Ram Offset 0x1825b0f10
		Virtual Method Slot: 65535

	Method: set_AchievementId:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x025B0060
		Ram Offset 0x1825b1260
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_Progress:
		Accessibility: Public
		Return Type: System.Double
		File Offset 0x02407B60
		Ram Offset 0x182408d60
		Virtual Method Slot: 65535

	Method: set_Progress:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x025B0290
		Ram Offset 0x1825b1490
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Double
			Default Value: 
	Method: get_UnlockTime:
		Accessibility: Public
		Return Type: System.Nullable`1<System.DateTimeOffset>
		File Offset 0x025AFFD0
		Ram Offset 0x1825b11d0
		Virtual Method Slot: 65535

	Method: set_UnlockTime:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x025B0330
		Ram Offset 0x1825b1530
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Nullable`1<System.DateTimeOffset>
			Default Value: 
	Method: get_StatInfo:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Achievements.PlayerStatInfo[]
		File Offset 0x025AFF40
		Ram Offset 0x1825b1140
		Virtual Method Slot: 65535

	Method: set_StatInfo:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x025B02A0
		Ram Offset 0x1825b14a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.Achievements.PlayerStatInfo[]
			Default Value: 
	Method: get_DisplayName:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x025AFDF0
		Ram Offset 0x1825b0ff0
		Virtual Method Slot: 65535

	Method: set_DisplayName:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x025B0140
		Ram Offset 0x1825b1340
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_Description:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x025AFD80
		Ram Offset 0x1825b0f80
		Virtual Method Slot: 65535

	Method: set_Description:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x025B00D0
		Ram Offset 0x1825b12d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_IconURL:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x025AFED0
		Ram Offset 0x1825b10d0
		Virtual Method Slot: 65535

	Method: set_IconURL:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x025B0220
		Ram Offset 0x1825b1420
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_FlavorText:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x025AFE60
		Ram Offset 0x1825b1060
		Virtual Method Slot: 65535

	Method: set_FlavorText:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x025B01B0
		Ram Offset 0x1825b13b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x025AFAC0
		Ram Offset 0x1825b0cc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.Achievements.PlayerAchievement
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x025AFA30
		Ram Offset 0x1825b0c30
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x025AF990
		Ram Offset 0x1825b0b90
		Virtual Method Slot: 5
