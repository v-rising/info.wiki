Type: OptionsHelper


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.OptionsHelper
	static ProjectM.UI.OptionsCategoryHeader AddHeader(UnityEngine.RectTransform node, ProjectM.UI.OptionsCategoryHeader headerPrefab, StunLocalization.LocalizationKey localizationKey)

		ProjectM.UI.OptionsCategoryHeader optionsCategoryHeader = StunShared.UI.UIHelper.InstantiatePrefabUnderAnchor<ProjectM.UI.OptionsCategoryHeader>(headerPrefab, node) //(T prefab, RectTransform anchor)
		LocalizedText headerText = optionsCategoryHeader.HeaderText

		if (headerText != 0)

		    headerText.Set()
		endif
        
		return optionsCategoryHeader
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.OptionsHelper
	static ProjectM.UI.Options_Control_Checkbox AddToggle(UnityEngine.RectTransform node, ProjectM.UI.Options_Control_Checkbox checkboxPrefab, StunLocalization.LocalizationKey textKey, System.Func`1<System.Boolean> initValueFunc, UnityEngine.Events.UnityAction`1<System.Boolean> onValueChange)

		System.Boolean boolean = initValueFunc.Invoke()

		ProjectM.UI.Options_Control_Checkbox options_Control_Checkbox = StunShared.UI.UIHelper.InstantiatePrefabUnderAnchor<ProjectM.UI.Options_Control_Checkbox>(checkboxPrefab, node) //(T prefab, RectTransform anchor)

		options_Control_Checkbox.Initialize()
		return options_Control_Checkbox
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.OptionsHelper
	static ProjectM.UI.Options_Control_Checkbox AddToggle(UnityEngine.RectTransform node, ProjectM.UI.Options_Control_Checkbox checkboxPrefab, StunLocalization.LocalizationKey textKey, System.Boolean initValue, UnityEngine.Events.UnityAction`1<System.Boolean> onValueChange)

		ProjectM.UI.Options_Control_Checkbox options_Control_Checkbox = StunShared.UI.UIHelper.InstantiatePrefabUnderAnchor<ProjectM.UI.Options_Control_Checkbox>(checkboxPrefab, node) //(T prefab, RectTransform anchor)

		options_Control_Checkbox.Initialize()
		return options_Control_Checkbox
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.OptionsHelper
	static System.Void AddSlider(UnityEngine.RectTransform node, ProjectM.UI.Options_Control_Slider sliderPrefab, StunLocalization.LocalizationKey textKey, StunLocalization.LocalizationKey valueKey, System.Single minValue, System.Single maxValue, System.Func`1<System.Single> initValueFunc, UnityEngine.Events.UnityAction`1<System.Single> onValueChange, System.Func`2<System.Single,System.Single> displayValueTransformer)

		System.Single single = .Invoke()

		ProjectM.UI.Options_Control_Slider options_Control_Slider = StunShared.UI.UIHelper.InstantiatePrefabUnderAnchor<ProjectM.UI.Options_Control_Slider>(sliderPrefab, node) //(T prefab, RectTransform anchor)

		options_Control_Slider.Initialize()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.OptionsHelper
	static System.Void AddSlider(UnityEngine.RectTransform node, ProjectM.UI.Options_Control_Slider sliderPrefab, StunLocalization.LocalizationKey textKey, StunLocalization.LocalizationKey valueKey, System.Single minValue, System.Single maxValue, System.Single initValue, UnityEngine.Events.UnityAction`1<System.Single> onValueChange, System.Func`2<System.Single,System.Single> displayValueTransformer)

		ProjectM.UI.Options_Control_Slider options_Control_Slider = StunShared.UI.UIHelper.InstantiatePrefabUnderAnchor<ProjectM.UI.Options_Control_Slider>(sliderPrefab, node) //(T prefab, RectTransform anchor)

		options_Control_Slider.Initialize()
		return
		throw new System.NullReferenceException()


