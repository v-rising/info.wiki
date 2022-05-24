Type: ProjectM.UI.OptionsHelper:
	Base Class: 
		System.Object

	Interfaces:

	Method: AddHeader:
		Accessibility: Public
		Return Type: ProjectM.UI.OptionsCategoryHeader
		File Offset 0x01A26460
		Ram Offset 0x181a27060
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
		File Offset 0x01A26700
		Ram Offset 0x181a27300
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
		File Offset 0x01A267E0
		Ram Offset 0x181a273e0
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
		File Offset 0x01A265D0
		Ram Offset 0x181a271d0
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
		File Offset 0x01A264F0
		Ram Offset 0x181a270f0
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