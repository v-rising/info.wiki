Type: ProjectM.UI.CustomGameSettings_Slider:
	Base Class: 
		UnityEngine.MonoBehaviour

	Interfaces:

	Nested Types:
		ProjectM.UI.CustomGameSettings_Slider/<>c__DisplayClass13_0

	Field: Modified
		Type: UnityEngine.UI.Image
		Offset in Defining Type: 0x18
		Has Default: False

	Field: HeaderText
		Type: LocalizedText
		Offset in Defining Type: 0x20
		Has Default: False

	Field: Slider
		Type: UnityEngine.UI.Slider
		Offset in Defining Type: 0x28
		Has Default: False

	Field: ValueField
		Type: TMPro.TMP_InputField
		Offset in Defining Type: 0x30
		Has Default: False

	Field: ValueError
		Type: UnityEngine.RectTransform
		Offset in Defining Type: 0x38
		Has Default: False

	Field: InfoButton
		Type: ProjectM.UI.SimpleStunButton
		Offset in Defining Type: 0x40
		Has Default: False

	Field: ResetButton
		Type: ProjectM.UI.SimpleStunButton
		Offset in Defining Type: 0x48
		Has Default: False

	Field: _OnValueChange
		Type: System.Action`1<System.Single>
		Offset in Defining Type: 0x50
		Has Default: False

	Field: _Decimals
		Type: System.Int32
		Offset in Defining Type: 0x58
		Has Default: False

	Field: _MinValue
		Type: System.Single
		Offset in Defining Type: 0x5C
		Has Default: False

	Field: _MaxValue
		Type: System.Single
		Offset in Defining Type: 0x60
		Has Default: False

	Field: _Value
		Type: System.Single
		Offset in Defining Type: 0x64
		Has Default: False

	Method: Initialize:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04B81860
		Ram Offset 0x184b82460
		Virtual Method Slot: 65535

		Parameter 0:
			Name: textKey
			Type: StunLocalization.LocalizationKey
			Default Value: 
		Parameter 1:
			Name: tooltipKey
			Type: System.Nullable`1<StunLocalization.LocalizationKey>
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
			Name: defValue
			Type: System.Single
			Default Value: 
		Parameter 5:
			Name: initValue
			Type: System.Single
			Default Value: 
		Parameter 6:
			Name: decimals
			Type: System.Int32
			Default Value: 
		Parameter 7:
			Name: wholeNumbers
			Type: System.Boolean
			Default Value: 
		Parameter 8:
			Name: onValueChange
			Type: System.Action`1<System.Single>
			Default Value: 
	Method: Initialize:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04B81960
		Ram Offset 0x184b82560
		Virtual Method Slot: 65535

		Parameter 0:
			Name: text
			Type: StunLocalization.LocalizedString
			Default Value: 
		Parameter 1:
			Name: tooltipKey
			Type: System.Nullable`1<StunLocalization.LocalizationKey>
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
			Name: defValue
			Type: System.Single
			Default Value: 
		Parameter 5:
			Name: initValue
			Type: System.Single
			Default Value: 
		Parameter 6:
			Name: decimals
			Type: System.Int32
			Default Value: 
		Parameter 7:
			Name: wholeNumbers
			Type: System.Boolean
			Default Value: 
		Parameter 8:
			Name: onValueChange
			Type: System.Action`1<System.Single>
			Default Value: 
	Method: SetModified:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04B81E30
		Ram Offset 0x184b82a30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: modified
			Type: System.Boolean
			Default Value: 
		Parameter 1:
			Name: initDiff
			Type: System.Boolean
			Default Value: 
	Method: TextField_OnValueChange:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04B81FD0
		Ram Offset 0x184b82bd0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: stringValue
			Type: System.String
			Default Value: 
	Method: SetValue:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04B81EA0
		Ram Offset 0x184b82aa0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: newValue
			Type: System.Single
			Default Value: 
	Method: Slider_OnValueChange:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04B81EA0
		Ram Offset 0x184b82aa0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: newVal
			Type: System.Single
			Default Value: 
	Method: Update:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04B82140
		Ram Offset 0x184b82d40
		Virtual Method Slot: 65535

	Method: GetValue:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x00E0E290
		Ram Offset 0x180e0ee90
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x005D5830
		Ram Offset 0x1805d6430
		Virtual Method Slot: 65535
