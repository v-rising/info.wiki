Type: ProjectM.UI.AchievementSubEntry:
	Base Class: 
		StunShared.UI.StunGUIBehaviour

	Interfaces:

	Field: Text
		Type: LocalizedText
		Offset in Defining Type: 0x28
		Has Default: False

	Field: Check
		Type: UnityEngine.RectTransform
		Offset in Defining Type: 0x30
		Has Default: False

	Field: HeaderTextFormat
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x38
		Has Default: False

	Field: _HeaderTextString
		Type: StunLocalization.LocalizedString
		Offset in Defining Type: 0x48
		Has Default: False

	Method: SetQuestText:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00D77270
		Ram Offset 0x180d77e70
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
		File Offset 0x00D774E0
		Ram Offset 0x180d780e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: questKey
			Type: StunLocalization.LocalizationKey
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0072EE30
		Ram Offset 0x18072fa30
		Virtual Method Slot: 65535
