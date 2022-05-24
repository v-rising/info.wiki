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
		File Offset 0x02ADFEF0
		Ram Offset 0x182ae10f0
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
		File Offset 0x02ADF7A0
		Ram Offset 0x182ae09a0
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
		File Offset 0x02AE0170
		Ram Offset 0x182ae1370
		Virtual Method Slot: 65535

		Parameter 0:
			Name: apply
			Type: System.Boolean
			Default Value: 
	Method: TryGetValue:
		Accessibility: Private
		Return Type: System.Int32
		File Offset 0x02AE02B0
		Ram Offset 0x182ae14b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: text
			Type: System.String
			Default Value: 
	Method: OnValueChanged:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02ADFFB0
		Ram Offset 0x182ae11b0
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
		File Offset 0x02AE0260
		Ram Offset 0x182ae1460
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
		File Offset 0x02AE05B0
		Ram Offset 0x182ae17b0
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
		File Offset 0x02AE01F0
		Ram Offset 0x182ae13f0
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
		File Offset 0x02AE06B0
		Ram Offset 0x182ae18b0
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01A5DD20
		Ram Offset 0x181a5ef20
		Virtual Method Slot: 65535

	Method: <Initialize>b__14_0:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02AE02E0
		Ram Offset 0x182ae14e0
		Virtual Method Slot: 65535

	Method: <Initialize>b__14_1:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02AE0360
		Ram Offset 0x182ae1560
		Virtual Method Slot: 65535

		Parameter 0:
			Name: v
			Type: System.String
			Default Value: 
	Method: <Initialize>b__14_2:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02AE03D0
		Ram Offset 0x182ae15d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: v
			Type: System.String
			Default Value: 
	Method: <Initialize>b__14_3:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02AE0410
		Ram Offset 0x182ae1610
		Virtual Method Slot: 65535

		Parameter 0:
			Name: v
			Type: System.String
			Default Value: 
	Method: <Initialize>b__14_4:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02AE03D0
		Ram Offset 0x182ae15d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: v
			Type: System.String
			Default Value: 
	Method: <Initialize>b__14_5:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02AE0490
		Ram Offset 0x182ae1690
		Virtual Method Slot: 65535

		Parameter 0:
			Name: v
			Type: System.String
			Default Value: 
	Method: <Initialize>b__14_6:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02AE03D0
		Ram Offset 0x182ae15d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: v
			Type: System.String
			Default Value: 
	Method: <Initialize>b__14_7:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02AE0520
		Ram Offset 0x182ae1720
		Virtual Method Slot: 65535

		Parameter 0:
			Name: v
			Type: System.String
			Default Value: 
	Method: <Initialize>b__14_8:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02AE03D0
		Ram Offset 0x182ae15d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: v
			Type: System.String
			Default Value: 