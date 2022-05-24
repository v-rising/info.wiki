Type: LocalizedText:
	Base Class: 
		StunShared.UI.StunGUIBehaviour

	Interfaces:

	Field: LocalizationKey
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _LocalizedString
		Type: StunLocalization.LocalizedString
		Offset in Defining Type: 0x38
		Has Default: False

	Field: <Text>k__BackingField
		Type: TMPro.TextMeshProUGUI
		Offset in Defining Type: 0x60
		Has Default: False

	Field: SetRectSizeToTextSize
		Type: System.Boolean
		Offset in Defining Type: 0x68
		Has Default: False

	Field: _TextHasBeenModified
		Type: System.Boolean
		Offset in Defining Type: 0x69
		Has Default: False

	Field: _IsForceSet
		Type: System.Boolean
		Offset in Defining Type: 0x6A
		Has Default: False

	Field: LocalizationVersion
		Type: System.Int32
		Offset in Defining Type: 0x6C
		Has Default: False

	Field: _HasTextBeenSet
		Type: System.Boolean
		Offset in Defining Type: 0x70
		Has Default: False

	Method: get_Text:
		Accessibility: Public
		Return Type: TMPro.TextMeshProUGUI
		File Offset 0x0010D680
		Ram Offset 0x18010e280
		Virtual Method Slot: 65535

	Method: set_Text:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0087E8B0
		Ram Offset 0x18087f4b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: TMPro.TextMeshProUGUI
			Default Value: 
	Method: Awake:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00DB6E20
		Ram Offset 0x180db7a20
		Virtual Method Slot: 65535

	Method: VerifyTextExists:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00DB79A0
		Ram Offset 0x180db85a0
		Virtual Method Slot: 65535

	Method: SetColor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00DB72D0
		Ram Offset 0x180db7ed0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: color
			Type: UnityEngine.Color
			Default Value: 
	Method: SetFontSize:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00DB7460
		Ram Offset 0x180db8060
		Virtual Method Slot: 65535

		Parameter 0:
			Name: fontSize
			Type: System.Int32
			Default Value: 
	Method: GetColor:
		Accessibility: Public
		Return Type: UnityEngine.Color
		File Offset 0x00DB6F60
		Ram Offset 0x180db7b60
		Virtual Method Slot: 65535

	Method: GetText:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x00DB7020
		Ram Offset 0x180db7c20
		Virtual Method Slot: 65535

	Method: SetFontMaterial:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00DB73C0
		Ram Offset 0x180db7fc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: material
			Type: UnityEngine.Material
			Default Value: 
	Method: ForceSet:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00DB6E60
		Ram Offset 0x180db7a60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: text
			Type: System.String
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00DB7630
		Ram Offset 0x180db8230
		Virtual Method Slot: 65535

		Parameter 0:
			Name: localizedString
			Type: StunLocalization.LocalizedString
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00DB7740
		Ram Offset 0x180db8340
		Virtual Method Slot: 65535

		Parameter 0:
			Name: localizationKey
			Type: StunLocalization.LocalizationKey
			Default Value: 
		Parameter 1:
			Name: keyValues
			Type: StunLocalization.LocalizedKeyValue[]
			Default Value: 
	Method: SetKeyValue:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00DB7510
		Ram Offset 0x180db8110
		Virtual Method Slot: 65535

		Parameter 0:
			Name: keyValue
			Type: StunLocalization.LocalizedKeyValue
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00DB7800
		Ram Offset 0x180db8400
		Virtual Method Slot: 65535

		Parameter 0:
			Name: localizationKey
			Type: StunLocalization.LocalizationKey
			Default Value: 
	Method: UpdateText:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00DB7930
		Ram Offset 0x180db8530
		Virtual Method Slot: 65535

	Method: LateUpdate:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00DB70C0
		Ram Offset 0x180db7cc0
		Virtual Method Slot: 65535

	Method: OnValidate:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00DB72B0
		Ram Offset 0x180db7eb0
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00DB7A40
		Ram Offset 0x180db8640
		Virtual Method Slot: 65535
