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
		File Offset 0x02AE10A0
		Ram Offset 0x182ae22a0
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
		File Offset 0x02AE11A0
		Ram Offset 0x182ae23a0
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
		File Offset 0x02AE1670
		Ram Offset 0x182ae2870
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
		File Offset 0x02AE1810
		Ram Offset 0x182ae2a10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: stringValue
			Type: System.String
			Default Value: 
	Method: SetValue:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02AE16E0
		Ram Offset 0x182ae28e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: newValue
			Type: System.Single
			Default Value: 
	Method: Slider_OnValueChange:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02AE16E0
		Ram Offset 0x182ae28e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: newVal
			Type: System.Single
			Default Value: 
	Method: Update:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02AE1980
		Ram Offset 0x182ae2b80
		Virtual Method Slot: 65535

	Method: GetValue:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x026483A0
		Ram Offset 0x1826495a0
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01A5DD20
		Ram Offset 0x181a5ef20
		Virtual Method Slot: 65535
