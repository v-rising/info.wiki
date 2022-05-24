Type: ProjectM.UI.AchievementEntry:
	Base Class: 
		StunShared.UI.UIEntry

	Interfaces:

	Field: CanvasGroup
		Type: UnityEngine.CanvasGroup
		Offset in Defining Type: 0x30
		Has Default: False

	Field: ClaimButtonParent
		Type: UnityEngine.GameObject
		Offset in Defining Type: 0x38
		Has Default: False

	Field: ClaimButton
		Type: ProjectM.UI.SimpleStunButton
		Offset in Defining Type: 0x40
		Has Default: False

	Field: Icon
		Type: UnityEngine.UI.Image
		Offset in Defining Type: 0x48
		Has Default: False

	Field: IconTooltip
		Type: UnityEngine.RectTransform
		Offset in Defining Type: 0x50
		Has Default: False

	Field: IconTooltipText
		Type: LocalizedText
		Offset in Defining Type: 0x58
		Has Default: False

	Field: CheckMark
		Type: UnityEngine.RectTransform
		Offset in Defining Type: 0x60
		Has Default: False

	Field: Text_Flavor
		Type: LocalizedText
		Offset in Defining Type: 0x68
		Has Default: False

	Field: Text_Quest
		Type: LocalizedText
		Offset in Defining Type: 0x70
		Has Default: False

	Field: Text_Reward
		Type: LocalizedText
		Offset in Defining Type: 0x78
		Has Default: False

	Field: Motion2DInOut
		Type: StunShared.UI.Motion2DInOut
		Offset in Defining Type: 0x80
		Has Default: False

	Field: Motion2DInOutReward
		Type: StunShared.UI.Motion2DInOut
		Offset in Defining Type: 0x88
		Has Default: False

	Field: QuestTextFormat
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x90
		Has Default: False

	Field: SubTasks
		Type: ProjectM.UI.AchievementSubEntry[]
		Offset in Defining Type: 0xA0
		Has Default: False

	Field: PrefabGUID
		Type: ProjectM.PrefabGUID
		Offset in Defining Type: 0xA8
		Has Default: False

	Field: Achievement
		Type: ProjectM.AchievementEntryData
		Offset in Defining Type: 0xB0
		Has Default: False

	Field: <Refresh>k__BackingField
		Type: System.Boolean
		Offset in Defining Type: 0x118
		Has Default: False

	Field: _BackgroundHover
		Type: System.Boolean
		Offset in Defining Type: 0x119
		Has Default: False

	Method: get_Refresh:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00D77250
		Ram Offset 0x180d77e50
		Virtual Method Slot: 65535

	Method: set_Refresh:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00D77260
		Ram Offset 0x180d77e60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: get_ClaimButtonHover:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00D771F0
		Ram Offset 0x180d77df0
		Virtual Method Slot: 65535

	Method: get_BackgroundHover:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00D771E0
		Ram Offset 0x180d77de0
		Virtual Method Slot: 65535

	Method: SetQuestText:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00D76F60
		Ram Offset 0x180d77b60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: questKey
			Type: StunLocalization.LocalizationKey
			Default Value: 
		Parameter 1:
			Name: color
			Type: System.String
			Default Value: 
		Parameter 2:
			Name: value1
			Type: System.Int32
			Default Value: 
		Parameter 3:
			Name: value2
			Type: System.Int32
			Default Value: 
	Method: SetQuestText:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00D76F30
		Ram Offset 0x180d77b30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: questKey
			Type: StunLocalization.LocalizationKey
			Default Value: 
	Method: OnBackgroundEnter:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00D76EA0
		Ram Offset 0x180d77aa0
		Virtual Method Slot: 65535

	Method: OnBackgroundExit:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00D76EB0
		Ram Offset 0x180d77ab0
		Virtual Method Slot: 65535

	Method: OnIconEnter:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00D76EC0
		Ram Offset 0x180d77ac0
		Virtual Method Slot: 65535

	Method: OnIconExit:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00D76EF0
		Ram Offset 0x180d77af0
		Virtual Method Slot: 65535

	Method: ReInit:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00D76F20
		Ram Offset 0x180d77b20
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00D771D0
		Ram Offset 0x180d77dd0
		Virtual Method Slot: 65535
