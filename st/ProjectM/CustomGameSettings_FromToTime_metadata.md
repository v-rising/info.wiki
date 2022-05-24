Type: ProjectM.UI.CustomGameSettings_FromToTime:
	Base Class: 
		UnityEngine.MonoBehaviour

	Interfaces:

	Field: Modified
		Type: UnityEngine.UI.Image
		Offset in Defining Type: 0x18
		Has Default: False

	Field: HeaderText
		Type: LocalizedText
		Offset in Defining Type: 0x20
		Has Default: False

	Field: FromHourValueField
		Type: TMPro.TMP_InputField
		Offset in Defining Type: 0x28
		Has Default: False

	Field: FromMinuteValueField
		Type: TMPro.TMP_InputField
		Offset in Defining Type: 0x30
		Has Default: False

	Field: ToHourValueField
		Type: TMPro.TMP_InputField
		Offset in Defining Type: 0x38
		Has Default: False

	Field: ToMinuteValueField
		Type: TMPro.TMP_InputField
		Offset in Defining Type: 0x40
		Has Default: False

	Field: InfoButton
		Type: ProjectM.UI.SimpleStunButton
		Offset in Defining Type: 0x48
		Has Default: False

	Field: ResetButton
		Type: ProjectM.UI.SimpleStunButton
		Offset in Defining Type: 0x50
		Has Default: False

	Field: _OnValueChange
		Type: System.Action`1<ProjectM.StartEndTimeData>
		Offset in Defining Type: 0x58
		Has Default: False

	Field: _InitValue
		Type: ProjectM.StartEndTimeData
		Offset in Defining Type: 0x60
		Has Default: False

	Field: _DefaultValue
		Type: ProjectM.StartEndTimeData
		Offset in Defining Type: 0x68
		Has Default: False

	Field: _CurrentValue
		Type: ProjectM.StartEndTimeData
		Offset in Defining Type: 0x70
		Has Default: False

	Field: _Decimals
		Type: System.Int32
		Offset in Defining Type: 0x78
		Has Default: False

	Method: Initialize:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04B806B0
		Ram Offset 0x184b812b0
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
			Type: ProjectM.StartEndTimeData
			Default Value: 
		Parameter 3:
			Name: initValue
			Type: ProjectM.StartEndTimeData
			Default Value: 
		Parameter 4:
			Name: onValueChange
			Type: System.Action`1<ProjectM.StartEndTimeData>
			Default Value: 
	Method: Initialize:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04B7FF60
		Ram Offset 0x184b80b60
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
			Name: defValue
			Type: ProjectM.StartEndTimeData
			Default Value: 
		Parameter 3:
			Name: initValue
			Type: ProjectM.StartEndTimeData
			Default Value: 
		Parameter 4:
			Name: onValueChange
			Type: System.Action`1<ProjectM.StartEndTimeData>
			Default Value: 
	Method: SetDefaultValues:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04B80930
		Ram Offset 0x184b81530
		Virtual Method Slot: 65535

		Parameter 0:
			Name: apply
			Type: System.Boolean
			Default Value: 
	Method: TryGetValue:
		Accessibility: Private
		Return Type: System.Int32
		File Offset 0x04B80A70
		Ram Offset 0x184b81670
		Virtual Method Slot: 65535

		Parameter 0:
			Name: text
			Type: System.String
			Default Value: 
	Method: OnValueChanged:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04B80770
		Ram Offset 0x184b81370
		Virtual Method Slot: 65535

		Parameter 0:
			Name: fromHour
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: fromMinute
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: toHour
			Type: System.Int32
			Default Value: 
		Parameter 3:
			Name: toMinute
			Type: System.Int32
			Default Value: 
	Method: TimeDiff:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x04B80A20
		Ram Offset 0x184b81620
		Virtual Method Slot: 65535

		Parameter 0:
			Name: x
			Type: ProjectM.StartEndTimeData
			Default Value: 
		Parameter 1:
			Name: y
			Type: ProjectM.StartEndTimeData
			Default Value: 
	Method: UpdateFields:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04B80D70
		Ram Offset 0x184b81970
		Virtual Method Slot: 65535

		Parameter 0:
			Name: fromHour
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: fromMinute
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: toHour
			Type: System.Int32
			Default Value: 
		Parameter 3:
			Name: toMinute
			Type: System.Int32
			Default Value: 
	Method: SetModified:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04B809B0
		Ram Offset 0x184b815b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: modified
			Type: System.Boolean
			Default Value: 
		Parameter 1:
			Name: initDiff
			Type: System.Boolean
			Default Value: 
	Method: Update:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04B80E70
		Ram Offset 0x184b81a70
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x005D5830
		Ram Offset 0x1805d6430
		Virtual Method Slot: 65535

	Method: <Initialize>b__14_0:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04B80AA0
		Ram Offset 0x184b816a0
		Virtual Method Slot: 65535

	Method: <Initialize>b__14_1:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04B80B20
		Ram Offset 0x184b81720
		Virtual Method Slot: 65535

		Parameter 0:
			Name: v
			Type: System.String
			Default Value: 
	Method: <Initialize>b__14_2:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04B80B90
		Ram Offset 0x184b81790
		Virtual Method Slot: 65535

		Parameter 0:
			Name: v
			Type: System.String
			Default Value: 
	Method: <Initialize>b__14_3:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04B80BD0
		Ram Offset 0x184b817d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: v
			Type: System.String
			Default Value: 
	Method: <Initialize>b__14_4:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04B80B90
		Ram Offset 0x184b81790
		Virtual Method Slot: 65535

		Parameter 0:
			Name: v
			Type: System.String
			Default Value: 
	Method: <Initialize>b__14_5:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04B80C50
		Ram Offset 0x184b81850
		Virtual Method Slot: 65535

		Parameter 0:
			Name: v
			Type: System.String
			Default Value: 
	Method: <Initialize>b__14_6:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04B80B90
		Ram Offset 0x184b81790
		Virtual Method Slot: 65535

		Parameter 0:
			Name: v
			Type: System.String
			Default Value: 
	Method: <Initialize>b__14_7:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04B80CE0
		Ram Offset 0x184b818e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: v
			Type: System.String
			Default Value: 
	Method: <Initialize>b__14_8:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04B80B90
		Ram Offset 0x184b81790
		Virtual Method Slot: 65535

		Parameter 0:
			Name: v
			Type: System.String
			Default Value: 