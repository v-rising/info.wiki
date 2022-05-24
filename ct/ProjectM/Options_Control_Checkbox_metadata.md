Type: ProjectM.UI.Options_Control_Checkbox:
	Base Class: 
		UnityEngine.MonoBehaviour

	Interfaces:

	Field: Name
		Type: LocalizedText
		Offset in Defining Type: 0x18
		Has Default: False

	Field: Toggle
		Type: UnityEngine.UI.Toggle
		Offset in Defining Type: 0x20
		Has Default: False

	Field: UISoundMapping
		Type: ProjectM.UISoundMapping
		Offset in Defining Type: 0x28
		Has Default: False

	Field: ClickSound
		Type: ProjectM.UISoundType
		Offset in Defining Type: 0x30
		Has Default: False

	Field: HoverSound
		Type: ProjectM.UISoundType
		Offset in Defining Type: 0x34
		Has Default: False

	Field: _OnValueChange
		Type: UnityEngine.Events.UnityAction`1<System.Boolean>
		Offset in Defining Type: 0x38
		Has Default: False

	Method: Initialize:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02ABDFE0
		Ram Offset 0x182abf1e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: textKey
			Type: StunLocalization.LocalizationKey
			Default Value: 
		Parameter 1:
			Name: initValue
			Type: System.Boolean
			Default Value: 
		Parameter 2:
			Name: onValueChange
			Type: UnityEngine.Events.UnityAction`1<System.Boolean>
			Default Value: 
	Method: OnValueChange:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02ABE110
		Ram Offset 0x182abf310
		Virtual Method Slot: 65535

		Parameter 0:
			Name: newValue
			Type: System.Boolean
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01A5DD20
		Ram Offset 0x181a5ef20
		Virtual Method Slot: 65535
