Type: OptionsPanel_Graphics


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.OptionsPanel_Graphics
	System.Void Start()
		System.Collections.Generic.List`1<UnityEngine.MonoBehaviour> redrawableEntries = this.RedrawableEntries

		redrawableEntries.Clear()
		ulong local2 = 0

		ProjectM.ClientSettings clientSettings = ProjectM.SettingsManager.ClientSettings
		this._ClientSettings = clientSettings
		ProjectM.ClientSettings _ClientSettings = this._ClientSettings
		ProjectM.GraphicsSettings graphicSettings = _ClientSettings.GraphicSettings
		this._Settings = graphicSettings

		this.AddHeader()
		UnityEngine.Events.UnityAction`1<ProjectM.PresetMode> unityAction = new UnityEngine.Events.UnityAction`1<ProjectM.PresetMode>()

		unityAction..ctor(this, {'ChangeGraphicsPreset' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		System.Func`1<ProjectM.PresetMode> func = new System.Func`1<ProjectM.PresetMode>()

		func..ctor(this, {'<Start>b__49_0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ulong local11 = 0

		this.AddGraphicsPresetDropdown()

		this.AddHeader()
		UnityEngine.Events.UnityAction`1<Unity.Mathematics.int2> unityAction2 = new UnityEngine.Events.UnityAction`1<Unity.Mathematics.int2>()

		unityAction2..ctor(this, {'<Start>b__49_1' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		System.Func`1<Unity.Mathematics.int2> func2 = new System.Func`1<Unity.Mathematics.int2>()

		func2..ctor(this, {'<Start>b__49_2' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		this.AddResolutionsDropdown()
		UnityEngine.Events.UnityAction`1<UnityEngine.FullScreenMode> unityAction3 = new UnityEngine.Events.UnityAction`1<UnityEngine.FullScreenMode>()

		unityAction3..ctor(this, {'<Start>b__49_3' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		System.Func`1<UnityEngine.FullScreenMode> <>9__49_4 = ProjectM.UI.OptionsPanel_Graphics/<>c.<>9__49_4

		if (<>9__49_4 == 0)
		    ProjectM.UI.OptionsPanel_Graphics/<>c <>c = ProjectM.UI.OptionsPanel_Graphics/<>c.<>9
		    System.Func`1<UnityEngine.FullScreenMode> func3 = new System.Func`1<UnityEngine.FullScreenMode>()

		    func3..ctor(<>c, {'<Start>b__49_4' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		     += 8
		    ProjectM.UI.OptionsPanel_Graphics/<>c.<>9 = func3
		endif
        

		this.FullScreenModeDropdown()
		System.Func`1<System.Single> func4 = new System.Func`1<System.Single>()

		func4..ctor(this, {'<Start>b__49_5' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		UnityEngine.Events.UnityAction`1<System.Single> unityAction4 = new UnityEngine.Events.UnityAction`1<System.Single>()

		unityAction4..ctor(this, {'<Start>b__49_6' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		System.Func`2<System.Single,System.Single> func5 = new System.Func`2<System.Single,System.Single>()

		func5..ctor(this, {'RemapBrightnessTo01' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		this.AddSlider()

		this.AddHeader()
		UnityEngine.Events.UnityAction`1<ProjectM.QualitySetting> unityAction5 = new UnityEngine.Events.UnityAction`1<ProjectM.QualitySetting>()

		unityAction5..ctor(this, {'<Start>b__49_7' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		System.Func`1<ProjectM.QualitySetting> func6 = new System.Func`1<ProjectM.QualitySetting>()

		func6..ctor(this, {'<Start>b__49_8' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		this.AddQualityDropdown()
		UnityEngine.Events.UnityAction`1<ProjectM.QualitySetting> unityAction6 = new UnityEngine.Events.UnityAction`1<ProjectM.QualitySetting>()

		unityAction6..ctor(this, {'<Start>b__49_9' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		System.Func`1<ProjectM.QualitySetting> func7 = new System.Func`1<ProjectM.QualitySetting>()

		func7..ctor(this, {'<Start>b__49_10' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		this.AddQualityDropdown()
		UnityEngine.Events.UnityAction`1<ProjectM.QualitySetting> unityAction7 = new UnityEngine.Events.UnityAction`1<ProjectM.QualitySetting>()

		unityAction7..ctor(this, {'<Start>b__49_11' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		System.Func`1<ProjectM.QualitySetting> func8 = new System.Func`1<ProjectM.QualitySetting>()

		func8..ctor(this, {'<Start>b__49_12' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		this.AddQualityDropdown()
		UnityEngine.Events.UnityAction`1<ProjectM.QualitySetting> unityAction8 = new UnityEngine.Events.UnityAction`1<ProjectM.QualitySetting>()

		unityAction8..ctor(this, {'<Start>b__49_13' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		System.Func`1<ProjectM.QualitySetting> func9 = new System.Func`1<ProjectM.QualitySetting>()

		func9..ctor(this, {'<Start>b__49_14' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		this.AddQualityDropdown()

		this.AddHeader()
		System.Func`1<ProjectM.AntiAliasingMode> func10 = new System.Func`1<ProjectM.AntiAliasingMode>()

		func10..ctor(this, {'<Start>b__49_15' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		this.AddAntiAliasingDropdown()
		StunLocalization.LocalizationKey lK_FSRQualityMode = this.LK_FSRQualityMode

		ProjectM.UI.Options_Control_Dropdown options_Control_Dropdown = this.AddFSRQualityDropdown()
		this._FSR = options_Control_Dropdown
		System.Func`1<System.Boolean> func11 = new System.Func`1<System.Boolean>()

		func11..ctor(this, {'<Start>b__49_16' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		UnityEngine.Events.UnityAction`1<System.Boolean> unityAction9 = new UnityEngine.Events.UnityAction`1<System.Boolean>()

		unityAction9..ctor(this, {'<Start>b__49_17' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		this.AddToggle()
		System.Func`1<System.Boolean> func12 = new System.Func`1<System.Boolean>()

		func12..ctor(this, {'<Start>b__49_18' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		UnityEngine.Events.UnityAction`1<System.Boolean> unityAction10 = new UnityEngine.Events.UnityAction`1<System.Boolean>()

		unityAction10..ctor(this, {'<Start>b__49_19' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		this.AddToggle()
		System.Func`1<System.Boolean> func13 = new System.Func`1<System.Boolean>()

		func13..ctor(this, {'<Start>b__49_20' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		UnityEngine.Events.UnityAction`1<System.Boolean> unityAction11 = new UnityEngine.Events.UnityAction`1<System.Boolean>()

		unityAction11..ctor(this, {'<Start>b__49_21' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		this.AddToggle()
		System.Func`1<System.Boolean> func14 = new System.Func`1<System.Boolean>()

		func14..ctor(this, {'<Start>b__49_22' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		UnityEngine.Events.UnityAction`1<System.Boolean> unityAction12 = new UnityEngine.Events.UnityAction`1<System.Boolean>()

		unityAction12..ctor(this, {'<Start>b__49_23' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		this.AddToggle()
		System.Func`1<System.Boolean> func15 = new System.Func`1<System.Boolean>()

		func15..ctor(this, {'<Start>b__49_24' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		UnityEngine.Events.UnityAction`1<System.Boolean> unityAction13 = new UnityEngine.Events.UnityAction`1<System.Boolean>()

		unityAction13..ctor(this, {'<Start>b__49_25' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		this.AddToggle()
		System.Func`1<System.Boolean> func16 = new System.Func`1<System.Boolean>()

		func16..ctor(this, {'<Start>b__49_26' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		UnityEngine.Events.UnityAction`1<System.Boolean> unityAction14 = new UnityEngine.Events.UnityAction`1<System.Boolean>()

		unityAction14..ctor(this, {'<Start>b__49_27' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		this.AddToggle()
		System.Func`1<System.Single> func17 = new System.Func`1<System.Single>()

		func17..ctor(this, {'<Start>b__49_28' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		UnityEngine.Events.UnityAction`1<System.Single> unityAction15 = new UnityEngine.Events.UnityAction`1<System.Single>()

		unityAction15..ctor(this, {'<Start>b__49_29' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		System.Func`2<System.Single,System.Single> func18 = new System.Func`2<System.Single,System.Single>()

		func18..ctor(this, {'Mul100' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		this.AddSlider()
		UnityEngine.Events.UnityAction`1<ProjectM.QualitySetting> unityAction16 = new UnityEngine.Events.UnityAction`1<ProjectM.QualitySetting>()

		unityAction16..ctor(this, {'<Start>b__49_30' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		System.Func`1<ProjectM.QualitySetting> func19 = new System.Func`1<ProjectM.QualitySetting>()

		func19..ctor(this, {'<Start>b__49_31' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		this.AddQualityDropdown()
		UnityEngine.Events.UnityAction`1<ProjectM.ClothUpdateSpeed> unityAction17 = new UnityEngine.Events.UnityAction`1<ProjectM.ClothUpdateSpeed>()

		unityAction17..ctor(this, {'<Start>b__49_32' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		System.Func`1<ProjectM.ClothUpdateSpeed> func20 = new System.Func`1<ProjectM.ClothUpdateSpeed>()

		func20..ctor(this, {'<Start>b__49_33' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		this.AddClothUpdateDropdown()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.OptionsPanel_Graphics
	System.Single InvertBrightness(System.Single brightness)
		System.Single local2 = brightness / 3.5
		System.Single local3 =  * 3.5
		return local3



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.OptionsPanel_Graphics
	System.Single RemapBrightnessTo01(System.Single brightness)
		ulong local3 = 0
		System.Single local4 = brightness / 3.5
		System.Int32 2 = 2
		System.Int32 1 = 1

		System.Double double = System.Math.Round(local3, 2, 1) //(Double value, Int32 digits, MidpointRounding mode)
		return double



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.OptionsPanel_Graphics
	System.Single Mul100(System.Single volume)
		System.Single local2 = volume * 100
		return 



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.OptionsPanel_Graphics
	System.Void OnDisable()
		ProjectM.ClientSettings _ClientSettings = this._ClientSettings

		if (_ClientSettings != 0)
		    ulong local2 = 0
		    System.String localPath = ProjectM.ClientSettings.LocalPath

		    _ClientSettings.SaveToPath(localPath, True, local2) //(String path, Boolean removeDefaultValues, Boolean saveWholeFile)
		endif
        
		System.Boolean needsHybridModelRefresh = this.NeedsHybridModelRefresh
		ProjectM.GraphicsSettings _Settings = this._Settings

		ProjectM.GraphicsSettingsManager.TryApplyGameSettings(_Settings, needsHybridModelRefresh) //(GraphicsSettings settings, Boolean reinstantiateHybridModels)
		this.NeedsHybridModelRefresh = False
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.OptionsPanel_Graphics
	System.Void Update()

		if (this.NeedsRefresh != False)

		    this.RedrawEntries()
		    this.NeedsRefresh = False
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.OptionsPanel_Graphics
	System.Void SetVerticalSync(System.Boolean newValue)



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.OptionsPanel_Graphics
	System.Void AddHeader(StunLocalization.LocalizationKey textKey)
		System.Collections.Generic.List`1<UnityEngine.MonoBehaviour> redrawableEntries = this.RedrawableEntries
		UnityEngine.RectTransform contentNode = this.ContentNode
		ProjectM.UI.OptionsCategoryHeader categoryHeaderPrefab = this.CategoryHeaderPrefab

		ProjectM.UI.OptionsCategoryHeader optionsCategoryHeader = StunShared.UI.UIHelper.InstantiatePrefabUnderAnchor<ProjectM.UI.OptionsCategoryHeader>(categoryHeaderPrefab, contentNode) //(T prefab, RectTransform anchor)
		LocalizedText headerText = optionsCategoryHeader.HeaderText

		if (headerText != 0)

		    headerText.Set()
		endif
        

		redrawableEntries.Add(optionsCategoryHeader) //(T item)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.OptionsPanel_Graphics
	System.Void AddToggle(StunLocalization.LocalizationKey textKey, System.Func`1<System.Boolean> initValueFunc, UnityEngine.Events.UnityAction`1<System.Boolean> onValueChange)
		System.Collections.Generic.List`1<UnityEngine.MonoBehaviour> redrawableEntries = this.RedrawableEntries
		UnityEngine.RectTransform contentNode = this.ContentNode
		ProjectM.UI.Options_Control_Checkbox checkboxPrefab = this.CheckboxPrefab

		System.Boolean boolean = initValueFunc.Invoke()

		ProjectM.UI.Options_Control_Checkbox options_Control_Checkbox = StunShared.UI.UIHelper.InstantiatePrefabUnderAnchor<ProjectM.UI.Options_Control_Checkbox>(checkboxPrefab, contentNode) //(T prefab, RectTransform anchor)

		options_Control_Checkbox.Initialize()

		redrawableEntries.Add(options_Control_Checkbox) //(T item)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.OptionsPanel_Graphics
	System.Void AddSlider(StunLocalization.LocalizationKey textKey, StunLocalization.LocalizationKey valueKey, System.Single minValue, System.Single maxValue, System.Func`1<System.Single> initValueFunc, UnityEngine.Events.UnityAction`1<System.Single> onValueChange, System.Func`2<System.Single,System.Single> displayValueTransformer)

		System.Single single = .Invoke()
		UnityEngine.RectTransform contentNode = this.ContentNode
		ProjectM.UI.Options_Control_Slider sliderPrefab = this.SliderPrefab

		ProjectM.UI.Options_Control_Slider options_Control_Slider = StunShared.UI.UIHelper.InstantiatePrefabUnderAnchor<ProjectM.UI.Options_Control_Slider>(sliderPrefab, contentNode) //(T prefab, RectTransform anchor)

		options_Control_Slider.Initialize()
		System.Collections.Generic.List`1<UnityEngine.MonoBehaviour> redrawableEntries = this.RedrawableEntries

		redrawableEntries.Add(options_Control_Slider) //(T item)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.OptionsPanel_Graphics
	System.Void AddSlider(StunLocalization.LocalizationKey textKey, StunLocalization.LocalizationKey valueKey, System.Single minValue, System.Single maxValue, System.Single initValue, UnityEngine.Events.UnityAction`1<System.Single> onValueChange, System.Func`2<System.Single,System.Single> displayValueTransformer)
		UnityEngine.RectTransform contentNode = this.ContentNode
		ProjectM.UI.Options_Control_Slider sliderPrefab = this.SliderPrefab

		ProjectM.UI.Options_Control_Slider options_Control_Slider = StunShared.UI.UIHelper.InstantiatePrefabUnderAnchor<ProjectM.UI.Options_Control_Slider>(sliderPrefab, contentNode) //(T prefab, RectTransform anchor)

		options_Control_Slider.Initialize()
		System.Collections.Generic.List`1<UnityEngine.MonoBehaviour> redrawableEntries = this.RedrawableEntries

		redrawableEntries.Add(options_Control_Slider) //(T item)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.OptionsPanel_Graphics
	System.Void AddQualityDropdown(StunLocalization.LocalizationKey textKey, UnityEngine.Events.UnityAction`1<ProjectM.QualitySetting> onValueChange, System.Func`1<ProjectM.QualitySetting> getQualitySetting)
		ProjectM.UI.OptionsPanel_Graphics/<>c__DisplayClass60_0 enumeratorInstance = new ProjectM.UI.OptionsPanel_Graphics/<>c__DisplayClass60_0()

		enumeratorInstance..ctor()
		enumeratorInstance.onValueChange = onValueChange
		System.Collections.Generic.List`1<ProjectM.QualitySetting> list = new System.Collections.Generic.List`1<ProjectM.QualitySetting>()

		list..ctor()
		enumeratorInstance.values = list
		ulong local8 = 0

		.Add(local8) //(T item)
		System.Int64 local9 = 1

		.Add(local9) //(T item)
		System.Int64 local10 = 2

		.Add(local10) //(T item)

		ProjectM.QualitySetting qualitySetting = getQualitySetting.Invoke()
		System.Collections.Generic.List`1<System.String> list2 = new System.Collections.Generic.List`1<System.String>()

		list2..ctor()
		ulong local14 = 0
		ulong local15 = 0

		if (local15 < )
		    ulong local17 = 0
		    ulong local18 = 0
		    ulong local19 = 0
		    System.Collections.Generic.List`1<ProjectM.UI.OptionsPanel_Graphics/LocalizedQualitySetting> localizedQualities = this.LocalizedQualities
		    System.Int32 _size = localizedQualities._size

		    if (local17 < _size)
		        ulong local22 = 0

		        System.ThrowHelper.ThrowArgumentOutOfRangeException()
		        T[] _items = localizedQualities._items
		        T t = _items[local19]
		        local17 += 1
		        local18 += 1
		        local19 += 20
		        System.Collections.Generic.List`1<ProjectM.UI.OptionsPanel_Graphics/LocalizedQualitySetting> localizedQualities2 = this.LocalizedQualities
		        ulong local26 = 0

		        System.ThrowHelper.ThrowArgumentOutOfRangeException()
		        T[] _items2 = localizedQualities2._items
		        System.Int32 0 = 0
		        T t2 = _items2[]

		        ..ctor(local14) //(T value)
		    endif
            

		    System.String value = list2.Value

		    System.String string = StunLocalization.Localization.Get()

		    System.String string2 = local33.ToString()
		    local35 = local33

		    local19.Add(string2) //(T item)
		    local14 += 1
		endif
        
		UnityEngine.RectTransform contentNode = this.ContentNode
		ProjectM.UI.Options_Control_Dropdown dropdownPrefab = this.DropdownPrefab

		ProjectM.UI.Options_Control_Dropdown options_Control_Dropdown = StunShared.UI.UIHelper.InstantiatePrefabUnderAnchor<ProjectM.UI.Options_Control_Dropdown>(dropdownPrefab, contentNode) //(T prefab, RectTransform anchor)
		UnityEngine.Events.UnityAction`1<System.Int32> unityAction = new UnityEngine.Events.UnityAction`1<System.Int32>()

		unityAction..ctor(contentNode, {'<AddQualityDropdown>b__0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		options_Control_Dropdown.Initialize()
		System.Collections.Generic.List`1<UnityEngine.MonoBehaviour> redrawableEntries = this.RedrawableEntries

		redrawableEntries.Add(options_Control_Dropdown) //(T item)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.OptionsPanel_Graphics
	System.Void AddAntiAliasingDropdown(StunLocalization.LocalizationKey textKey, System.Func`1<ProjectM.AntiAliasingMode> getQualitySetting)
		ProjectM.UI.OptionsPanel_Graphics/<>c__DisplayClass61_0 enumeratorInstance = new ProjectM.UI.OptionsPanel_Graphics/<>c__DisplayClass61_0()

		enumeratorInstance..ctor()
		enumeratorInstance.<>4__this = this
		System.Collections.Generic.List`1<ProjectM.AntiAliasingMode> list = new System.Collections.Generic.List`1<ProjectM.AntiAliasingMode>()

		list..ctor()
		enumeratorInstance.values = list
		System.Collections.Generic.List`1<ProjectM.AntiAliasingMode> values = enumeratorInstance.values
		ulong local8 = 0

		values.Add(local8) //(T item)
		System.Collections.Generic.List`1<ProjectM.AntiAliasingMode> values2 = enumeratorInstance.values

		values2.Add()
		System.Collections.Generic.List`1<ProjectM.AntiAliasingMode> values3 = enumeratorInstance.values

		values3.Add()
		System.Collections.Generic.List`1<ProjectM.AntiAliasingMode> values4 = enumeratorInstance.values

		values4.Add()

		ProjectM.AntiAliasingMode antiAliasingMode = getQualitySetting.Invoke()
		System.Collections.Generic.List`1<System.String> list2 = new System.Collections.Generic.List`1<System.String>()

		list2..ctor()
		ulong local18 = 0
		ulong local19 = 0
		System.Collections.Generic.List`1<ProjectM.AntiAliasingMode> values5 = enumeratorInstance.values
		System.Int32 _size = values5._size

		if (local19 < _size)
		    ulong local22 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		    T[] _items = values5._items
		     local24 = _items[]

		    System.String string = _items.ToString()
		    local26 = _items

		    list2.Add(string) //(T item)
		    System.Collections.Generic.List`1<ProjectM.AntiAliasingMode> values6 = enumeratorInstance.values
		    ulong local28 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		    local18 += 1
		     += 4
		endif
        

		ProjectM.UI.Options_Control_Dropdown options_Control_Dropdown = StunShared.UI.UIHelper.InstantiatePrefabUnderAnchor<ProjectM.UI.Options_Control_Dropdown>()
		UnityEngine.Events.UnityAction`1<System.Int32> unityAction = new UnityEngine.Events.UnityAction`1<System.Int32>()

		unityAction..ctor(enumeratorInstance, {'<AddAntiAliasingDropdown>b__0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		options_Control_Dropdown.Initialize()

		options_Control_Dropdown.Add(options_Control_Dropdown) //(T item)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.OptionsPanel_Graphics
	ProjectM.UI.Options_Control_Dropdown AddFSRQualityDropdown(StunLocalization.LocalizationKey textKey)
		ProjectM.UI.OptionsPanel_Graphics/<>c__DisplayClass62_0 enumeratorInstance = new ProjectM.UI.OptionsPanel_Graphics/<>c__DisplayClass62_0()

		enumeratorInstance..ctor()
		enumeratorInstance.<>4__this = this
		System.Collections.Generic.List`1<ProjectM.FSRQualityMode> list = new System.Collections.Generic.List`1<ProjectM.FSRQualityMode>()

		list..ctor()
		enumeratorInstance.values = list
		ulong local6 = 0

		.Add(local6) //(T item)
		System.Int64 local7 = 1

		.Add(local7) //(T item)
		System.Int64 local8 = 2

		.Add(local8) //(T item)
		System.Int64 local9 = 3

		.Add(local9) //(T item)
		System.Int64 local10 = 4

		.Add(local10) //(T item)
		ulong local11 = 0

		ProjectM.ClientSettings clientSettings = ProjectM.SettingsManager.ClientSettings
		ProjectM.GraphicsSettings graphicSettings = clientSettings.GraphicSettings
		System.Collections.Generic.List`1<System.String> list2 = new System.Collections.Generic.List`1<System.String>()

		list2..ctor()
		ulong local17 = 0
		ulong local18 = 0

		if (local18 < )
		    ulong local20 = 0
		    ulong local21 = 0
		    ulong local22 = 0
		    System.Collections.Generic.List`1<ProjectM.UI.OptionsPanel_Graphics/LocalizedFSRQualityMode> localizedFSRQualityModes = this.LocalizedFSRQualityModes
		    System.Int32 _size = localizedFSRQualityModes._size

		    if (local20 < _size)
		        ulong local25 = 0

		        System.ThrowHelper.ThrowArgumentOutOfRangeException()
		        T[] _items = localizedFSRQualityModes._items
		        T t = _items[local22]
		        local20 += 1
		        local21 += 1
		        local22 += 20
		        System.Collections.Generic.List`1<ProjectM.UI.OptionsPanel_Graphics/LocalizedFSRQualityMode> localizedFSRQualityModes2 = this.LocalizedFSRQualityModes
		        ulong local29 = 0

		        System.ThrowHelper.ThrowArgumentOutOfRangeException()
		        T[] _items2 = localizedFSRQualityModes2._items
		        System.Int32 0 = 0
		        T t2 = _items2[]

		        ..ctor(local17) //(T value)
		    endif
            

		    System.String string = local32.ToString()
		    local34 = local32

		    T value = local34.Value

		    System.String string2 = StunLocalization.Localization.Get()

		    local22.Add(string2) //(T item)
		    local17 += 1
		endif
        
		UnityEngine.RectTransform contentNode = this.ContentNode
		ProjectM.UI.Options_Control_Dropdown dropdownPrefab = this.DropdownPrefab

		ProjectM.UI.Options_Control_Dropdown options_Control_Dropdown = StunShared.UI.UIHelper.InstantiatePrefabUnderAnchor<ProjectM.UI.Options_Control_Dropdown>(dropdownPrefab, contentNode) //(T prefab, RectTransform anchor)
		UnityEngine.Events.UnityAction`1<System.Int32> unityAction = new UnityEngine.Events.UnityAction`1<System.Int32>()

		unityAction..ctor(contentNode, {'<AddFSRQualityDropdown>b__0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		options_Control_Dropdown.Initialize()
		System.Collections.Generic.List`1<UnityEngine.MonoBehaviour> redrawableEntries = this.RedrawableEntries

		redrawableEntries.Add(options_Control_Dropdown) //(T item)
		ulong local45 = 0

		System.Boolean boolean = ProjectM.GraphicsSettingsManager.ActiveTAA()

		if (boolean != False)
            goto INSN_181A28B4D
        endif
		TMPro.TMP_Dropdown dropdown = options_Control_Dropdown.Dropdown
		ulong local49 = 0

		dropdown.SetValueWithoutNotify(local49) //(Int32 input)

		INSN_181A28B4D:
		TMPro.TMP_Dropdown dropdown2 = options_Control_Dropdown.Dropdown

		dropdown2.interactable = boolean
		return options_Control_Dropdown
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.OptionsPanel_Graphics
	System.Void InitializeFSR(ProjectM.UI.Options_Control_Dropdown entry)
		ulong local2 = 0

		System.Boolean boolean = ProjectM.GraphicsSettingsManager.ActiveTAA()

		if (boolean == False)
		    TMPro.TMP_Dropdown dropdown = entry.Dropdown
		    ulong local6 = 0

		    dropdown.SetValueWithoutNotify(local6) //(Int32 input)
		endif
        
		TMPro.TMP_Dropdown dropdown2 = entry.Dropdown

		dropdown2.interactable = boolean
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.OptionsPanel_Graphics
	System.Void AddGraphicsPresetDropdown(StunLocalization.LocalizationKey textKey, UnityEngine.Events.UnityAction`1<ProjectM.PresetMode> onValueChange, System.Func`1<ProjectM.PresetMode> getPresetSetting)
		ProjectM.UI.OptionsPanel_Graphics/<>c__DisplayClass64_0 enumeratorInstance = new ProjectM.UI.OptionsPanel_Graphics/<>c__DisplayClass64_0()

		enumeratorInstance..ctor()
		enumeratorInstance.onValueChange = onValueChange
		System.Collections.Generic.List`1<ProjectM.PresetMode> list = new System.Collections.Generic.List`1<ProjectM.PresetMode>()

		list..ctor()
		enumeratorInstance.values = list
		ulong local8 = 0

		.Add(local8) //(T item)
		System.Int64 local9 = 1

		.Add(local9) //(T item)
		System.Int64 local10 = 2

		.Add(local10) //(T item)
		System.Int64 local11 = 3

		.Add(local11) //(T item)

		ProjectM.PresetMode presetMode = getPresetSetting.Invoke()
		System.Collections.Generic.List`1<System.String> list2 = new System.Collections.Generic.List`1<System.String>()

		list2..ctor()
		ulong local15 = 0
		ulong local16 = 0

		if (local16 < )
		    ulong local18 = 0
		    ulong local19 = 0
		    ulong local20 = 0
		    System.Collections.Generic.List`1<ProjectM.UI.OptionsPanel_Graphics/LocalizedGraphicsPreset> localizedGraphicsPresets = this.LocalizedGraphicsPresets
		    System.Int32 _size = localizedGraphicsPresets._size

		    if (local18 < _size)
		        ulong local23 = 0

		        System.ThrowHelper.ThrowArgumentOutOfRangeException()
		        T[] _items = localizedGraphicsPresets._items
		        T t = _items[local20]
		        local18 += 1
		        local19 += 1
		        local20 += 20
		        System.Collections.Generic.List`1<ProjectM.UI.OptionsPanel_Graphics/LocalizedGraphicsPreset> localizedGraphicsPresets2 = this.LocalizedGraphicsPresets
		        ulong local27 = 0

		        System.ThrowHelper.ThrowArgumentOutOfRangeException()
		        T[] _items2 = localizedGraphicsPresets2._items
		        System.Int32 0 = 0
		        T t2 = _items2[]

		        ..ctor(local15) //(T value)
		    endif
            

		    System.String value = list2.Value

		    System.String string = StunLocalization.Localization.Get()

		    System.String string2 = local34.ToString()
		    local36 = local34

		    local20.Add(string2) //(T item)
		    local15 += 1
		endif
        
		UnityEngine.RectTransform contentNode = this.ContentNode
		ProjectM.UI.Options_Control_Dropdown dropdownPrefab = this.DropdownPrefab

		ProjectM.UI.Options_Control_Dropdown options_Control_Dropdown = StunShared.UI.UIHelper.InstantiatePrefabUnderAnchor<ProjectM.UI.Options_Control_Dropdown>(dropdownPrefab, contentNode) //(T prefab, RectTransform anchor)
		UnityEngine.Events.UnityAction`1<System.Int32> unityAction = new UnityEngine.Events.UnityAction`1<System.Int32>()

		unityAction..ctor(contentNode, {'<AddGraphicsPresetDropdown>b__0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		options_Control_Dropdown.Initialize()
		System.Collections.Generic.List`1<UnityEngine.MonoBehaviour> redrawableEntries = this.RedrawableEntries

		redrawableEntries.Add(options_Control_Dropdown) //(T item)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.OptionsPanel_Graphics
	System.Void ChangeGraphicsPreset(ProjectM.PresetMode newMode)
		System.Int32 local2 = newMode.value__

		if (constant1 == 0)
		endif
        
		ulong local3 = 0

		ProjectM.GraphicsPresets.DefinePresets()

		if (local2 == 3)
            goto INSN_181A2A0C2
        endif

		ProjectM.GraphicsPresets.CopyPreset()
		ProjectM.GraphicsSettings _Settings = this._Settings

		this.OnAntiAliasingModeChange()
		ProjectM.GraphicsSettings _Settings2 = this._Settings
		System.Byte fsrQualityMode = _Settings2.FsrQualityMode

		ProjectM.GraphicsSettingsManager.SetFSRQuality()
		ulong local11 = 0

		ProjectM.ClientSettings clientSettings = ProjectM.SettingsManager.ClientSettings
		ProjectM.GraphicsSettings _Settings3 = this._Settings
		ProjectM.GraphicsSettings graphicSettings = clientSettings.GraphicSettings
		System.Byte fsrQualityMode2 = _Settings3.FsrQualityMode
		graphicSettings.FsrQualityMode = fsrQualityMode2

		INSN_181A2A0C2:
		ProjectM.GraphicsSettings _Settings4 = this._Settings
		_Settings4.CurrentPresetMode = local2
		this.NeedsRefresh = True
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.OptionsPanel_Graphics
	System.Void CheckForGraphicsPresetChanges()
		ulong local1 = 0

		ProjectM.GraphicsPresets.DefinePresets()
		ulong local2 = 0

		ProjectM.PresetMode currentPreset = ProjectM.GraphicsPresets.GetCurrentPreset()
		System.Int32 local4 = currentPreset.value__
		  = currentPreset.

		if (local4 != local2)

		    if (constant24 == 0)
		    endif
            
		    ulong local5 = 0

		    ProjectM.GraphicsPresets.DefinePresets()

		    if (local4 == 3)
                goto INSN_181A2A2B4
            endif

		    ProjectM.GraphicsPresets.CopyPreset()
		      = .

		    this.OnAntiAliasingModeChange()
		      = .

		    ProjectM.GraphicsSettingsManager.SetFSRQuality()
		    ulong local9 = 0

		    ProjectM.ClientSettings clientSettings = ProjectM.SettingsManager.ClientSettings
		    ProjectM.GraphicsSettings graphicSettings = clientSettings.GraphicSettings
		      = local9.
		    graphicSettings.FsrQualityMode = clientSettings

		    INSN_181A2A2B4:
		    clientSettings. = local4
		    this.NeedsRefresh = True
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.OptionsPanel_Graphics
	System.Void AddClothUpdateDropdown(StunLocalization.LocalizationKey textKey, UnityEngine.Events.UnityAction`1<ProjectM.ClothUpdateSpeed> onValueChange, System.Func`1<ProjectM.ClothUpdateSpeed> getQualitySetting)
		ProjectM.UI.OptionsPanel_Graphics/<>c__DisplayClass67_0 enumeratorInstance = new ProjectM.UI.OptionsPanel_Graphics/<>c__DisplayClass67_0()

		enumeratorInstance..ctor()
		enumeratorInstance.onValueChange = onValueChange
		System.Collections.Generic.List`1<ProjectM.ClothUpdateSpeed> list = new System.Collections.Generic.List`1<ProjectM.ClothUpdateSpeed>()

		list..ctor()
		enumeratorInstance.values = list
		ulong local8 = 0

		.Add(local8) //(T item)
		System.Int64 local9 = 1

		.Add(local9) //(T item)
		System.Int64 local10 = 2

		.Add(local10) //(T item)
		System.Int64 local11 = 3

		.Add(local11) //(T item)

		ProjectM.ClothUpdateSpeed clothUpdateSpeed = getQualitySetting.Invoke()
		System.Collections.Generic.List`1<System.String> list2 = new System.Collections.Generic.List`1<System.String>()

		list2..ctor()
		ulong local15 = 0
		ulong local16 = 0

		if (local16 < )
		    ulong local18 = 0
		    ulong local19 = 0
		    ulong local20 = 0
		    System.Collections.Generic.List`1<ProjectM.UI.OptionsPanel_Graphics/LocalizedClothSpeed> localizedClothSpeeds = this.LocalizedClothSpeeds
		    System.Int32 _size = localizedClothSpeeds._size

		    if (local18 < _size)
		        ulong local23 = 0

		        System.ThrowHelper.ThrowArgumentOutOfRangeException()
		        T[] _items = localizedClothSpeeds._items
		        T t = _items[local20]
		        local18 += 1
		        local19 += 1
		        local20 += 20
		        System.Collections.Generic.List`1<ProjectM.UI.OptionsPanel_Graphics/LocalizedClothSpeed> localizedClothSpeeds2 = this.LocalizedClothSpeeds
		        ulong local27 = 0

		        System.ThrowHelper.ThrowArgumentOutOfRangeException()
		        T[] _items2 = localizedClothSpeeds2._items
		        System.Int32 0 = 0
		        T t2 = _items2[]

		        ..ctor(local15) //(T value)
		    endif
            

		    System.String value = list2.Value

		    System.String string = StunLocalization.Localization.Get()

		    System.String string2 = local34.ToString()
		    local36 = local34

		    local20.Add(string2) //(T item)
		    local15 += 1
		endif
        
		UnityEngine.RectTransform contentNode = this.ContentNode
		ProjectM.UI.Options_Control_Dropdown dropdownPrefab = this.DropdownPrefab

		ProjectM.UI.Options_Control_Dropdown options_Control_Dropdown = StunShared.UI.UIHelper.InstantiatePrefabUnderAnchor<ProjectM.UI.Options_Control_Dropdown>(dropdownPrefab, contentNode) //(T prefab, RectTransform anchor)
		UnityEngine.Events.UnityAction`1<System.Int32> unityAction = new UnityEngine.Events.UnityAction`1<System.Int32>()

		unityAction..ctor(contentNode, {'<AddClothUpdateDropdown>b__0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		options_Control_Dropdown.Initialize()
		System.Collections.Generic.List`1<UnityEngine.MonoBehaviour> redrawableEntries = this.RedrawableEntries

		redrawableEntries.Add(options_Control_Dropdown) //(T item)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.OptionsPanel_Graphics
	System.Void FullScreenModeDropdown(StunLocalization.LocalizationKey textKey, UnityEngine.Events.UnityAction`1<UnityEngine.FullScreenMode> onValueChange, System.Func`1<UnityEngine.FullScreenMode> getQualitySetting)
		ProjectM.UI.OptionsPanel_Graphics/<>c__DisplayClass68_0 enumeratorInstance = new ProjectM.UI.OptionsPanel_Graphics/<>c__DisplayClass68_0()

		enumeratorInstance..ctor()
		enumeratorInstance.onValueChange = onValueChange
		System.Collections.Generic.List`1<UnityEngine.FullScreenMode> list = new System.Collections.Generic.List`1<UnityEngine.FullScreenMode>()

		list..ctor()
		enumeratorInstance.values = list
		ulong local8 = 0

		.Add(local8) //(T item)
		System.Int64 local9 = 1

		.Add(local9) //(T item)
		System.Int64 local10 = 3

		.Add(local10) //(T item)

		UnityEngine.FullScreenMode fullScreenMode = getQualitySetting.Invoke()
		System.Collections.Generic.List`1<System.String> list2 = new System.Collections.Generic.List`1<System.String>()

		list2..ctor()
		ulong local14 = 0
		ulong local15 = 0

		if (local15 < )
		    ulong local17 = 0
		    ulong local18 = 0
		    ulong local19 = 0
		    System.Collections.Generic.List`1<ProjectM.UI.OptionsPanel_Graphics/LocalizedWindowMode> localizedWindowModes = this.LocalizedWindowModes
		    System.Int32 _size = localizedWindowModes._size

		    if (local17 < _size)
		        ulong local22 = 0

		        System.ThrowHelper.ThrowArgumentOutOfRangeException()
		        T[] _items = localizedWindowModes._items
		        T t = _items[local19]
		        local17 += 1
		        local18 += 1
		        local19 += 20
		        System.Collections.Generic.List`1<ProjectM.UI.OptionsPanel_Graphics/LocalizedWindowMode> localizedWindowModes2 = this.LocalizedWindowModes
		        ulong local26 = 0

		        System.ThrowHelper.ThrowArgumentOutOfRangeException()
		        T[] _items2 = localizedWindowModes2._items
		        System.Int32 0 = 0
		        T t2 = _items2[]

		        ..ctor(local14) //(T value)
		    endif
            

		    System.String value = list2.Value

		    System.String string = StunLocalization.Localization.Get()

		    System.String string2 = local33.ToString()
		    local35 = local33

		    local19.Add(string2) //(T item)
		    local14 += 1
		endif
        
		UnityEngine.RectTransform contentNode = this.ContentNode
		ProjectM.UI.Options_Control_Dropdown dropdownPrefab = this.DropdownPrefab

		ProjectM.UI.Options_Control_Dropdown options_Control_Dropdown = StunShared.UI.UIHelper.InstantiatePrefabUnderAnchor<ProjectM.UI.Options_Control_Dropdown>(dropdownPrefab, contentNode) //(T prefab, RectTransform anchor)
		UnityEngine.Events.UnityAction`1<System.Int32> unityAction = new UnityEngine.Events.UnityAction`1<System.Int32>()

		unityAction..ctor(contentNode, {'<FullScreenModeDropdown>b__0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		options_Control_Dropdown.Initialize()
		System.Collections.Generic.List`1<UnityEngine.MonoBehaviour> redrawableEntries = this.RedrawableEntries

		redrawableEntries.Add(options_Control_Dropdown) //(T item)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.OptionsPanel_Graphics
	System.Void AddResolutionsDropdown(StunLocalization.LocalizationKey textKey, UnityEngine.Events.UnityAction`1<Unity.Mathematics.int2> onValueChange, System.Func`1<Unity.Mathematics.int2> getQualitySetting)
		ProjectM.UI.OptionsPanel_Graphics/<>c__DisplayClass69_0 enumeratorInstance = new ProjectM.UI.OptionsPanel_Graphics/<>c__DisplayClass69_0()

		enumeratorInstance..ctor()
		enumeratorInstance.onValueChange = onValueChange
		System.Collections.Generic.List`1<Unity.Mathematics.int2> list = new System.Collections.Generic.List`1<Unity.Mathematics.int2>()

		list..ctor()
		enumeratorInstance.values = list
		ulong local7 = 0

		UnityEngine.Resolution[] resolutions = UnityEngine.Screen.resolutions
		ulong local9 = 0
		ulong local10 = 0

		while (local9 < resolutions.Length)
		    ProjectM.UI.OptionsPanel_Graphics/<>c__DisplayClass69_1 enumeratorInstance2 = new ProjectM.UI.OptionsPanel_Graphics/<>c__DisplayClass69_1()

		    enumeratorInstance2..ctor()
		    local9 = local10
		    System.Int32 0 = 0
		    enumeratorInstance2.resolution.m_RefreshRate = 0

		    [instruction error - managed method being called is null]

		    [instruction error - managed method being called is null]
		    System.Func`2<Unity.Mathematics.int2,System.Boolean> func = new System.Func`2<Unity.Mathematics.int2,System.Boolean>()

		    func..ctor(enumeratorInstance2, {'<AddResolutionsDropdown>b__1' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		    System.Boolean boolean = System.Linq.Enumerable.Any<Unity.Mathematics.int2>()

		    if (boolean == False)

		        [instruction error - managed method being called is null]

		        [instruction error - managed method being called is null]

		        func.Add()
		    endif
            
		    local10 += 1
		    local9 = local10
		endwhile
        

		local10.Reverse()

		Unity.Mathematics.int2 int2 = getQualitySetting.Invoke()
		System.Collections.Generic.List`1<System.String> list2 = new System.Collections.Generic.List`1<System.String>()

		list2..ctor()
		ulong local22 = 0
		ulong local23 = 0
		  = local10.

		if (local23 >= list2)
            goto INSN_181A29B13
        endif
		ulong local24 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()
		  = local10.
		ulong local26 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()
		  = local10.

		System.String string = System.String.Format("{0}x{1}", local25, local25) //(String format, Object arg0, Object arg1)

		list2.Add(string) //(T item)
		ulong local30 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()
		  = local10.

		if ( != int2)
            goto INSN_181A29B06
        endif

		INSN_181A29B06:
		local22 += 1
		 += 8

		INSN_181A29B13:

		ProjectM.UI.Options_Control_Dropdown options_Control_Dropdown = StunShared.UI.UIHelper.InstantiatePrefabUnderAnchor<ProjectM.UI.Options_Control_Dropdown>(local22, local22) //(T prefab, RectTransform anchor)
		UnityEngine.Events.UnityAction`1<System.Int32> unityAction = new UnityEngine.Events.UnityAction`1<System.Int32>()

		unityAction..ctor(enumeratorInstance, {'<AddResolutionsDropdown>b__0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		options_Control_Dropdown.Initialize()

		options_Control_Dropdown.Add(options_Control_Dropdown) //(T item)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.OptionsPanel_Graphics
	System.Void RedrawEntries()
		. = 18446744073709551614
		ulong local1 = 0
		ulong local2 = 0
		System.Collections.Generic.List`1<UnityEngine.MonoBehaviour> redrawableEntries = this.RedrawableEntries

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean != False)
		    ulong local8 = 0

		    System.Boolean boolean2 = UnityEngine.Object.op_Inequality(local1, local8) //(Object x, Object y)

		    if (boolean2 != False)

		        UnityEngine.GameObject gameObject = local1.gameObject

		        UnityEngine.Object.Destroy(gameObject) //(Object obj)
		    endif
            

		    .Dispose()

		    if (local13 != 0)
                goto INSN_181A2AC8A
            endif

		    .Start()
		    return
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()

		    INSN_181A2AC8A:



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.OptionsPanel_Graphics
	System.Void OnAntiAliasingModeChange(ProjectM.AntiAliasingMode mode)
		System.Int32 local2 = mode.value__
		ulong local3 = 0

		UnityEngine.Camera main = UnityEngine.Camera.main
		ulong local6 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(main, local6) //(Object x, Object y)

		if (boolean != False)
		else
		    ulong local9 = 0

		    UnityEngine.Camera main2 = UnityEngine.Camera.main

		    UnityEngine.Rendering.HighDefinition.HDAdditionalCameraData component = main2.GetComponent<UnityEngine.Rendering.HighDefinition.HDAdditionalCameraData>()
		endif
        
		ulong local13 = 0

		System.Boolean boolean2 = UnityEngine.Object.op_Equality(component, local13) //(Object x, Object y)

		if (boolean2 != False)
            goto INSN_181A2AA23
        endif

		if (local2 == 0)
            goto INSN_181A2A9A9
        endif

		if (local2 == 0)
            goto INSN_181A2A997
        endif

		if (local2 == 0)
            goto INSN_181A2A985
        endif

		if (local2 != 1)
            goto INSN_181A2A9B9
        endif
		component.antialiasing = 3

		INSN_181A2A985:
		component.antialiasing = 2

		INSN_181A2A997:
		component.antialiasing = 1

		INSN_181A2A9A9:
		component.antialiasing = 0

		INSN_181A2A9B9:
		ProjectM.GraphicsSettings _Settings = this._Settings
		ulong local16 = 0
		_Settings.AntiAliasing = local2

		ProjectM.ClientSettings clientSettings = ProjectM.SettingsManager.ClientSettings
		ProjectM.GraphicsSettings graphicSettings = clientSettings.GraphicSettings
		graphicSettings.AntiAliasing = local2

		if (local2 == 2)
            goto INSN_181A2AA23
        endif
		ulong local19 = 0

		ProjectM.ClientSettings clientSettings2 = ProjectM.SettingsManager.ClientSettings
		ProjectM.GraphicsSettings graphicSettings2 = clientSettings2.GraphicSettings

		if (graphicSettings2.FsrQualityMode == constant31)
            goto INSN_181A2AA23
        endif
		ulong local22 = 0

		ProjectM.ClientSettings clientSettings3 = ProjectM.SettingsManager.ClientSettings
		ProjectM.GraphicsSettings graphicSettings3 = clientSettings3.GraphicSettings
		System.Single fsrSharpness = graphicSettings3.FsrSharpness

		ProjectM.GraphicsSettingsManager.TurnOffFSR(fsrSharpness) //(Single sharpness)

		INSN_181A2AA23:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.OptionsPanel_Graphics
	System.Void .ctor()
		System.Collections.Generic.List`1<ProjectM.UI.OptionsPanel_Graphics/LocalizedQualitySetting> list = new System.Collections.Generic.List`1<ProjectM.UI.OptionsPanel_Graphics/LocalizedQualitySetting>()

		list..ctor()
		this.LocalizedQualities = list
		System.Collections.Generic.List`1<ProjectM.UI.OptionsPanel_Graphics/LocalizedWindowMode> list2 = new System.Collections.Generic.List`1<ProjectM.UI.OptionsPanel_Graphics/LocalizedWindowMode>()

		list2..ctor()
		this.LocalizedWindowModes = list2
		System.Collections.Generic.List`1<ProjectM.UI.OptionsPanel_Graphics/LocalizedGraphicsPreset> list3 = new System.Collections.Generic.List`1<ProjectM.UI.OptionsPanel_Graphics/LocalizedGraphicsPreset>()

		list3..ctor()
		this.LocalizedGraphicsPresets = list3
		System.Collections.Generic.List`1<ProjectM.UI.OptionsPanel_Graphics/LocalizedClothSpeed> list4 = new System.Collections.Generic.List`1<ProjectM.UI.OptionsPanel_Graphics/LocalizedClothSpeed>()

		list4..ctor()
		this.LocalizedClothSpeeds = list4
		System.Collections.Generic.List`1<ProjectM.UI.OptionsPanel_Graphics/LocalizedFSRQualityMode> list5 = new System.Collections.Generic.List`1<ProjectM.UI.OptionsPanel_Graphics/LocalizedFSRQualityMode>()

		list5..ctor()
		this.LocalizedFSRQualityModes = list5
		System.Collections.Generic.List`1<UnityEngine.MonoBehaviour> list6 = new System.Collections.Generic.List`1<UnityEngine.MonoBehaviour>()

		list6..ctor()
		this.RedrawableEntries = list6

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.OptionsPanel_Graphics
	ProjectM.PresetMode <Start>b__49_0()
		ProjectM.GraphicsSettings _Settings = this._Settings
		System.Byte currentPresetMode = _Settings.CurrentPresetMode
		return currentPresetMode
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.OptionsPanel_Graphics
	System.Void <Start>b__49_1(Unity.Mathematics.int2 newValue)

		ProjectM.GraphicsSettingsManager.SetResolution(newValue) //(int2 resolution)
		ProjectM.GraphicsSettings _Settings = this._Settings
		_Settings.Resolution = newValue

		this.CheckForGraphicsPresetChanges()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.OptionsPanel_Graphics
	Unity.Mathematics.int2 <Start>b__49_2()
		ProjectM.GraphicsSettings _Settings = this._Settings
		Unity.Mathematics.int2 resolution = _Settings.Resolution
		return resolution
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.OptionsPanel_Graphics
	System.Void <Start>b__49_3(UnityEngine.FullScreenMode newValue)
		System.Int32 local2 = newValue.value__

		ProjectM.GraphicsSettingsManager.SetFullscreenMode()
		ProjectM.GraphicsSettings _Settings = this._Settings
		_Settings.WindowMode = local2

		this.CheckForGraphicsPresetChanges()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.OptionsPanel_Graphics
	System.Single <Start>b__49_5()
		ProjectM.GraphicsSettings _Settings = this._Settings
		System.Single local3 = local2 / 3.5
		System.Single local4 =  * 3.5
		return local4
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.OptionsPanel_Graphics
	System.Void <Start>b__49_6(System.Single newValue)
		ProjectM.GraphicsSettings _Settings = this._Settings
		System.Single local4 = newValue / 3.5
		System.Single local5 =  * 3.5
		_Settings.Brightness = local5

		this.CheckForGraphicsPresetChanges()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.OptionsPanel_Graphics
	System.Void <Start>b__49_7(ProjectM.QualitySetting newValue)
		ProjectM.GraphicsSettings _Settings = this._Settings
		_Settings.AmbientOcclusionQuality = newValue

		this.CheckForGraphicsPresetChanges()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.OptionsPanel_Graphics
	ProjectM.QualitySetting <Start>b__49_8()
		ProjectM.GraphicsSettings _Settings = this._Settings
		System.Byte ambientOcclusionQuality = _Settings.AmbientOcclusionQuality
		return ambientOcclusionQuality
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.OptionsPanel_Graphics
	System.Void <Start>b__49_9(ProjectM.QualitySetting newValue)
		ProjectM.GraphicsSettings _Settings = this._Settings
		_Settings.BloomQuality = newValue

		this.CheckForGraphicsPresetChanges()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.OptionsPanel_Graphics
	ProjectM.QualitySetting <Start>b__49_10()
		ProjectM.GraphicsSettings _Settings = this._Settings
		System.Byte bloomQuality = _Settings.BloomQuality
		return bloomQuality
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.OptionsPanel_Graphics
	System.Void <Start>b__49_11(ProjectM.QualitySetting newValue)
		ProjectM.GraphicsSettings _Settings = this._Settings
		_Settings.ShadowQuality = newValue

		this.CheckForGraphicsPresetChanges()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.OptionsPanel_Graphics
	ProjectM.QualitySetting <Start>b__49_12()
		ProjectM.GraphicsSettings _Settings = this._Settings
		System.Byte shadowQuality = _Settings.ShadowQuality
		return shadowQuality
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.OptionsPanel_Graphics
	System.Void <Start>b__49_13(ProjectM.QualitySetting newValue)
		ProjectM.GraphicsSettings _Settings = this._Settings
		_Settings.VolumetricsQuality = newValue

		this.CheckForGraphicsPresetChanges()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.OptionsPanel_Graphics
	ProjectM.QualitySetting <Start>b__49_14()
		ProjectM.GraphicsSettings _Settings = this._Settings
		System.Byte volumetricsQuality = _Settings.VolumetricsQuality
		return volumetricsQuality
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.OptionsPanel_Graphics
	ProjectM.AntiAliasingMode <Start>b__49_15()
		ProjectM.GraphicsSettings _Settings = this._Settings
		System.Byte antiAliasing = _Settings.AntiAliasing
		return antiAliasing
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.OptionsPanel_Graphics
	System.Boolean <Start>b__49_16()
		ProjectM.GraphicsSettings _Settings = this._Settings
		System.Boolean verticalSync = _Settings.VerticalSync
		return verticalSync
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.OptionsPanel_Graphics
	System.Void <Start>b__49_17(System.Boolean newValue)
		ProjectM.GraphicsSettings _Settings = this._Settings
		_Settings.VerticalSync = newValue
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.OptionsPanel_Graphics
	System.Boolean <Start>b__49_18()
		ProjectM.GraphicsSettings _Settings = this._Settings
		System.Boolean motionBlur = _Settings.MotionBlur
		return motionBlur
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.OptionsPanel_Graphics
	System.Void <Start>b__49_19(System.Boolean newValue)
		ProjectM.GraphicsSettings _Settings = this._Settings
		_Settings.MotionBlur = newValue
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.OptionsPanel_Graphics
	System.Boolean <Start>b__49_20()
		ProjectM.GraphicsSettings _Settings = this._Settings
		System.Boolean depthOfField = _Settings.DepthOfField
		return depthOfField
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.OptionsPanel_Graphics
	System.Void <Start>b__49_21(System.Boolean newValue)
		ProjectM.GraphicsSettings _Settings = this._Settings
		_Settings.DepthOfField = newValue
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.OptionsPanel_Graphics
	System.Boolean <Start>b__49_22()
		ProjectM.GraphicsSettings _Settings = this._Settings
		System.Boolean highQualityVegetation = _Settings.HighQualityVegetation
		return highQualityVegetation
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.OptionsPanel_Graphics
	System.Void <Start>b__49_23(System.Boolean newValue)
		ProjectM.GraphicsSettings _Settings = this._Settings
		_Settings.HighQualityVegetation = newValue

		this.CheckForGraphicsPresetChanges()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.OptionsPanel_Graphics
	System.Boolean <Start>b__49_24()
		ProjectM.GraphicsSettings _Settings = this._Settings
		System.Boolean lowQualityAtmosphere = _Settings.LowQualityAtmosphere
		return lowQualityAtmosphere
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.OptionsPanel_Graphics
	System.Void <Start>b__49_25(System.Boolean newValue)
		ProjectM.GraphicsSettings _Settings = this._Settings
		_Settings.LowQualityAtmosphere = newValue

		this.CheckForGraphicsPresetChanges()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.OptionsPanel_Graphics
	System.Boolean <Start>b__49_26()
		ProjectM.GraphicsSettings _Settings = this._Settings
		System.Boolean bloodEffectsEnabled = _Settings.BloodEffectsEnabled
		return bloodEffectsEnabled
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.OptionsPanel_Graphics
	System.Void <Start>b__49_27(System.Boolean newValue)
		ProjectM.GraphicsSettings _Settings = this._Settings
		_Settings.BloodEffectsEnabled = newValue
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.OptionsPanel_Graphics
	System.Single <Start>b__49_28()
		ProjectM.GraphicsSettings _Settings = this._Settings
		System.Single screenShakeAmplitude = _Settings.ScreenShakeAmplitude
		return screenShakeAmplitude
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.OptionsPanel_Graphics
	System.Void <Start>b__49_29(System.Single newValue)
		ProjectM.GraphicsSettings _Settings = this._Settings
		_Settings.ScreenShakeAmplitude = newValue
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.OptionsPanel_Graphics
	System.Void <Start>b__49_30(ProjectM.QualitySetting newValue)
		ProjectM.GraphicsSettings _Settings = this._Settings
		_Settings.ClothQuality = newValue

		this.CheckForGraphicsPresetChanges()
		this.NeedsHybridModelRefresh = True
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.OptionsPanel_Graphics
	ProjectM.QualitySetting <Start>b__49_31()
		ProjectM.GraphicsSettings _Settings = this._Settings
		System.Byte clothQuality = _Settings.ClothQuality
		return clothQuality
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.OptionsPanel_Graphics
	System.Void <Start>b__49_32(ProjectM.ClothUpdateSpeed newValue)
		ProjectM.GraphicsSettings _Settings = this._Settings
		_Settings.ClothUpdateRate = newValue

		this.CheckForGraphicsPresetChanges()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.OptionsPanel_Graphics
	ProjectM.ClothUpdateSpeed <Start>b__49_33()
		ProjectM.GraphicsSettings _Settings = this._Settings
		System.Byte clothUpdateRate = _Settings.ClothUpdateRate
		return clothUpdateRate
		throw new System.NullReferenceException()


