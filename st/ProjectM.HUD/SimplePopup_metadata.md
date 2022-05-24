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
		File Offset 0x00C3FA40
		Ram Offset 0x180c40640
		Virtual Method Slot: 65535

	Method: set_BackgroundAlpha:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C3FA80
		Ram Offset 0x180c40680
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Single
			Default Value: 
	Method: Awake:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00C3F830
		Ram Offset 0x180c40430
		Virtual Method Slot: 65535

	Method: OnButtonClick:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00C3F8D0
		Ram Offset 0x180c404d0
		Virtual Method Slot: 65535

	Method: Show:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C3F9A0
		Ram Offset 0x180c405a0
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
		File Offset 0x00C3F8F0
		Ram Offset 0x180c404f0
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
		File Offset 0x00733650
		Ram Offset 0x180734250
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0072EE30
		Ram Offset 0x18072fa30
		Virtual Method Slot: 65535
