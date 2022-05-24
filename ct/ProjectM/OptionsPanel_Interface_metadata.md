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
		File Offset 0x02AB9B40
		Ram Offset 0x182abad40
		Virtual Method Slot: 65535

	Method: AddHeader:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02AB9330
		Ram Offset 0x182aba530
		Virtual Method Slot: 65535

		Parameter 0:
			Name: textKey
			Type: StunLocalization.LocalizationKey
			Default Value: 
	Method: AddToggle:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02AB9A60
		Ram Offset 0x182abac60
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
		File Offset 0x02AB9970
		Ram Offset 0x182abab70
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
		File Offset 0x02AB9AA0
		Ram Offset 0x182abaca0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Single
			Default Value: 
	Method: AddLocalizationDropdown:
		Accessibility: Private
		Return Type: ProjectM.UI.Options_Control_Dropdown
		File Offset 0x02AB9360
		Ram Offset 0x182aba560
		Virtual Method Slot: 65535

		Parameter 0:
			Name: textKey
			Type: StunLocalization.LocalizationKey
			Default Value: 
	Method: ToggleAnalytics:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02ABA3C0
		Ram Offset 0x182abb5c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: OnDisable:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02AB9AB0
		Ram Offset 0x182abacb0
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01CB0660
		Ram Offset 0x181cb1860
		Virtual Method Slot: 65535

	Method: <Start>b__24_0:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x02ABA400
		Ram Offset 0x182abb600
		Virtual Method Slot: 65535

	Method: <Start>b__24_1:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02ABA570
		Ram Offset 0x182abb770
		Virtual Method Slot: 65535

		Parameter 0:
			Name: v
			Type: System.Boolean
			Default Value: 
	Method: <Start>b__24_2:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x02ABA590
		Ram Offset 0x182abb790
		Virtual Method Slot: 65535

	Method: <Start>b__24_3:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02ABA5B0
		Ram Offset 0x182abb7b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: v
			Type: System.Boolean
			Default Value: 
	Method: <Start>b__24_4:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x02ABA5D0
		Ram Offset 0x182abb7d0
		Virtual Method Slot: 65535

	Method: <Start>b__24_5:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02ABA5F0
		Ram Offset 0x182abb7f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: v
			Type: System.Boolean
			Default Value: 
	Method: <Start>b__24_6:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x02ABA610
		Ram Offset 0x182abb810
		Virtual Method Slot: 65535

	Method: <Start>b__24_7:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02ABA640
		Ram Offset 0x182abb840
		Virtual Method Slot: 65535

		Parameter 0:
			Name: v
			Type: System.Boolean
			Default Value: 
	Method: <Start>b__24_8:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x02ABA670
		Ram Offset 0x182abb870
		Virtual Method Slot: 65535

	Method: <Start>b__24_9:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02ABA690
		Ram Offset 0x182abb890
		Virtual Method Slot: 65535

		Parameter 0:
			Name: v
			Type: System.Boolean
			Default Value: 
	Method: <Start>b__24_10:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x02ABA420
		Ram Offset 0x182abb620
		Virtual Method Slot: 65535

	Method: <Start>b__24_11:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02ABA440
		Ram Offset 0x182abb640
		Virtual Method Slot: 65535

		Parameter 0:
			Name: v
			Type: System.Boolean
			Default Value: 
	Method: <Start>b__24_12:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x02ABA460
		Ram Offset 0x182abb660
		Virtual Method Slot: 65535

	Method: <Start>b__24_13:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02ABA480
		Ram Offset 0x182abb680
		Virtual Method Slot: 65535

		Parameter 0:
			Name: v
			Type: System.Boolean
			Default Value: 
	Method: <Start>b__24_14:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02ABA4A0
		Ram Offset 0x182abb6a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: x
			Type: System.Single
			Default Value: 
	Method: <Start>b__24_15:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x02ABA4C0
		Ram Offset 0x182abb6c0
		Virtual Method Slot: 65535

	Method: <Start>b__24_16:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02ABA4E0
		Ram Offset 0x182abb6e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: v
			Type: System.Boolean
			Default Value: 
	Method: <Start>b__24_17:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x02ABA500
		Ram Offset 0x182abb700
		Virtual Method Slot: 65535

	Method: <Start>b__24_18:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02ABA520
		Ram Offset 0x182abb720
		Virtual Method Slot: 65535

		Parameter 0:
			Name: v
			Type: System.Boolean
			Default Value: 
	Method: <Start>b__24_19:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x02ABA540
		Ram Offset 0x182abb740
		Virtual Method Slot: 65535

	Method: <Start>b__24_20:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02ABA3C0
		Ram Offset 0x182abb5c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: v
			Type: System.Boolean
			Default Value: 