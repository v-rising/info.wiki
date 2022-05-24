Type: ProjectM.UI.CustomGameSettings_Checkbox:
	Base Class: 
		UnityEngine.MonoBehaviour

	Interfaces:

	Nested Types:
		ProjectM.UI.CustomGameSettings_Checkbox/<>c__DisplayClass6_0
		ProjectM.UI.CustomGameSettings_Checkbox/<>c__DisplayClass7_0

	Field: Modified
		Type: UnityEngine.UI.Image
		Offset in Defining Type: 0x18
		Has Default: False

	Field: HeaderText
		Type: LocalizedText
		Offset in Defining Type: 0x20
		Has Default: False

	Field: Toggle
		Type: UnityEngine.UI.Toggle
		Offset in Defining Type: 0x28
		Has Default: False

	Field: InfoButton
		Type: ProjectM.UI.SimpleStunButton
		Offset in Defining Type: 0x30
		Has Default: False

	Field: ResetButton
		Type: ProjectM.UI.SimpleStunButton
		Offset in Defining Type: 0x38
		Has Default: False

	Field: _OnValueChange
		Type: System.Action`1<System.Boolean>
		Offset in Defining Type: 0x40
		Has Default: False

	Method: Initialize:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02ADF060
		Ram Offset 0x182ae0260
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
			Name: defValue
			Type: System.Boolean
			Default Value: 
		Parameter 3:
			Name: initValue
			Type: System.Boolean
			Default Value: 
		Parameter 4:
			Name: onValueChange
			Type: System.Action`1<System.Boolean>
			Default Value: 
	Method: Initialize:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02ADF3B0
		Ram Offset 0x182ae05b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: text
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: tooltipKey
			Type: System.Nullable`1<StunLocalization.LocalizationKey>
			Default Value: 
		Parameter 2:
			Name: defValue
			Type: System.Boolean
			Default Value: 
		Parameter 3:
			Name: initValue
			Type: System.Boolean
			Default Value: 
		Parameter 4:
			Name: onValueChange
			Type: System.Action`1<System.Boolean>
			Default Value: 
	Method: SetModified:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02ADF6E0
		Ram Offset 0x182ae08e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: modified
			Type: System.Boolean
			Default Value: 
		Parameter 1:
			Name: initDiff
			Type: System.Boolean
			Default Value: 
	Method: Toggle_OnValueChange:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02ADF750
		Ram Offset 0x182ae0950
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
