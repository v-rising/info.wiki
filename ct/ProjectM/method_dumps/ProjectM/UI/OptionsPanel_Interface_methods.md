Type: OptionsPanel_Interface


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.OptionsPanel_Interface
	System.Void Start()
		ulong local1 = 0

		ProjectM.ClientSettings clientSettings = ProjectM.SettingsManager.ClientSettings
		this._ClientSettings = clientSettings
		ProjectM.ClientSettings _ClientSettings = this._ClientSettings
		ProjectM.InterfaceSettings interface = _ClientSettings.Interface
		this._Settings = interface
		ProjectM.UI.OptionsCategoryHeader categoryHeaderPrefab = this.CategoryHeaderPrefab
		UnityEngine.RectTransform contentNode = this.ContentNode

		ProjectM.UI.OptionsCategoryHeader optionsCategoryHeader = ProjectM.UI.OptionsHelper.AddHeader(contentNode, categoryHeaderPrefab, null) //(RectTransform node, OptionsCategoryHeader headerPrefab, LocalizationKey localizationKey)

		ProjectM.UI.Options_Control_Dropdown options_Control_Dropdown = this.AddLocalizationDropdown()
		System.Func`1<System.Boolean> func = new System.Func`1<System.Boolean>()

		func..ctor(this, {'<Start>b__24_0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		UnityEngine.Events.UnityAction`1<System.Boolean> unityAction = new UnityEngine.Events.UnityAction`1<System.Boolean>()

		unityAction..ctor(this, {'<Start>b__24_1' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		UnityEngine.RectTransform contentNode2 = this.ContentNode
		ulong local18 = 0

		ProjectM.UI.Options_Control_Checkbox options_Control_Checkbox = ProjectM.UI.OptionsHelper.AddToggle()
		System.Func`1<System.Boolean> func2 = new System.Func`1<System.Boolean>()

		func2..ctor(this, {'<Start>b__24_2' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		UnityEngine.Events.UnityAction`1<System.Boolean> unityAction2 = new UnityEngine.Events.UnityAction`1<System.Boolean>()

		unityAction2..ctor(this, {'<Start>b__24_3' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		UnityEngine.RectTransform contentNode3 = this.ContentNode

		ProjectM.UI.Options_Control_Checkbox options_Control_Checkbox2 = ProjectM.UI.OptionsHelper.AddToggle()
		System.Func`1<System.Boolean> func3 = new System.Func`1<System.Boolean>()

		func3..ctor(this, {'<Start>b__24_4' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		UnityEngine.Events.UnityAction`1<System.Boolean> unityAction3 = new UnityEngine.Events.UnityAction`1<System.Boolean>()

		unityAction3..ctor(this, {'<Start>b__24_5' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		UnityEngine.RectTransform contentNode4 = this.ContentNode

		ProjectM.UI.Options_Control_Checkbox options_Control_Checkbox3 = ProjectM.UI.OptionsHelper.AddToggle()
		System.Func`1<System.Boolean> func4 = new System.Func`1<System.Boolean>()

		func4..ctor(this, {'<Start>b__24_6' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		UnityEngine.Events.UnityAction`1<System.Boolean> unityAction4 = new UnityEngine.Events.UnityAction`1<System.Boolean>()

		unityAction4..ctor(this, {'<Start>b__24_7' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		UnityEngine.RectTransform contentNode5 = this.ContentNode

		ProjectM.UI.Options_Control_Checkbox options_Control_Checkbox4 = ProjectM.UI.OptionsHelper.AddToggle()
		UnityEngine.RectTransform contentNode6 = this.ContentNode

		ProjectM.UI.OptionsCategoryHeader optionsCategoryHeader2 = ProjectM.UI.OptionsHelper.AddHeader()
		System.Func`1<System.Boolean> func5 = new System.Func`1<System.Boolean>()

		func5..ctor(this, {'<Start>b__24_8' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		UnityEngine.Events.UnityAction`1<System.Boolean> unityAction5 = new UnityEngine.Events.UnityAction`1<System.Boolean>()

		unityAction5..ctor(this, {'<Start>b__24_9' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		UnityEngine.RectTransform contentNode7 = this.ContentNode

		ProjectM.UI.Options_Control_Checkbox options_Control_Checkbox5 = ProjectM.UI.OptionsHelper.AddToggle()
		System.Func`1<System.Boolean> func6 = new System.Func`1<System.Boolean>()

		func6..ctor(this, {'<Start>b__24_10' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		UnityEngine.Events.UnityAction`1<System.Boolean> unityAction6 = new UnityEngine.Events.UnityAction`1<System.Boolean>()

		unityAction6..ctor(this, {'<Start>b__24_11' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		UnityEngine.RectTransform contentNode8 = this.ContentNode

		ProjectM.UI.Options_Control_Checkbox options_Control_Checkbox6 = ProjectM.UI.OptionsHelper.AddToggle()
		System.Func`1<System.Boolean> func7 = new System.Func`1<System.Boolean>()

		func7..ctor(this, {'<Start>b__24_12' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		UnityEngine.Events.UnityAction`1<System.Boolean> unityAction7 = new UnityEngine.Events.UnityAction`1<System.Boolean>()

		unityAction7..ctor(this, {'<Start>b__24_13' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		UnityEngine.RectTransform contentNode9 = this.ContentNode

		ProjectM.UI.Options_Control_Checkbox options_Control_Checkbox7 = ProjectM.UI.OptionsHelper.AddToggle()
		ProjectM.InterfaceSettings _Settings = this._Settings
		System.Single chatSize = _Settings.ChatSize
		UnityEngine.Events.UnityAction`1<System.Single> unityAction8 = new UnityEngine.Events.UnityAction`1<System.Single>()

		unityAction8..ctor(this, {'<Start>b__24_14' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		System.Func`2<System.Single,System.Single> func8 = new System.Func`2<System.Single,System.Single>()

		func8..ctor(this, {'DisplayValueTransform' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		UnityEngine.RectTransform contentNode10 = this.ContentNode
		ProjectM.UI.Options_Control_Slider sliderPrefab = this.SliderPrefab

		ProjectM.UI.Options_Control_Slider options_Control_Slider = StunShared.UI.UIHelper.InstantiatePrefabUnderAnchor<ProjectM.UI.Options_Control_Slider>(sliderPrefab, contentNode10) //(T prefab, RectTransform anchor)

		options_Control_Slider.Initialize()
		System.Func`1<System.Boolean> func9 = new System.Func`1<System.Boolean>()

		func9..ctor(this, {'<Start>b__24_15' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		UnityEngine.Events.UnityAction`1<System.Boolean> unityAction9 = new UnityEngine.Events.UnityAction`1<System.Boolean>()

		unityAction9..ctor(this, {'<Start>b__24_16' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		UnityEngine.RectTransform contentNode11 = this.ContentNode

		ProjectM.UI.Options_Control_Checkbox options_Control_Checkbox8 = ProjectM.UI.OptionsHelper.AddToggle()
		System.Func`1<System.Boolean> func10 = new System.Func`1<System.Boolean>()

		func10..ctor(this, {'<Start>b__24_17' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		UnityEngine.Events.UnityAction`1<System.Boolean> unityAction10 = new UnityEngine.Events.UnityAction`1<System.Boolean>()

		unityAction10..ctor(this, {'<Start>b__24_18' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		UnityEngine.RectTransform contentNode12 = this.ContentNode

		ProjectM.UI.Options_Control_Checkbox options_Control_Checkbox9 = ProjectM.UI.OptionsHelper.AddToggle()
		UnityEngine.RectTransform contentNode13 = this.ContentNode

		ProjectM.UI.OptionsCategoryHeader optionsCategoryHeader3 = ProjectM.UI.OptionsHelper.AddHeader()
		System.Func`1<System.Boolean> func11 = new System.Func`1<System.Boolean>()

		func11..ctor(this, {'<Start>b__24_19' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		UnityEngine.Events.UnityAction`1<System.Boolean> unityAction11 = new UnityEngine.Events.UnityAction`1<System.Boolean>()

		unityAction11..ctor(this, {'<Start>b__24_20' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		UnityEngine.RectTransform contentNode14 = this.ContentNode

		ProjectM.UI.Options_Control_Checkbox options_Control_Checkbox10 = ProjectM.UI.OptionsHelper.AddToggle()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.OptionsPanel_Interface
	System.Void AddHeader(StunLocalization.LocalizationKey textKey)
		UnityEngine.RectTransform contentNode = this.ContentNode

		ProjectM.UI.OptionsCategoryHeader optionsCategoryHeader = ProjectM.UI.OptionsHelper.AddHeader()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.OptionsPanel_Interface
	System.Void AddToggle(StunLocalization.LocalizationKey textKey, System.Func`1<System.Boolean> initValueFunc, UnityEngine.Events.UnityAction`1<System.Boolean> onValueChange)
		UnityEngine.RectTransform contentNode = this.ContentNode

		ProjectM.UI.Options_Control_Checkbox options_Control_Checkbox = ProjectM.UI.OptionsHelper.AddToggle()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.OptionsPanel_Interface
	System.Void AddSlider(StunLocalization.LocalizationKey textKey, StunLocalization.LocalizationKey valueKey, System.Single minValue, System.Single maxValue, System.Single initValue, UnityEngine.Events.UnityAction`1<System.Single> onValueChange, System.Func`2<System.Single,System.Single> displayValueTransformer)
		UnityEngine.RectTransform contentNode = this.ContentNode
		ProjectM.UI.Options_Control_Slider sliderPrefab = this.SliderPrefab

		ProjectM.UI.Options_Control_Slider options_Control_Slider = StunShared.UI.UIHelper.InstantiatePrefabUnderAnchor<ProjectM.UI.Options_Control_Slider>(sliderPrefab, contentNode) //(T prefab, RectTransform anchor)

		options_Control_Slider.Initialize()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.OptionsPanel_Interface
	System.Single DisplayValueTransform(System.Single value)
		return 



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.OptionsPanel_Interface
	ProjectM.UI.Options_Control_Dropdown AddLocalizationDropdown(StunLocalization.LocalizationKey textKey)
		ProjectM.UI.OptionsPanel_Interface/<>c__DisplayClass29_0 enumeratorInstance = new ProjectM.UI.OptionsPanel_Interface/<>c__DisplayClass29_0()

		enumeratorInstance..ctor()
		enumeratorInstance.<>4__this = this
		ulong local5 = 0

		System.String streamingAssetsPath = UnityEngine.Application.streamingAssetsPath

		System.String string = System.IO.Path.Combine(streamingAssetsPath, "Localization") //(String path1, String path2)
		System.Collections.Generic.List`1<System.String> list = new System.Collections.Generic.List`1<System.String>()

		list..ctor()
		enumeratorInstance.localizations = list
		System.Collections.Generic.List`1<System.String> list2 = new System.Collections.Generic.List`1<System.String>()

		list2..ctor()
		System.Collections.Generic.Dictionary`2<System.String,System.String> dictionary = new System.Collections.Generic.Dictionary`2<System.String,System.String>()

		dictionary..ctor()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		System.String[] files = System.IO.Directory.GetFiles(string, "*.json") //(String path, String searchPattern)
		ulong local19 = 0
		ulong local20 = 0
		System.Int32 length = files.Length

		if (local19 < length)
		    System.String string2 = files[local20]

		    System.String fileNameWithoutExtension = System.IO.Path.GetFileNameWithoutExtension(string2) //(String path)

		    [instruction error - managed method being called is null]

		    if (fileNameWithoutExtension == 0)
		        System.Collections.Generic.List`1<System.String> localizations = enumeratorInstance.localizations

		        localizations.Add(fileNameWithoutExtension) //(T item)

		        System.String string3 = fileNameWithoutExtension.ToLower()

		        System.Boolean boolean = dictionary.TryGetValue()

		        list2.Add(fileNameWithoutExtension) //(T item)
		    endif
            
		    local20 += 1
		endif
        
		ulong local30 = 0
		ulong local31 = 0
		System.Collections.Generic.List`1<System.String> localizations2 = enumeratorInstance.localizations

		if (local31 >= )
            goto INSN_182ABAAA9
        endif
		System.String _CurrentLanguage = StunLocalization.Localization._CurrentLanguage

		[instruction error - managed method being called is null]

		if (Localization != 0)
            goto INSN_182ABAA2D
        endif
		System.Collections.Generic.List`1<System.String> localizations3 = enumeratorInstance.localizations

		System.String string4 = .ToLower()

		System.String string5 = string4.ToLower()

		[instruction error - managed method being called is null]

		INSN_182ABAA2D:
		ulong local42 = 0

		System.String defaultLanguage = StunLocalization.Localization.DefaultLanguage

		[instruction error - managed method being called is null]

		if (defaultLanguage != 0)
            goto INSN_182ABAAA0
        endif
		System.Collections.Generic.List`1<System.String> localizations4 = enumeratorInstance.localizations

		System.String string6 = defaultLanguage.ToLower()
		ulong local48 = 0

		System.String defaultLanguage2 = StunLocalization.Localization.DefaultLanguage

		System.String string7 = defaultLanguage2.ToLower()

		[instruction error - managed method being called is null]

		INSN_182ABAAA0:
		local30 += 1

		INSN_182ABAAA9:
		UnityEngine.RectTransform contentNode = this.ContentNode
		ProjectM.UI.Options_Control_Dropdown dropdownPrefab = this.DropdownPrefab

		ProjectM.UI.Options_Control_Dropdown options_Control_Dropdown = StunShared.UI.UIHelper.InstantiatePrefabUnderAnchor<ProjectM.UI.Options_Control_Dropdown>(dropdownPrefab, contentNode) //(T prefab, RectTransform anchor)
		UnityEngine.Events.UnityAction`1<System.Int32> unityAction = new UnityEngine.Events.UnityAction`1<System.Int32>()

		unityAction..ctor(enumeratorInstance, {'<AddLocalizationDropdown>b__0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		options_Control_Dropdown.Initialize()
		return options_Control_Dropdown
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.OptionsPanel_Interface
	System.Void ToggleAnalytics(System.Boolean value)
		ProjectM.ClientSettings _ClientSettings = this._ClientSettings
		ProjectM.GameClientSettings gameClient = _ClientSettings.GameClient
		gameClient.EnableGameAnalytics = value

		if (value == False)
		    ulong local4 = 0

		    System.Boolean boolean = ProjectM.StunAnalytics.OptOut()
		    return
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.OptionsPanel_Interface
	System.Void OnDisable()
		ProjectM.ClientSettings _ClientSettings = this._ClientSettings

		if (_ClientSettings != 0)
		    ulong local2 = 0
		    System.String localPath = ProjectM.ClientSettings.LocalPath

		    _ClientSettings.SaveToPath(localPath, True, local2) //(String path, Boolean removeDefaultValues, Boolean saveWholeFile)
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.OptionsPanel_Interface
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.OptionsPanel_Interface
	System.Boolean <Start>b__24_0()
		ProjectM.InterfaceSettings _Settings = this._Settings
		System.Boolean skipIntroCinematic = _Settings.SkipIntroCinematic
		return skipIntroCinematic
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.OptionsPanel_Interface
	System.Void <Start>b__24_1(System.Boolean v)
		ProjectM.InterfaceSettings _Settings = this._Settings
		_Settings.SkipIntroCinematic = v
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.OptionsPanel_Interface
	System.Boolean <Start>b__24_2()
		ProjectM.InterfaceSettings _Settings = this._Settings
		System.Boolean allowFriendsToJoinThroughSteam = _Settings.AllowFriendsToJoinThroughSteam
		return allowFriendsToJoinThroughSteam
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.OptionsPanel_Interface
	System.Void <Start>b__24_3(System.Boolean v)
		ProjectM.InterfaceSettings _Settings = this._Settings
		_Settings.AllowFriendsToJoinThroughSteam = v
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.OptionsPanel_Interface
	System.Boolean <Start>b__24_4()
		ProjectM.InterfaceSettings _Settings = this._Settings
		System.Boolean steamRichPresenceEnabled = _Settings.SteamRichPresenceEnabled
		return steamRichPresenceEnabled
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.OptionsPanel_Interface
	System.Void <Start>b__24_5(System.Boolean v)
		ProjectM.InterfaceSettings _Settings = this._Settings
		_Settings.SteamRichPresenceEnabled = v
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.OptionsPanel_Interface
	System.Boolean <Start>b__24_6()
		ProjectM.ClientSettings _ClientSettings = this._ClientSettings
		ProjectM.GeneralSettings general = _ClientSettings.General
		System.Boolean enableConsole = general.EnableConsole
		return enableConsole
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.OptionsPanel_Interface
	System.Void <Start>b__24_7(System.Boolean v)
		ProjectM.ClientSettings _ClientSettings = this._ClientSettings
		ProjectM.GeneralSettings general = _ClientSettings.General
		general.EnableConsole = v
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.OptionsPanel_Interface
	System.Boolean <Start>b__24_8()
		ProjectM.InterfaceSettings _Settings = this._Settings
		System.Boolean steamerMode = _Settings.SteamerMode
		return steamerMode
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.OptionsPanel_Interface
	System.Void <Start>b__24_9(System.Boolean v)
		ProjectM.InterfaceSettings _Settings = this._Settings
		_Settings.SteamerMode = v
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.OptionsPanel_Interface
	System.Boolean <Start>b__24_10()
		ProjectM.InterfaceSettings _Settings = this._Settings
		System.Boolean showGlobalChat = _Settings.ShowGlobalChat
		return showGlobalChat
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.OptionsPanel_Interface
	System.Void <Start>b__24_11(System.Boolean v)
		ProjectM.InterfaceSettings _Settings = this._Settings
		_Settings.ShowGlobalChat = v
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.OptionsPanel_Interface
	System.Boolean <Start>b__24_12()
		ProjectM.InterfaceSettings _Settings = this._Settings
		System.Boolean lockMinimapRotation = _Settings.LockMinimapRotation
		return lockMinimapRotation
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.OptionsPanel_Interface
	System.Void <Start>b__24_13(System.Boolean v)
		ProjectM.InterfaceSettings _Settings = this._Settings
		_Settings.LockMinimapRotation = v
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.OptionsPanel_Interface
	System.Void <Start>b__24_14(System.Single x)
		ProjectM.InterfaceSettings _Settings = this._Settings
		_Settings.ChatSize = x
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.OptionsPanel_Interface
	System.Boolean <Start>b__24_15()
		ProjectM.InterfaceSettings _Settings = this._Settings
		System.Boolean showChatTimeStamps = _Settings.ShowChatTimeStamps
		return showChatTimeStamps
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.OptionsPanel_Interface
	System.Void <Start>b__24_16(System.Boolean v)
		ProjectM.InterfaceSettings _Settings = this._Settings
		_Settings.ShowChatTimeStamps = v
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.OptionsPanel_Interface
	System.Boolean <Start>b__24_17()
		ProjectM.InterfaceSettings _Settings = this._Settings
		System.Boolean toggleEquipMode = _Settings.ToggleEquipMode
		return toggleEquipMode
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.OptionsPanel_Interface
	System.Void <Start>b__24_18(System.Boolean v)
		ProjectM.InterfaceSettings _Settings = this._Settings
		_Settings.ToggleEquipMode = v
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.OptionsPanel_Interface
	System.Boolean <Start>b__24_19()
		ProjectM.ClientSettings _ClientSettings = this._ClientSettings
		ProjectM.GameClientSettings gameClient = _ClientSettings.GameClient
		System.Boolean enableGameAnalytics = gameClient.EnableGameAnalytics
		return enableGameAnalytics
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.OptionsPanel_Interface
	System.Void <Start>b__24_20(System.Boolean v)
		ProjectM.ClientSettings _ClientSettings = this._ClientSettings
		ProjectM.GameClientSettings gameClient = _ClientSettings.GameClient
		gameClient.EnableGameAnalytics = v

		if (v == False)
		    ulong local4 = 0

		    System.Boolean boolean = ProjectM.StunAnalytics.OptOut()
		    return
		endif
        
		return
		throw new System.NullReferenceException()


