Type: ProjectM.UI.Options_Control_Slider:
	Base Class: 
		UnityEngine.MonoBehaviour

	Interfaces:

	Field: Name
		Type: LocalizedText
		Offset in Defining Type: 0x18
		Has Default: False

	Field: Value
		Type: LocalizedText
		Offset in Defining Type: 0x20
		Has Default: False

	Field: Slider
		Type: UnityEngine.UI.Slider
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _OnValueChange
		Type: UnityEngine.Events.UnityAction`1<System.Single>
		Offset in Defining Type: 0x30
		Has Default: False

	Field: _DisplayValueTransformer
		Type: System.Func`2<System.Single,System.Single>
		Offset in Defining Type: 0x38
		Has Default: False

	Field: _ValueString
		Type: StunLocalization.LocalizedString
		Offset in Defining Type: 0x40
		Has Default: False

	Method: Initialize:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02ABE380
		Ram Offset 0x182abf580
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
	Method: OnValueChange:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02ABE640
		Ram Offset 0x182abf840
		Virtual Method Slot: 65535

		Parameter 0:
			Name: newValue
			Type: System.Single
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01A5DD20
		Ram Offset 0x181a5ef20
		Virtual Method Slot: 65535
