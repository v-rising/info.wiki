Type: ProjectM.UI.OptionsHelper:
	Base Class: 
		System.Object

	Interfaces:

	Method: AddHeader:
		Accessibility: Public
		Return Type: ProjectM.UI.OptionsCategoryHeader
		File Offset 0x035E3100
		Ram Offset 0x1835e4300
		Virtual Method Slot: 65535

		Parameter 0:
			Name: node
			Type: UnityEngine.RectTransform
			Default Value: 
		Parameter 1:
			Name: headerPrefab
			Type: ProjectM.UI.OptionsCategoryHeader
			Default Value: 
		Parameter 2:
			Name: localizationKey
			Type: StunLocalization.LocalizationKey
			Default Value: 
	Method: AddToggle:
		Accessibility: Public
		Return Type: ProjectM.UI.Options_Control_Checkbox
		File Offset 0x035E33A0
		Ram Offset 0x1835e45a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: node
			Type: UnityEngine.RectTransform
			Default Value: 
		Parameter 1:
			Name: checkboxPrefab
			Type: ProjectM.UI.Options_Control_Checkbox
			Default Value: 
		Parameter 2:
			Name: textKey
			Type: StunLocalization.LocalizationKey
			Default Value: 
		Parameter 3:
			Name: initValueFunc
			Type: System.Func`1<System.Boolean>
			Default Value: 
		Parameter 4:
			Name: onValueChange
			Type: UnityEngine.Events.UnityAction`1<System.Boolean>
			Default Value: 
	Method: AddToggle:
		Accessibility: Public
		Return Type: ProjectM.UI.Options_Control_Checkbox
		File Offset 0x035E3480
		Ram Offset 0x1835e4680
		Virtual Method Slot: 65535

		Parameter 0:
			Name: node
			Type: UnityEngine.RectTransform
			Default Value: 
		Parameter 1:
			Name: checkboxPrefab
			Type: ProjectM.UI.Options_Control_Checkbox
			Default Value: 
		Parameter 2:
			Name: textKey
			Type: StunLocalization.LocalizationKey
			Default Value: 
		Parameter 3:
			Name: initValue
			Type: System.Boolean
			Default Value: 
		Parameter 4:
			Name: onValueChange
			Type: UnityEngine.Events.UnityAction`1<System.Boolean>
			Default Value: 
	Method: AddSlider:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x035E3270
		Ram Offset 0x1835e4470
		Virtual Method Slot: 65535

		Parameter 0:
			Name: node
			Type: UnityEngine.RectTransform
			Default Value: 
		Parameter 1:
			Name: sliderPrefab
			Type: ProjectM.UI.Options_Control_Slider
			Default Value: 
		Parameter 2:
			Name: textKey
			Type: StunLocalization.LocalizationKey
			Default Value: 
		Parameter 3:
			Name: valueKey
			Type: StunLocalization.LocalizationKey
			Default Value: 
		Parameter 4:
			Name: minValue
			Type: System.Single
			Default Value: 
		Parameter 5:
			Name: maxValue
			Type: System.Single
			Default Value: 
		Parameter 6:
			Name: initValueFunc
			Type: System.Func`1<System.Single>
			Default Value: 
		Parameter 7:
			Name: onValueChange
			Type: UnityEngine.Events.UnityAction`1<System.Single>
			Default Value: 
		Parameter 8:
			Name: displayValueTransformer
			Type: System.Func`2<System.Single, System.Single>
			Default Value: 
	Method: AddSlider:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x035E3190
		Ram Offset 0x1835e4390
		Virtual Method Slot: 65535

		Parameter 0:
			Name: node
			Type: UnityEngine.RectTransform
			Default Value: 
		Parameter 1:
			Name: sliderPrefab
			Type: ProjectM.UI.Options_Control_Slider
			Default Value: 
		Parameter 2:
			Name: textKey
			Type: StunLocalization.LocalizationKey
			Default Value: 
		Parameter 3:
			Name: valueKey
			Type: StunLocalization.LocalizationKey
			Default Value: 
		Parameter 4:
			Name: minValue
			Type: System.Single
			Default Value: 
		Parameter 5:
			Name: maxValue
			Type: System.Single
			Default Value: 
		Parameter 6:
			Name: initValue
			Type: System.Single
			Default Value: 
		Parameter 7:
			Name: onValueChange
			Type: UnityEngine.Events.UnityAction`1<System.Single>
			Default Value: 
		Parameter 8:
			Name: displayValueTransformer
			Type: System.Func`2<System.Single, System.Single>
			Default Value: 