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
		File Offset 0x02780F30
		Ram Offset 0x182782130
		Virtual Method Slot: 65535

	Method: OnButtonClick_Cancel:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00E44B60
		Ram Offset 0x180e45d60
		Virtual Method Slot: 65535

	Method: OnShow:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00C74690
		Ram Offset 0x180c75890
		Virtual Method Slot: 6

	Method: Update:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02783740
		Ram Offset 0x182784940
		Virtual Method Slot: 65535

	Method: Initialize:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02780FD0
		Ram Offset 0x1827821d0
		Virtual Method Slot: 65535

	Method: AddSpacing:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02780820
		Ram Offset 0x182781a20
		Virtual Method Slot: 65535

	Method: AddHeader:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02780600
		Ram Offset 0x182781800
		Virtual Method Slot: 65535

		Parameter 0:
			Name: headerKey
			Type: StunLocalization.LocalizationKey
			Default Value: 
	Method: AddValue:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02780860
		Ram Offset 0x182781a60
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
		File Offset 0x02780470
		Ram Offset 0x182781670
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
		File Offset 0x02780690
		Ram Offset 0x182781890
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
		File Offset 0x02780BB0
		Ram Offset 0x182781db0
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
		File Offset 0x027809C0
		Ram Offset 0x182781bc0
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
		File Offset 0x02780DE0
		Ram Offset 0x182781fe0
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
		File Offset 0x027835C0
		Ram Offset 0x1827847c0
		Virtual Method Slot: 7

	Method: HandleInput:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0277EDA0
		Ram Offset 0x18277ffa0
		Virtual Method Slot: 5

		Parameter 0:
			Name: inputState
			Type: ProjectM.InputState
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01CB0660
		Ram Offset 0x181cb1860
		Virtual Method Slot: 65535
