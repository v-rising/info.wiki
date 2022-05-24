Type: ProjectM.UI.DebugMenuItem:
	Base Class: 
		StunShared.UI.UIEntry

	Interfaces:

	Field: MainTransform
		Type: UnityEngine.RectTransform
		Offset in Defining Type: 0x30
		Has Default: False

	Field: InputFieldSection
		Type: UnityEngine.GameObject
		Offset in Defining Type: 0x38
		Has Default: False

	Field: ButtonSection
		Type: UnityEngine.GameObject
		Offset in Defining Type: 0x40
		Has Default: False

	Field: SliderSection
		Type: UnityEngine.GameObject
		Offset in Defining Type: 0x48
		Has Default: False

	Field: CheckBoxSection
		Type: UnityEngine.GameObject
		Offset in Defining Type: 0x50
		Has Default: False

	Field: HeaderSection
		Type: UnityEngine.GameObject
		Offset in Defining Type: 0x58
		Has Default: False

	Field: SharedItemTitleText
		Type: TMPro.TMP_Text
		Offset in Defining Type: 0x60
		Has Default: False

	Field: InputField
		Type: TMPro.TMP_InputField
		Offset in Defining Type: 0x68
		Has Default: False

	Field: Button
		Type: UnityEngine.UI.Button
		Offset in Defining Type: 0x70
		Has Default: False

	Field: ButtonText
		Type: TMPro.TMP_Text
		Offset in Defining Type: 0x78
		Has Default: False

	Field: Slider
		Type: UnityEngine.UI.Slider
		Offset in Defining Type: 0x80
		Has Default: False

	Field: CheckBox
		Type: UnityEngine.UI.Toggle
		Offset in Defining Type: 0x88
		Has Default: False

	Field: CheckBoxText
		Type: TMPro.TMP_Text
		Offset in Defining Type: 0x90
		Has Default: False

	Field: HeaderText
		Type: TMPro.TMP_Text
		Offset in Defining Type: 0x98
		Has Default: False

	Method: Start:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00C74690
		Ram Offset 0x180c75890
		Virtual Method Slot: 65535

	Method: OnDisable:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02D995D0
		Ram Offset 0x182d9a7d0
		Virtual Method Slot: 65535

	Method: InitInputField:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02D99160
		Ram Offset 0x182d9a360
		Virtual Method Slot: 65535

		Parameter 0:
			Name: headerText
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: onInputSubmitted
			Type: UnityEngine.Events.UnityAction`1<System.String>
			Default Value: 
		Parameter 2:
			Name: initialValueFunc
			Type: System.Func`1<System.String>
			Default Value: 
		Parameter 3:
			Name: contentType
			Type: TMPro.TMP_InputField/ContentType
			Default Value: 0
		Parameter 4:
			Name: placeholderText
			Type: System.String
			Default Value: 
	Method: InitButton:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02D98AF0
		Ram Offset 0x182d99cf0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: buttonText
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: onButtonClick
			Type: UnityEngine.Events.UnityAction
			Default Value: 
	Method: InitButton:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02D98BE0
		Ram Offset 0x182d99de0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: headerText
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: buttonText
			Type: System.String
			Default Value: 
		Parameter 2:
			Name: onButtonClick
			Type: UnityEngine.Events.UnityAction
			Default Value: 
	Method: InitSlider:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02D993E0
		Ram Offset 0x182d9a5e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: headerText
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: minValue
			Type: System.Single
			Default Value: 
		Parameter 2:
			Name: maxValue
			Type: System.Single
			Default Value: 
		Parameter 3:
			Name: initialValue
			Type: System.Single
			Default Value: 
		Parameter 4:
			Name: onValueChanged
			Type: UnityEngine.Events.UnityAction`1<System.Single>
			Default Value: 
	Method: InitCheckBox:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02D98D10
		Ram Offset 0x182d99f10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: headerText
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: checkBoxText
			Type: System.String
			Default Value: 
		Parameter 2:
			Name: onValueChanged
			Type: UnityEngine.Events.UnityAction`1<System.Boolean>
			Default Value: 
		Parameter 3:
			Name: getInitialValue
			Type: System.Func`1<System.Boolean>
			Default Value: 
	Method: InitCheckBox:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02D98EF0
		Ram Offset 0x182d9a0f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: checkBoxText
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: onValueChanged
			Type: UnityEngine.Events.UnityAction`1<System.Boolean>
			Default Value: 
		Parameter 2:
			Name: getInitialValue
			Type: System.Func`1<System.Boolean>
			Default Value: 
	Method: InitSpacing:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02D99580
		Ram Offset 0x182d9a780
		Virtual Method Slot: 65535

		Parameter 0:
			Name: height
			Type: System.Single
			Default Value: 
	Method: InitHeader:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02D99090
		Ram Offset 0x182d9a290
		Virtual Method Slot: 65535

		Parameter 0:
			Name: text
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: fontSize
			Type: System.Single
			Default Value: 
		Parameter 2:
			Name: marginBottom
			Type: System.Single
			Default Value: 0
	Method: DisableAllSections:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02D98A40
		Ram Offset 0x182d99c40
		Virtual Method Slot: 65535

	Method: ActivateSection:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02D98A10
		Ram Offset 0x182d99c10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: section
			Type: UnityEngine.GameObject
			Default Value: 
	Method: SetHeight:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02D996E0
		Ram Offset 0x182d9a8e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: height
			Type: System.Single
			Default Value: 
	Method: SetDefaultHeight:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02D99660
		Ram Offset 0x182d9a860
		Virtual Method Slot: 65535

	Method: DisableSharedItemTitle:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02D98AC0
		Ram Offset 0x182d99cc0
		Virtual Method Slot: 65535

	Method: SetItemTitleText:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02D99760
		Ram Offset 0x182d9a960
		Virtual Method Slot: 65535

		Parameter 0:
			Name: text
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: fontSize
			Type: System.Single
			Default Value: 18
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01A60D10
		Ram Offset 0x181a61f10
		Virtual Method Slot: 65535
