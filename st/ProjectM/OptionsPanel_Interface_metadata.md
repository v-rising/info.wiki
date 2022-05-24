Type: ProjectM.UI.OptionsPanel_Interface:
	Base Class: 
		StunShared.UI.StunGUIBehaviour

	Interfaces:

	Nested Types:
		ProjectM.UI.OptionsPanel_Interface/<>c__DisplayClass29_0

	Field: ContentNode
		Type: UnityEngine.RectTransform
		Offset in Defining Type: 0x28
		Has Default: False

	Field: CheckboxPrefab
		Type: ProjectM.UI.Options_Control_Checkbox
		Offset in Defining Type: 0x30
		Has Default: False

	Field: CategoryHeaderPrefab
		Type: ProjectM.UI.OptionsCategoryHeader
		Offset in Defining Type: 0x38
		Has Default: False

	Field: DropdownPrefab
		Type: ProjectM.UI.Options_Control_Dropdown
		Offset in Defining Type: 0x40
		Has Default: False

	Field: SliderPrefab
		Type: ProjectM.UI.Options_Control_Slider
		Offset in Defining Type: 0x48
		Has Default: False

	Field: LK_Interface
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x50
		Has Default: False

	Field: LK_Language
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x60
		Has Default: False

	Field: LK_HUD
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x70
		Has Default: False

	Field: LK_StreamerMode
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x80
		Has Default: False

	Field: LK_LockedMinimapRotation
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x90
		Has Default: False

	Field: LK_FadeOutBuildMenu
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0xA0
		Has Default: False

	Field: LK_ChatSize
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0xB0
		Has Default: False

	Field: LK_ShowChatTimeStamps
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0xC0
		Has Default: False

	Field: LK_Value
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0xD0
		Has Default: False

	Field: LK_ShowGlobalChat
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0xE0
		Has Default: False

	Field: LK_SteamRichPresenceEnabled
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0xF0
		Has Default: False

	Field: LK_ConsoleEnabled
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x100
		Has Default: False

	Field: LK_AllowFriendsToJoinThroughSteam
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x110
		Has Default: False

	Field: LK_SkipIntroCinematic
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x120
		Has Default: False

	Field: LK_ToggleEquipMode
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x130
		Has Default: False

	Field: LK_Privacy
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x140
		Has Default: False

	Field: LK_AnalyticsOptedIn
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x150
		Has Default: False

	Field: _ClientSettings
		Type: ProjectM.ClientSettings
		Offset in Defining Type: 0x160
		Has Default: False

	Field: _Settings
		Type: ProjectM.InterfaceSettings
		Offset in Defining Type: 0x168
		Has Default: False

	Method: Start:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04B5A320
		Ram Offset 0x184b5af20
		Virtual Method Slot: 65535

	Method: AddHeader:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04B59B10
		Ram Offset 0x184b5a710
		Virtual Method Slot: 65535

		Parameter 0:
			Name: textKey
			Type: StunLocalization.LocalizationKey
			Default Value: 
	Method: AddToggle:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04B5A240
		Ram Offset 0x184b5ae40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: textKey
			Type: StunLocalization.LocalizationKey
			Default Value: 
		Parameter 1:
			Name: initValueFunc
			Type: System.Func`1<System.Boolean>
			Default Value: 
		Parameter 2:
			Name: onValueChange
			Type: UnityEngine.Events.UnityAction`1<System.Boolean>
			Default Value: 
	Method: AddSlider:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04B5A150
		Ram Offset 0x184b5ad50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: textKey
			Type: StunLocalization.LocalizationKey
			Default Value: 
		Parameter 1:
			Name: valueKey
			Type: StunLocalization.LocalizationKey
			Default Value: 
		Parameter 2:
			Name: minValue
			Type: System.Single
			Default Value: 
		Parameter 3:
			Name: maxValue
			Type: System.Single
			Default Value: 
		Parameter 4:
			Name: initValue
			Type: System.Single
			Default Value: 
		Parameter 5:
			Name: onValueChange
			Type: UnityEngine.Events.UnityAction`1<System.Single>
			Default Value: 
		Parameter 6:
			Name: displayValueTransformer
			Type: System.Func`2<System.Single, System.Single>
			Default Value: 
	Method: DisplayValueTransform:
		Accessibility: Private
		Return Type: System.Single
		File Offset 0x04B5A280
		Ram Offset 0x184b5ae80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Single
			Default Value: 
	Method: AddLocalizationDropdown:
		Accessibility: Private
		Return Type: ProjectM.UI.Options_Control_Dropdown
		File Offset 0x04B59B40
		Ram Offset 0x184b5a740
		Virtual Method Slot: 65535

		Parameter 0:
			Name: textKey
			Type: StunLocalization.LocalizationKey
			Default Value: 
	Method: ToggleAnalytics:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04B5ABA0
		Ram Offset 0x184b5b7a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: OnDisable:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04B5A290
		Ram Offset 0x184b5ae90
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0072EE30
		Ram Offset 0x18072fa30
		Virtual Method Slot: 65535

	Method: <Start>b__24_0:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x04B5ABE0
		Ram Offset 0x184b5b7e0
		Virtual Method Slot: 65535

	Method: <Start>b__24_1:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04B5AD50
		Ram Offset 0x184b5b950
		Virtual Method Slot: 65535

		Parameter 0:
			Name: v
			Type: System.Boolean
			Default Value: 
	Method: <Start>b__24_2:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x04B5AD70
		Ram Offset 0x184b5b970
		Virtual Method Slot: 65535

	Method: <Start>b__24_3:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04B5AD90
		Ram Offset 0x184b5b990
		Virtual Method Slot: 65535

		Parameter 0:
			Name: v
			Type: System.Boolean
			Default Value: 
	Method: <Start>b__24_4:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x04B5ADB0
		Ram Offset 0x184b5b9b0
		Virtual Method Slot: 65535

	Method: <Start>b__24_5:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04B5ADD0
		Ram Offset 0x184b5b9d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: v
			Type: System.Boolean
			Default Value: 
	Method: <Start>b__24_6:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x04B5ADF0
		Ram Offset 0x184b5b9f0
		Virtual Method Slot: 65535

	Method: <Start>b__24_7:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04B5AE20
		Ram Offset 0x184b5ba20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: v
			Type: System.Boolean
			Default Value: 
	Method: <Start>b__24_8:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x04B5AE50
		Ram Offset 0x184b5ba50
		Virtual Method Slot: 65535

	Method: <Start>b__24_9:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04B5AE70
		Ram Offset 0x184b5ba70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: v
			Type: System.Boolean
			Default Value: 
	Method: <Start>b__24_10:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x04B5AC00
		Ram Offset 0x184b5b800
		Virtual Method Slot: 65535

	Method: <Start>b__24_11:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04B5AC20
		Ram Offset 0x184b5b820
		Virtual Method Slot: 65535

		Parameter 0:
			Name: v
			Type: System.Boolean
			Default Value: 
	Method: <Start>b__24_12:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x04B5AC40
		Ram Offset 0x184b5b840
		Virtual Method Slot: 65535

	Method: <Start>b__24_13:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04B5AC60
		Ram Offset 0x184b5b860
		Virtual Method Slot: 65535

		Parameter 0:
			Name: v
			Type: System.Boolean
			Default Value: 
	Method: <Start>b__24_14:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04B5AC80
		Ram Offset 0x184b5b880
		Virtual Method Slot: 65535

		Parameter 0:
			Name: x
			Type: System.Single
			Default Value: 
	Method: <Start>b__24_15:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x04B5ACA0
		Ram Offset 0x184b5b8a0
		Virtual Method Slot: 65535

	Method: <Start>b__24_16:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04B5ACC0
		Ram Offset 0x184b5b8c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: v
			Type: System.Boolean
			Default Value: 
	Method: <Start>b__24_17:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x04B5ACE0
		Ram Offset 0x184b5b8e0
		Virtual Method Slot: 65535

	Method: <Start>b__24_18:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04B5AD00
		Ram Offset 0x184b5b900
		Virtual Method Slot: 65535

		Parameter 0:
			Name: v
			Type: System.Boolean
			Default Value: 
	Method: <Start>b__24_19:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x04B5AD20
		Ram Offset 0x184b5b920
		Virtual Method Slot: 65535

	Method: <Start>b__24_20:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04B5ABA0
		Ram Offset 0x184b5b7a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: v
			Type: System.Boolean
			Default Value: 