Type: ProjectM.UI.Popup_ServerSettingDetails_SettingEntry:
	Base Class: 
		StunShared.UI.StunGUIBehaviour

	Interfaces:

	Field: HeaderEntry
		Type: LocalizedText
		Offset in Defining Type: 0x28
		Has Default: False

	Field: ValueEntry
		Type: LocalizedText
		Offset in Defining Type: 0x30
		Has Default: False

	Field: TooltipHover
		Type: ProjectM.UI.SimpleStunButton
		Offset in Defining Type: 0x38
		Has Default: False

	Method: SetTooltip:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x027836D0
		Ram Offset 0x1827848d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: mappingTooltip
			Type: StunLocalization.LocalizationKey
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01CB0660
		Ram Offset 0x181cb1860
		Virtual Method Slot: 65535
