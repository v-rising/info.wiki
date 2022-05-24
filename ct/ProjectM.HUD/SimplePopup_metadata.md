Type: ProjectM.UI.SimplePopup:
	Base Class: 
		StunShared.UI.StunGUIBehaviour

	Interfaces:

	Field: BackgroundFade
		Type: UnityEngine.UI.Image
		Offset in Defining Type: 0x28
		Has Default: False

	Field: PopupText
		Type: LocalizedText
		Offset in Defining Type: 0x30
		Has Default: False

	Field: ButtonText
		Type: LocalizedText
		Offset in Defining Type: 0x38
		Has Default: False

	Field: Button
		Type: ProjectM.UI.SimpleStunButton
		Offset in Defining Type: 0x40
		Has Default: False

	Field: ButtonClickAction
		Type: System.Action
		Offset in Defining Type: 0x48
		Has Default: False

	Method: get_BackgroundAlpha:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x02389C90
		Ram Offset 0x18238ae90
		Virtual Method Slot: 65535

	Method: set_BackgroundAlpha:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02389CD0
		Ram Offset 0x18238aed0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Single
			Default Value: 
	Method: Awake:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02389A80
		Ram Offset 0x18238ac80
		Virtual Method Slot: 65535

	Method: OnButtonClick:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02389B20
		Ram Offset 0x18238ad20
		Virtual Method Slot: 65535

	Method: Show:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02389BF0
		Ram Offset 0x18238adf0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: textKey
			Type: StunLocalization.LocalizationKey
			Default Value: 
		Parameter 1:
			Name: buttonKey
			Type: StunLocalization.LocalizationKey
			Default Value: 
		Parameter 2:
			Name: show
			Type: System.Boolean
			Default Value: True
	Method: Show:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02389B40
		Ram Offset 0x18238ad40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: localizedString
			Type: StunLocalization.LocalizedString
			Default Value: 
		Parameter 1:
			Name: buttonKey
			Type: StunLocalization.LocalizationKey
			Default Value: 
		Parameter 2:
			Name: show
			Type: System.Boolean
			Default Value: True
	Method: Hide:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01CB4E70
		Ram Offset 0x181cb6070
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01CB0660
		Ram Offset 0x181cb1860
		Virtual Method Slot: 65535
