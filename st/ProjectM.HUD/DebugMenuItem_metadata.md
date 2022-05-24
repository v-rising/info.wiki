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
		File Offset 0x000C8930
		Ram Offset 0x1800c9530
		Virtual Method Slot: 65535

	Method: OnDisable:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01425440
		Ram Offset 0x181426040
		Virtual Method Slot: 65535

	Method: InitInputField:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01424FD0
		Ram Offset 0x181425bd0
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
		File Offset 0x01424960
		Ram Offset 0x181425560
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
		File Offset 0x01424A50
		Ram Offset 0x181425650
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
		File Offset 0x01425250
		Ram Offset 0x181425e50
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
		File Offset 0x01424B80
		Ram Offset 0x181425780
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
		File Offset 0x01424D60
		Ram Offset 0x181425960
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
		File Offset 0x014253F0
		Ram Offset 0x181425ff0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: height
			Type: System.Single
			Default Value: 
	Method: InitHeader:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01424F00
		Ram Offset 0x181425b00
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
		File Offset 0x014248B0
		Ram Offset 0x1814254b0
		Virtual Method Slot: 65535

	Method: ActivateSection:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01424880
		Ram Offset 0x181425480
		Virtual Method Slot: 65535

		Parameter 0:
			Name: section
			Type: UnityEngine.GameObject
			Default Value: 
	Method: SetHeight:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01425550
		Ram Offset 0x181426150
		Virtual Method Slot: 65535

		Parameter 0:
			Name: height
			Type: System.Single
			Default Value: 
	Method: SetDefaultHeight:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x014254D0
		Ram Offset 0x1814260d0
		Virtual Method Slot: 65535

	Method: DisableSharedItemTitle:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01424930
		Ram Offset 0x181425530
		Virtual Method Slot: 65535

	Method: SetItemTitleText:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x014255D0
		Ram Offset 0x1814261d0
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
		File Offset 0x005D8820
		Ram Offset 0x1805d9420
		Virtual Method Slot: 65535
