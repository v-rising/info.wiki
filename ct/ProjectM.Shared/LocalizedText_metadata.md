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
		File Offset 0x00C71F30
		Ram Offset 0x180c73130
		Virtual Method Slot: 65535

	Method: set_Text:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C829D0
		Ram Offset 0x180c83bd0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: TMPro.TextMeshProUGUI
			Default Value: 
	Method: Awake:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x025907C0
		Ram Offset 0x1825919c0
		Virtual Method Slot: 65535

	Method: VerifyTextExists:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02591340
		Ram Offset 0x182592540
		Virtual Method Slot: 65535

	Method: SetColor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02590C70
		Ram Offset 0x182591e70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: color
			Type: UnityEngine.Color
			Default Value: 
	Method: SetFontSize:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02590E00
		Ram Offset 0x182592000
		Virtual Method Slot: 65535

		Parameter 0:
			Name: fontSize
			Type: System.Int32
			Default Value: 
	Method: GetColor:
		Accessibility: Public
		Return Type: UnityEngine.Color
		File Offset 0x02590900
		Ram Offset 0x182591b00
		Virtual Method Slot: 65535

	Method: GetText:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x025909C0
		Ram Offset 0x182591bc0
		Virtual Method Slot: 65535

	Method: SetFontMaterial:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02590D60
		Ram Offset 0x182591f60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: material
			Type: UnityEngine.Material
			Default Value: 
	Method: ForceSet:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02590800
		Ram Offset 0x182591a00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: text
			Type: System.String
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02590FD0
		Ram Offset 0x1825921d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: localizedString
			Type: StunLocalization.LocalizedString
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x025910E0
		Ram Offset 0x1825922e0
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
		File Offset 0x02590EB0
		Ram Offset 0x1825920b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: keyValue
			Type: StunLocalization.LocalizedKeyValue
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x025911A0
		Ram Offset 0x1825923a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: localizationKey
			Type: StunLocalization.LocalizationKey
			Default Value: 
	Method: UpdateText:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x025912D0
		Ram Offset 0x1825924d0
		Virtual Method Slot: 65535

	Method: LateUpdate:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02590A60
		Ram Offset 0x182591c60
		Virtual Method Slot: 65535

	Method: OnValidate:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02590C50
		Ram Offset 0x182591e50
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x025913E0
		Ram Offset 0x1825925e0
		Virtual Method Slot: 65535
