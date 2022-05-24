Type: ProjectM.UI.Popup_ServerSettingDetails:
	Base Class: 
		ProjectM.UI.SimplePopupBase

	Interfaces:

	Field: CancelButton
		Type: ProjectM.UI.SimpleStunButton
		Offset in Defining Type: 0x18
		Has Default: False

	Field: SettingsLocalizationMapping
		Type: GameBalanceSettingsMapping
		Offset in Defining Type: 0x20
		Has Default: False

	Field: LoadingRect
		Type: UnityEngine.RectTransform
		Offset in Defining Type: 0x28
		Has Default: False

	Field: ContentRect
		Type: UnityEngine.RectTransform
		Offset in Defining Type: 0x30
		Has Default: False

	Field: ContentParent
		Type: UnityEngine.RectTransform
		Offset in Defining Type: 0x38
		Has Default: False

	Field: HeaderEntry
		Type: LocalizedText
		Offset in Defining Type: 0x40
		Has Default: False

	Field: SpacingEntry
		Type: UnityEngine.RectTransform
		Offset in Defining Type: 0x48
		Has Default: False

	Field: SettingEntry
		Type: ProjectM.UI.Popup_ServerSettingDetails_SettingEntry
		Offset in Defining Type: 0x50
		Has Default: False

	Field: Settings
		Type: System.Nullable`1<ProjectM.ServerGameBalanceSettings>
		Offset in Defining Type: 0x58
		Has Default: False

	Field: _Initialized
		Type: System.Boolean
		Offset in Defining Type: 0x644
		Has Default: False

	Method: Awake:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00F84590
		Ram Offset 0x180f85190
		Virtual Method Slot: 65535

	Method: OnButtonClick_Cancel:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00F82440
		Ram Offset 0x180f83040
		Virtual Method Slot: 65535

	Method: OnShow:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x000C8930
		Ram Offset 0x1800c9530
		Virtual Method Slot: 6

	Method: Update:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00F86DA0
		Ram Offset 0x180f879a0
		Virtual Method Slot: 65535

	Method: Initialize:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00F84630
		Ram Offset 0x180f85230
		Virtual Method Slot: 65535

	Method: AddSpacing:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00F83E80
		Ram Offset 0x180f84a80
		Virtual Method Slot: 65535

	Method: AddHeader:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00F83C60
		Ram Offset 0x180f84860
		Virtual Method Slot: 65535

		Parameter 0:
			Name: headerKey
			Type: StunLocalization.LocalizationKey
			Default Value: 
	Method: AddValue:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00F83EC0
		Ram Offset 0x180f84ac0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: identifier
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: valueKey
			Type: StunLocalization.LocalizationKey
			Default Value: 
	Method: AddEnabledValue:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00F83AD0
		Ram Offset 0x180f846d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: identifier
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: AddOnOffValue:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00F83CF0
		Ram Offset 0x180f848f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: identifier
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: AddValue:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00F84210
		Ram Offset 0x180f84e10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: identifier
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: value
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: nameValue
			Type: System.Int32
			Default Value: 0
	Method: AddValue:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00F84020
		Ram Offset 0x180f84c20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: identifier
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: value
			Type: System.Single
			Default Value: 
	Method: AddValue:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00F84440
		Ram Offset 0x180f85040
		Virtual Method Slot: 65535

		Parameter 0:
			Name: identifier
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: value
			Type: System.String
			Default Value: 
	Method: OnClose:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00F86C20
		Ram Offset 0x180f87820
		Virtual Method Slot: 7

	Method: HandleInput:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00F823D0
		Ram Offset 0x180f82fd0
		Virtual Method Slot: 5

		Parameter 0:
			Name: inputState
			Type: ProjectM.InputState
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0072EE30
		Ram Offset 0x18072fa30
		Virtual Method Slot: 65535
