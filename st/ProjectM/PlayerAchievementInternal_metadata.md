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
		File Offset 0x04A57130
		Ram Offset 0x184a57d30
		Virtual Method Slot: 65535

	Method: set_AchievementId:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A57480
		Ram Offset 0x184a58080
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_Progress:
		Accessibility: Public
		Return Type: System.Double
		File Offset 0x00BE0B20
		Ram Offset 0x180be1720
		Virtual Method Slot: 65535

	Method: set_Progress:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A576B0
		Ram Offset 0x184a582b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Double
			Default Value: 
	Method: get_UnlockTime:
		Accessibility: Public
		Return Type: System.Nullable`1<System.DateTimeOffset>
		File Offset 0x04A573F0
		Ram Offset 0x184a57ff0
		Virtual Method Slot: 65535

	Method: set_UnlockTime:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A57750
		Ram Offset 0x184a58350
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Nullable`1<System.DateTimeOffset>
			Default Value: 
	Method: get_StatInfo:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Achievements.PlayerStatInfo[]
		File Offset 0x04A57360
		Ram Offset 0x184a57f60
		Virtual Method Slot: 65535

	Method: set_StatInfo:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A576C0
		Ram Offset 0x184a582c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.Achievements.PlayerStatInfo[]
			Default Value: 
	Method: get_DisplayName:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x04A57210
		Ram Offset 0x184a57e10
		Virtual Method Slot: 65535

	Method: set_DisplayName:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A57560
		Ram Offset 0x184a58160
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_Description:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x04A571A0
		Ram Offset 0x184a57da0
		Virtual Method Slot: 65535

	Method: set_Description:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A574F0
		Ram Offset 0x184a580f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_IconURL:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x04A572F0
		Ram Offset 0x184a57ef0
		Virtual Method Slot: 65535

	Method: set_IconURL:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A57640
		Ram Offset 0x184a58240
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_FlavorText:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x04A57280
		Ram Offset 0x184a57e80
		Virtual Method Slot: 65535

	Method: set_FlavorText:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A575D0
		Ram Offset 0x184a581d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A56EE0
		Ram Offset 0x184a57ae0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.Achievements.PlayerAchievement
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A56E50
		Ram Offset 0x184a57a50
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A56DB0
		Ram Offset 0x184a579b0
		Virtual Method Slot: 5
