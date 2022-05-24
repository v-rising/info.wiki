Type: OptionsPanel_Sound


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.OptionsPanel_Sound
	System.Void Start()
		ulong local1 = 0

		ProjectM.ClientSettings clientSettings = ProjectM.SettingsManager.ClientSettings
		this._ClientSettings = clientSettings
		ProjectM.ClientSettings _ClientSettings = this._ClientSettings
		ProjectM.SoundSettings sound = _ClientSettings.Sound
		this._Settings = sound
		ulong local5 = 0

		Unity.Entities.World defaultWorld = ProjectM.WorldUtility.DefaultWorld

		ProjectM.Audio.StudioManagerSystem orCreateSystem = defaultWorld.GetOrCreateSystem<ProjectM.Audio.StudioManagerSystem>()
		this._StudioManagerSystem = orCreateSystem
		ProjectM.Audio.StudioManagerSystem _StudioManagerSystem = this._StudioManagerSystem
		Stunlock.Fmod.StudioManager StudioManager = _StudioManagerSystem.<StudioManager>k__BackingField
		this._StudioManager = StudioManager
		Stunlock.Fmod.StudioManager _StudioManager = this._StudioManager
		FMOD.Studio.System studioSystem = _StudioManager.studioSystem
		this._StudioSystem = studioSystem

		System.Boolean isInitialized = _StudioManager.IsInitialized

		if (isInitialized != False)
		    ulong local14 = 0

		    FMOD.RESULT coreSystem = .getCoreSystem()

		    if (coreSystem == 0)

		        this.UpdateDriverList()
		        ProjectM.UI.OptionsCategoryHeader categoryHeaderPrefab = this.CategoryHeaderPrefab
		        UnityEngine.RectTransform contentNode = this.ContentNode

		        ProjectM.UI.OptionsCategoryHeader optionsCategoryHeader = ProjectM.UI.OptionsHelper.AddHeader(contentNode, categoryHeaderPrefab, local14) //(RectTransform node, OptionsCategoryHeader headerPrefab, LocalizationKey localizationKey)
		        System.Func`1<System.Boolean> func = new System.Func`1<System.Boolean>()

		        func..ctor(this, {'<Start>b__42_0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		        UnityEngine.Events.UnityAction`1<System.Boolean> unityAction = new UnityEngine.Events.UnityAction`1<System.Boolean>()

		        unityAction..ctor(this, {'<Start>b__42_1' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		        UnityEngine.RectTransform contentNode2 = this.ContentNode
		        ulong local27 = 0

		        ProjectM.UI.Options_Control_Checkbox options_Control_Checkbox = ProjectM.UI.OptionsHelper.AddToggle()
		        System.Func`1<System.Boolean> func2 = new System.Func`1<System.Boolean>()

		        func2..ctor(this, {'<Start>b__42_2' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		        UnityEngine.Events.UnityAction`1<System.Boolean> unityAction2 = new UnityEngine.Events.UnityAction`1<System.Boolean>()

		        unityAction2..ctor(this, {'<Start>b__42_3' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		        UnityEngine.RectTransform contentNode3 = this.ContentNode

		        ProjectM.UI.Options_Control_Checkbox options_Control_Checkbox2 = ProjectM.UI.OptionsHelper.AddToggle()
		        System.Func`1<System.Boolean> func3 = new System.Func`1<System.Boolean>()

		        func3..ctor(this, {'<Start>b__42_4' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		        UnityEngine.Events.UnityAction`1<System.Boolean> unityAction3 = new UnityEngine.Events.UnityAction`1<System.Boolean>()

		        unityAction3..ctor(this, {'<Start>b__42_5' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		        UnityEngine.RectTransform contentNode4 = this.ContentNode

		        ProjectM.UI.Options_Control_Checkbox options_Control_Checkbox3 = ProjectM.UI.OptionsHelper.AddToggle()
		        System.Func`1<System.Boolean> func4 = new System.Func`1<System.Boolean>()

		        func4..ctor(this, {'<Start>b__42_6' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		        UnityEngine.Events.UnityAction`1<System.Boolean> unityAction4 = new UnityEngine.Events.UnityAction`1<System.Boolean>()

		        unityAction4..ctor(this, {'<Start>b__42_7' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		        UnityEngine.RectTransform contentNode5 = this.ContentNode

		        ProjectM.UI.Options_Control_Checkbox options_Control_Checkbox4 = ProjectM.UI.OptionsHelper.AddToggle()
		        UnityEngine.RectTransform contentNode6 = this.ContentNode

		        ProjectM.UI.OptionsCategoryHeader optionsCategoryHeader2 = ProjectM.UI.OptionsHelper.AddHeader()
		        System.Guid masterBusGuid = ProjectM.Audio.FmodHelper.MasterBusGuid
		        UnityEngine.Events.UnityAction`1<System.Single> unityAction5 = new UnityEngine.Events.UnityAction`1<System.Single>()

		        unityAction5..ctor(this, {'<Start>b__42_8' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		        this.AddBusVolumeSlider()
		        System.Guid musicGuid = ProjectM.Audio.FmodHelper.MusicGuid
		        UnityEngine.Events.UnityAction`1<System.Single> unityAction6 = new UnityEngine.Events.UnityAction`1<System.Single>()

		        unityAction6..ctor(this, {'<Start>b__42_9' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		        this.AddVcaVolumeSlider()
		        System.Guid soundEffectsGuid = ProjectM.Audio.FmodHelper.SoundEffectsGuid
		        UnityEngine.Events.UnityAction`1<System.Single> unityAction7 = new UnityEngine.Events.UnityAction`1<System.Single>()

		        unityAction7..ctor(this, {'<Start>b__42_10' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		        this.AddVcaVolumeSlider()
		        System.Guid ambienceGuid = ProjectM.Audio.FmodHelper.AmbienceGuid
		        UnityEngine.Events.UnityAction`1<System.Single> unityAction8 = new UnityEngine.Events.UnityAction`1<System.Single>()

		        unityAction8..ctor(this, {'<Start>b__42_11' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		        this.AddVcaVolumeSlider()
		        System.Guid voiceOverGuid = ProjectM.Audio.FmodHelper.VoiceOverGuid
		        UnityEngine.Events.UnityAction`1<System.Single> unityAction9 = new UnityEngine.Events.UnityAction`1<System.Single>()

		        unityAction9..ctor(this, {'<Start>b__42_12' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		        this.AddVcaVolumeSlider()
		        System.Guid uIEffectsGuid = ProjectM.Audio.FmodHelper.UIEffectsGuid
		        UnityEngine.Events.UnityAction`1<System.Single> unityAction10 = new UnityEngine.Events.UnityAction`1<System.Single>()

		        unityAction10..ctor(this, {'<Start>b__42_13' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		        this.AddVcaVolumeSlider()
		        UnityEngine.RectTransform contentNode7 = this.ContentNode

		        ProjectM.UI.OptionsCategoryHeader optionsCategoryHeader3 = ProjectM.UI.OptionsHelper.AddHeader()
		        System.Func`1<System.Boolean> func5 = new System.Func`1<System.Boolean>()

		        func5..ctor(this, {'<Start>b__42_14' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		        UnityEngine.Events.UnityAction`1<System.Boolean> unityAction11 = new UnityEngine.Events.UnityAction`1<System.Boolean>()

		        unityAction11..ctor(this, {'<Start>b__42_15' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		        UnityEngine.RectTransform contentNode8 = this.ContentNode

		        ProjectM.UI.Options_Control_Checkbox options_Control_Checkbox5 = ProjectM.UI.OptionsHelper.AddToggle()
		        System.Func`1<System.Boolean> <>9__42_16 = ProjectM.UI.OptionsPanel_Sound/<>c.<>9__42_16

		        if (<>9__42_16 == 0)
		            ProjectM.UI.OptionsPanel_Sound/<>c <>c = ProjectM.UI.OptionsPanel_Sound/<>c.<>9
		            System.Func`1<System.Boolean> func6 = new System.Func`1<System.Boolean>()

		            func6..ctor(<>c, {'<Start>b__42_16' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		             += 8
		            ProjectM.UI.OptionsPanel_Sound/<>c.<>9 = func6
		        endif
                
		        UnityEngine.Events.UnityAction`1<System.Boolean> <>9__42_17 = ProjectM.UI.OptionsPanel_Sound/<>c.<>9__42_17

		        if (<>9__42_17 != 0)
                    goto INSN_182ABDCF4
                endif
		        ProjectM.UI.OptionsPanel_Sound/<>c <>c2 = ProjectM.UI.OptionsPanel_Sound/<>c.<>9
		        UnityEngine.Events.UnityAction`1<System.Boolean> unityAction12 = new UnityEngine.Events.UnityAction`1<System.Boolean>()

		        unityAction12..ctor(<>c2, {'<Start>b__42_17' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		         += 16
		        ProjectM.UI.OptionsPanel_Sound/<>c.<>9 = unityAction12

		        INSN_182ABDCF4:
		        UnityEngine.RectTransform contentNode9 = this.ContentNode

		        ProjectM.UI.Options_Control_Checkbox options_Control_Checkbox6 = ProjectM.UI.OptionsHelper.AddToggle()
		        ProjectM.SoundSettings _Settings = this._Settings
		        System.Single vOIPVolume = _Settings.VOIPVolume
		        UnityEngine.Events.UnityAction`1<System.Single> unityAction13 = new UnityEngine.Events.UnityAction`1<System.Single>()

		        unityAction13..ctor(this, {'SetVoiceVolume' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		        System.Func`2<System.Single,System.Single> func7 = new System.Func`2<System.Single,System.Single>()

		        func7..ctor(this, {'VolumeDisplayValueTransform' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		        UnityEngine.RectTransform contentNode10 = this.ContentNode
		        ProjectM.UI.Options_Control_Slider sliderPrefab = this.SliderPrefab

		        ProjectM.UI.Options_Control_Slider options_Control_Slider = StunShared.UI.UIHelper.InstantiatePrefabUnderAnchor<ProjectM.UI.Options_Control_Slider>(sliderPrefab, contentNode10) //(T prefab, RectTransform anchor)

		        options_Control_Slider.Initialize()
		        System.Func`1<System.Boolean> func8 = new System.Func`1<System.Boolean>()

		        func8..ctor(this, {'<Start>b__42_18' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		        UnityEngine.Events.UnityAction`1<System.Boolean> unityAction14 = new UnityEngine.Events.UnityAction`1<System.Boolean>()

		        unityAction14..ctor(this, {'<Start>b__42_19' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		        UnityEngine.RectTransform contentNode11 = this.ContentNode

		        ProjectM.UI.Options_Control_Checkbox options_Control_Checkbox7 = ProjectM.UI.OptionsHelper.AddToggle()
		        ProjectM.VivoxClientSystem _Instance = ProjectM.VivoxClientSystem._Instance
		        System.Collections.Generic.List`1<System.Tuple`2<System.String,System.String>> _VoipInputDrivers = this._VoipInputDrivers
		        System.Int64 local117 = 1

		        System.Int32 devices = _Instance.GetDevices(_VoipInputDrivers, local117) //(List`1 options, Boolean Input)
		        System.Collections.Generic.List`1<System.Tuple`2<System.String,System.String>> _VoipInputDrivers2 = this._VoipInputDrivers

		        if ( <= local27)
                    goto INSN_182ABDF75
                endif
		        System.Collections.Generic.List`1<System.String> _VoipInputDriverDropdownOptions = this._VoipInputDriverDropdownOptions

		        System.Collections.Generic.List`1<System.String> voipDropdownOptions = this.GetVoipDropdownOptions(_VoipInputDrivers2, _VoipInputDriverDropdownOptions) //(List`1 tuples, List`1 options)
		        UnityEngine.Events.UnityAction`1<System.Int32> unityAction15 = new UnityEngine.Events.UnityAction`1<System.Int32>()

		        unityAction15..ctor(this, {'<Start>b__42_20' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		        ProjectM.UI.Options_Control_Dropdown options_Control_Dropdown = this.AddDropDown()

		        INSN_182ABDF75:
		        ProjectM.VivoxClientSystem _Instance2 = ProjectM.VivoxClientSystem._Instance
		        System.Collections.Generic.List`1<System.Tuple`2<System.String,System.String>> _VoipOutputDrivers = this._VoipOutputDrivers
		        ulong local129 = 0

		        System.Int32 devices2 = _Instance2.GetDevices(_VoipOutputDrivers, local129) //(List`1 options, Boolean Input)
		        System.Collections.Generic.List`1<System.Tuple`2<System.String,System.String>> _VoipOutputDrivers2 = this._VoipOutputDrivers
		        devices = devices2

		        if ( <= local27)
                    goto INSN_182ABE06B
                endif
		        System.Collections.Generic.List`1<System.String> _VoipOutputDriverDropdownOptions = this._VoipOutputDriverDropdownOptions

		        System.Collections.Generic.List`1<System.String> voipDropdownOptions2 = this.GetVoipDropdownOptions(_VoipOutputDrivers2, _VoipOutputDriverDropdownOptions) //(List`1 tuples, List`1 options)
		        UnityEngine.Events.UnityAction`1<System.Int32> unityAction16 = new UnityEngine.Events.UnityAction`1<System.Int32>()

		        unityAction16..ctor(this, {'<Start>b__42_21' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		        ProjectM.UI.Options_Control_Dropdown options_Control_Dropdown2 = this.AddDropDown()

		        INSN_182ABE06B:
		        UnityEngine.RectTransform contentNode12 = this.ContentNode

		        ProjectM.UI.OptionsCategoryHeader optionsCategoryHeader4 = ProjectM.UI.OptionsHelper.AddHeader()

		        System.Int32 index = this.GetIndex()
		        System.Collections.Generic.List`1<System.String> _DriverDropdownOptions = this._DriverDropdownOptions
		        System.Collections.Generic.List`1<System.Tuple`2<System.Guid,System.String>> _Drivers = this._Drivers
		        devices = index

		        System.Collections.Generic.List`1<System.String> dropdownOptions = this.GetDropdownOptions(_Drivers, _DriverDropdownOptions) //(List`1 tuples, List`1 options)
		        UnityEngine.Events.UnityAction`1<System.Int32> unityAction17 = new UnityEngine.Events.UnityAction`1<System.Int32>()

		        unityAction17..ctor(this, {'<AddSoundDriverDropDown>b__48_0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		        UnityEngine.RectTransform contentNode13 = this.ContentNode
		        ProjectM.UI.Options_Control_Dropdown dropdownPrefab = this.DropdownPrefab

		        ProjectM.UI.Options_Control_Dropdown options_Control_Dropdown3 = StunShared.UI.UIHelper.InstantiatePrefabUnderAnchor<ProjectM.UI.Options_Control_Dropdown>(dropdownPrefab, contentNode13) //(T prefab, RectTransform anchor)

		        options_Control_Dropdown3.Initialize()
		        this._DriverDropdown = options_Control_Dropdown3
		    endif
            
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.OptionsPanel_Sound
	System.Void SetMono(System.Boolean v)



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.OptionsPanel_Sound
	System.Void UpdateDriverList()
		System.Collections.Generic.List`1<System.Tuple`2<System.Guid,System.String>> _DriversTmp = this._DriversTmp
		ulong local2 = 0
		ulong local3 = 0

		_DriversTmp.Clear()

		FMOD.RESULT numDrivers = .getNumDrivers(local2) //(Int32& numdrivers)

		if (numDrivers == 0)

		    FMOD.RESULT driver = .getDriver(local2) //(Int32& driver)

		    if ( > local2)

		        FMOD.RESULT driverInfo = .getDriverInfo()

		        if (driverInfo == 0)
		            System.Tuple`2<System.Guid,System.String> tuple = new System.Tuple`2<System.Guid,System.String>()

		            tuple..ctor(local3, local2) //(T1 item1, T2 item2)

		            _DriversTmp.Add(tuple) //(T item)
		        endif
                
		        local2 += 1
		    endif
            
		    System.Collections.Generic.List`1<System.Tuple`2<System.Guid,System.String>> _DriversTmp2 = this._DriversTmp
		    System.Guid empty = System.Guid.Empty

		    System.String string = .ToString()
		    System.Tuple`2<System.Guid,System.String> tuple2 = new System.Tuple`2<System.Guid,System.String>()

		    tuple2..ctor(empty, string) //(T1 item1, T2 item2)
		    ulong local19 = 0

		    _DriversTmp2.Insert(local19, tuple2) //(Int32 index, T item)
		    System.Collections.Generic.List`1<System.Tuple`2<System.Guid,System.String>> _Drivers = this._Drivers
		    System.Collections.Generic.List`1<System.Tuple`2<System.Guid,System.String>> _DriversTmp3 = this._DriversTmp

		    System.Boolean boolean = this.HasDriversChanged(_DriversTmp3, _Drivers) //(List`1 newDrivers, List`1 prevDrivers)

		    if (boolean == False)
                goto INSN_182ABEF6B
            endif

		    UnityEngine.Debug.Log("Sound Drivers Changed!") //(Object message)
		    System.Collections.Generic.List`1<System.Tuple`2<System.Guid,System.String>> _Drivers2 = this._Drivers

		    _Drivers2.Clear()
		    System.Collections.Generic.List`1<System.Tuple`2<System.Guid,System.String>> _Drivers3 = this._Drivers
		    System.Collections.Generic.List`1<System.Tuple`2<System.Guid,System.String>> _DriversTmp4 = this._DriversTmp

		    _Drivers3.AddRange(_DriversTmp4) //(IEnumerable`1 collection)
		    ProjectM.UI.Options_Control_Dropdown _DriverDropdown = this._DriverDropdown
		    ulong local30 = 0

		    System.Boolean boolean2 = UnityEngine.Object.op_Inequality(_DriverDropdown, local30) //(Object x, Object y)

		    if (boolean2 == False)
                goto INSN_182ABEF6B
            endif

		    System.Int32 index = this.GetIndex()
		    System.Collections.Generic.List`1<System.String> _DriverDropdownOptions = this._DriverDropdownOptions
		    System.Collections.Generic.List`1<System.Tuple`2<System.Guid,System.String>> _Drivers4 = this._Drivers
		    ProjectM.UI.Options_Control_Dropdown _DriverDropdown2 = this._DriverDropdown

		    System.Collections.Generic.List`1<System.String> dropdownOptions = this.GetDropdownOptions(_Drivers4, _DriverDropdownOptions) //(List`1 tuples, List`1 options)

		    _DriverDropdown2.SetOptions(dropdownOptions, index) //(List`1 options, Int32 initialValue)

		    INSN_182ABEF6B:
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.OptionsPanel_Sound
	System.Boolean HasDriversChanged(System.Collections.Generic.List`1<System.Tuple`2<System.Guid,System.String>> newDrivers, System.Collections.Generic.List`1<System.Tuple`2<System.Guid,System.String>> prevDrivers)
		. = 18446744073709551614
		ulong local3 = 0
		ulong local4 = 0

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean != False)

		    System.Boolean boolean2 = prevDrivers.Contains(local3) //(T item)

		    if (boolean2 == False)
		        local4 += 1
		    else
		        local4 += 1
		    endif
            

		    .Dispose()

		    if (constant20 != 0)
                goto INSN_182ABCD42
            endif

		    if (local4 == 0)
                goto INSN_182ABCC4E
            endif
		    System.Int32 -1 = 4294967295

		    if (constant22 == 112)
                goto INSN_182ABCD19
            endif

		    INSN_182ABCC4E:

		    System.Collections.Generic.List`1/Enumerator<T> enumerator2 = .GetEnumerator()

		    System.Boolean boolean3 = .MoveNext()

		    if (boolean3 == False)
                goto INSN_182ABCCD2
            endif

		    System.Boolean boolean4 = .Contains(local3) //(T item)

		    if (boolean4 != False)
                goto INSN_182ABCC80
            endif
		    local12 += 1

		    INSN_182ABCCD2:
		    local12 += 1

		    .Dispose()

		    if (constant38 != 0)
                goto INSN_182ABCD53
            endif

		    if (local12 == 0)
                goto INSN_182ABCD32
            endif
		    System.Int32 local20 = local12 - 1

		    if ( != 112)
                goto INSN_182ABCD32
            endif

		    INSN_182ABCD19:
		    return local17

		    INSN_182ABCD32:
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()

		    INSN_182ABCD42:
		    throw new System.NullReferenceException()

		    INSN_182ABCD53:



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.OptionsPanel_Sound
	System.Void OnDisable()
		ProjectM.ClientSettings _ClientSettings = this._ClientSettings

		if (_ClientSettings != 0)
		    ulong local2 = 0
		    System.String localPath = ProjectM.ClientSettings.LocalPath

		    _ClientSettings.SaveToPath(localPath, True, local2) //(String path, Boolean removeDefaultValues, Boolean saveWholeFile)
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.OptionsPanel_Sound
	System.Void Update()
		ulong local1 = 0

		System.Int32 frameCount = UnityEngine.Time.frameCount
		System.UInt64 local4 = (System.UInt64) frameCount / 10
		local4 += local4
		local1 += local1

		if (frameCount == local1)

		    this.UpdateDriverList()
		    return
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.OptionsPanel_Sound
	ProjectM.UI.Options_Control_Dropdown AddSoundDriverDropDown(StunLocalization.LocalizationKey textKey)

		System.Int32 index = this.GetIndex()
		System.Collections.Generic.List`1<System.String> _DriverDropdownOptions = this._DriverDropdownOptions
		System.Collections.Generic.List`1<System.Tuple`2<System.Guid,System.String>> _Drivers = this._Drivers

		System.Collections.Generic.List`1<System.String> dropdownOptions = this.GetDropdownOptions(_Drivers, _DriverDropdownOptions) //(List`1 tuples, List`1 options)
		UnityEngine.Events.UnityAction`1<System.Int32> unityAction = new UnityEngine.Events.UnityAction`1<System.Int32>()

		unityAction..ctor(this, {'<AddSoundDriverDropDown>b__48_0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		UnityEngine.RectTransform contentNode = this.ContentNode
		ProjectM.UI.Options_Control_Dropdown dropdownPrefab = this.DropdownPrefab

		ProjectM.UI.Options_Control_Dropdown options_Control_Dropdown = StunShared.UI.UIHelper.InstantiatePrefabUnderAnchor<ProjectM.UI.Options_Control_Dropdown>(dropdownPrefab, contentNode) //(T prefab, RectTransform anchor)

		options_Control_Dropdown.Initialize()
		return options_Control_Dropdown
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.OptionsPanel_Sound
	System.Collections.Generic.List`1<System.String> GetDropdownOptions(System.Collections.Generic.List`1<System.Tuple`2<System.Guid,System.String>> tuples, System.Collections.Generic.List`1<System.String> options)
		. = 18446744073709551614
		ulong local3 = 0

		if (options == 0)
		    System.Collections.Generic.List`1<System.String> list = new System.Collections.Generic.List`1<System.String>()

		    list..ctor()
		else

		    options.Clear()
		endif
        
		System.Collections.Generic.List`1<System.Tuple`2<System.Guid,System.String>> _Drivers = this._Drivers

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean == False)
            goto INSN_182ABC53A
        endif
		  = local3.

		options.Add()

		INSN_182ABC53A:

		.Dispose()

		if (local10 != 0)
            goto INSN_182ABC591
        endif
		return constant26
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_182ABC591:



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.OptionsPanel_Sound
	System.Collections.Generic.List`1<System.String> GetVoipDropdownOptions(System.Collections.Generic.List`1<System.Tuple`2<System.String,System.String>> tuples, System.Collections.Generic.List`1<System.String> options)
		. = 18446744073709551614
		ulong local3 = 0

		if (options == 0)
		    System.Collections.Generic.List`1<System.String> list = new System.Collections.Generic.List`1<System.String>()

		    list..ctor()
		else

		    options.Clear()
		endif
        

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean == False)
            goto INSN_182ABCA69
        endif
		  = local3.

		options.Add()

		INSN_182ABCA69:

		.Dispose()

		if (local9 != 0)
            goto INSN_182ABCAC0
        endif
		return constant26
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_182ABCAC0:



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.OptionsPanel_Sound
	ProjectM.UI.Options_Control_Dropdown AddDropDown(StunLocalization.LocalizationKey textKey, System.Collections.Generic.List`1<System.String> options, System.Int32 selectedIndex, UnityEngine.Events.UnityAction`1<System.Int32> onValueChanged)
		UnityEngine.RectTransform contentNode = this.ContentNode
		ProjectM.UI.Options_Control_Dropdown dropdownPrefab = this.DropdownPrefab

		ProjectM.UI.Options_Control_Dropdown options_Control_Dropdown = StunShared.UI.UIHelper.InstantiatePrefabUnderAnchor<ProjectM.UI.Options_Control_Dropdown>(dropdownPrefab, contentNode) //(T prefab, RectTransform anchor)

		options_Control_Dropdown.Initialize()
		return options_Control_Dropdown
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.OptionsPanel_Sound
	System.Int32 GetIndex()
		ulong local1 = 0
		System.Int32 -1 = 4294967295
		ulong local2 = 0
		ulong local3 = 0
		ulong local4 = 0

		FMOD.RESULT driver = .getDriver(local4) //(Int32& driver)

		if (driver == 0)

		    FMOD.RESULT driverInfo = .getDriverInfo()

		    if (driverInfo == 0)
		        System.Collections.Generic.List`1<System.Tuple`2<System.Guid,System.String>> _Drivers = this._Drivers
		        System.Int64 local10 = 32

		        while (local2 < )
		            ulong local11 = 0

		            System.ThrowHelper.ThrowArgumentOutOfRangeException()
		            T[] _items = _Drivers._items
		             local13 = _items[local10]
		              = .

		            System.Boolean boolean = System.Guid.op_Equality()

		            if (boolean == False)
		                System.Collections.Generic.List`1<System.Tuple`2<System.Guid,System.String>> _Drivers2 = this._Drivers
		                local2 += 1
		                local10 += 8
		            endwhile
                    
		            goto INSN_182ABC7B8
                    
		        endif
                
		        ProjectM.SoundSettings _Settings = this._Settings
		        System.String driver2 = _Settings.Driver
		        System.Guid empty = System.Guid.Empty

		        System.String string = .ToString()

		        if (-1 != 1)
                    goto INSN_182ABC83E
                endif

		        System.Boolean isNullOrEmpty = System.String.IsNullOrEmpty(driver2) //(String value)

		        if (isNullOrEmpty != False)
                    goto INSN_182ABC855
                endif

		        System.Boolean boolean2 = System.String.Equals(driver2, string) //(String a, String b)

		        if (boolean2 == False)
                    goto INSN_182ABC843
                endif

		        INSN_182ABC83E:

		        INSN_182ABC843:
		        System.Collections.Generic.List`1<System.Tuple`2<System.Guid,System.String>> _Drivers3 = this._Drivers

		        INSN_182ABC855:
		        return local2
		        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.OptionsPanel_Sound
	System.Boolean TryGetAvailableDrivers(System.Collections.Generic.List`1<System.Tuple`2<System.Guid,System.String>> drivers)
		ulong local2 = 0
		ulong local3 = 0

		drivers.Clear()

		FMOD.RESULT numDrivers = .getNumDrivers(local2) //(Int32& numdrivers)

		if (numDrivers == 0)

		    FMOD.RESULT driver = .getDriver(local2) //(Int32& driver)

		    if ( > local2)

		        FMOD.RESULT driverInfo = .getDriverInfo()

		        if (driverInfo == 0)
		            System.Tuple`2<System.Guid,System.String> tuple = new System.Tuple`2<System.Guid,System.String>()

		            tuple..ctor(local3, local2) //(T1 item1, T2 item2)

		            drivers.Add(tuple) //(T item)
		        endif
                
		        local2 += 1
		    endif
            
		    System.Boolean local15 =  > local2
		    return local15
		endif
        
		ulong local16 = 0
		return local16
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.OptionsPanel_Sound
	System.Boolean GetCurrentDriver(System.Int32& index, System.Guid& guid, System.String& name)
		ulong local4 = 0
		ulong local5 = 0
		System.Guid empty = System.Guid.Empty
		guid._a = empty
		name. = local4

		FMOD.RESULT driver = .getDriver(local4) //(Int32& driver)

		if (driver == 0)

		    FMOD.RESULT driverInfo = .getDriverInfo()

		    if (driverInfo == 0)
		        index.m_value = local4
		        guid._a = local5
		        name. = local4
		        return True
		    endif
            
		    ulong local15 = 0
		    return local15



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.OptionsPanel_Sound
	System.Void AddHeader(StunLocalization.LocalizationKey textKey)
		UnityEngine.RectTransform contentNode = this.ContentNode

		ProjectM.UI.OptionsCategoryHeader optionsCategoryHeader = ProjectM.UI.OptionsHelper.AddHeader()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.OptionsPanel_Sound
	System.Void AddToggle(StunLocalization.LocalizationKey textKey, System.Func`1<System.Boolean> initValueFunc, UnityEngine.Events.UnityAction`1<System.Boolean> onValueChange)
		UnityEngine.RectTransform contentNode = this.ContentNode

		ProjectM.UI.Options_Control_Checkbox options_Control_Checkbox = ProjectM.UI.OptionsHelper.AddToggle()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.OptionsPanel_Sound
	System.Void AddBusVolumeSlider(StunLocalization.LocalizationKey textKey, StunLocalization.LocalizationKey valueKey, System.Guid busGuid, UnityEngine.Events.UnityAction`1<System.Single> applySetting)
		ProjectM.UI.OptionsPanel_Sound/<>c__DisplayClass57_0 enumeratorInstance = new ProjectM.UI.OptionsPanel_Sound/<>c__DisplayClass57_0()

		enumeratorInstance..ctor()
		enumeratorInstance.<>4__this = this
		enumeratorInstance.applySetting = 0
		enumeratorInstance.busGuid = constant16
		System.Func`1<System.Single> func = new System.Func`1<System.Single>()

		func..ctor(enumeratorInstance, {'<AddBusVolumeSlider>b__0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		UnityEngine.Events.UnityAction`1<System.Single> unityAction = new UnityEngine.Events.UnityAction`1<System.Single>()

		unityAction..ctor(enumeratorInstance, {'<AddBusVolumeSlider>b__1' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		System.Func`2<System.Single,System.Single> func2 = new System.Func`2<System.Single,System.Single>()

		func2..ctor(this, {'VolumeDisplayValueTransform' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		System.Single single = func.Invoke()
		UnityEngine.RectTransform contentNode = this.ContentNode
		ProjectM.UI.Options_Control_Slider sliderPrefab = this.SliderPrefab

		ProjectM.UI.Options_Control_Slider options_Control_Slider = StunShared.UI.UIHelper.InstantiatePrefabUnderAnchor<ProjectM.UI.Options_Control_Slider>(sliderPrefab, contentNode) //(T prefab, RectTransform anchor)

		options_Control_Slider.Initialize()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.OptionsPanel_Sound
	System.Void AddVcaVolumeSlider(StunLocalization.LocalizationKey textKey, StunLocalization.LocalizationKey valueKey, System.Guid vcaGuid, UnityEngine.Events.UnityAction`1<System.Single> applySetting)
		ProjectM.UI.OptionsPanel_Sound/<>c__DisplayClass58_0 enumeratorInstance = new ProjectM.UI.OptionsPanel_Sound/<>c__DisplayClass58_0()

		enumeratorInstance..ctor()
		enumeratorInstance.<>4__this = this
		enumeratorInstance.applySetting = 0
		enumeratorInstance.vcaGuid = constant16
		System.Func`1<System.Single> func = new System.Func`1<System.Single>()

		func..ctor(enumeratorInstance, {'<AddVcaVolumeSlider>b__0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		UnityEngine.Events.UnityAction`1<System.Single> unityAction = new UnityEngine.Events.UnityAction`1<System.Single>()

		unityAction..ctor(enumeratorInstance, {'<AddVcaVolumeSlider>b__1' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		System.Func`2<System.Single,System.Single> func2 = new System.Func`2<System.Single,System.Single>()

		func2..ctor(this, {'VolumeDisplayValueTransform' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		System.Single single = func.Invoke()
		UnityEngine.RectTransform contentNode = this.ContentNode
		ProjectM.UI.Options_Control_Slider sliderPrefab = this.SliderPrefab

		ProjectM.UI.Options_Control_Slider options_Control_Slider = StunShared.UI.UIHelper.InstantiatePrefabUnderAnchor<ProjectM.UI.Options_Control_Slider>(sliderPrefab, contentNode) //(T prefab, RectTransform anchor)

		options_Control_Slider.Initialize()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.OptionsPanel_Sound
	System.Void AddSlider(StunLocalization.LocalizationKey textKey, StunLocalization.LocalizationKey valueKey, System.Single minValue, System.Single maxValue, System.Func`1<System.Single> initValueFunc, UnityEngine.Events.UnityAction`1<System.Single> onValueChange, System.Func`2<System.Single,System.Single> displayValueTransformer)

		System.Single single = .Invoke()
		UnityEngine.RectTransform contentNode = this.ContentNode
		ProjectM.UI.Options_Control_Slider sliderPrefab = this.SliderPrefab

		ProjectM.UI.Options_Control_Slider options_Control_Slider = StunShared.UI.UIHelper.InstantiatePrefabUnderAnchor<ProjectM.UI.Options_Control_Slider>(sliderPrefab, contentNode) //(T prefab, RectTransform anchor)

		options_Control_Slider.Initialize()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.OptionsPanel_Sound
	System.Void AddSlider(StunLocalization.LocalizationKey textKey, StunLocalization.LocalizationKey valueKey, System.Single minValue, System.Single maxValue, System.Single initValue, UnityEngine.Events.UnityAction`1<System.Single> onValueChange, System.Func`2<System.Single,System.Single> displayValueTransformer)
		UnityEngine.RectTransform contentNode = this.ContentNode
		ProjectM.UI.Options_Control_Slider sliderPrefab = this.SliderPrefab

		ProjectM.UI.Options_Control_Slider options_Control_Slider = StunShared.UI.UIHelper.InstantiatePrefabUnderAnchor<ProjectM.UI.Options_Control_Slider>(sliderPrefab, contentNode) //(T prefab, RectTransform anchor)

		options_Control_Slider.Initialize()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.OptionsPanel_Sound
	System.Single VolumeDisplayValueTransform(System.Single volume)
		System.Single local2 = volume * 100
		return 



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.OptionsPanel_Sound
	System.Single GetBusVolume(System.Guid busGuid)

		FMOD.RESULT busByID = .getBusByID()

		if (busByID == 0)

		    FMOD.RESULT volume = .getVolume()

		    if (volume == 0)
		        return local4
		    endif
            
		    ulong local9 = 0
		    return local9



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.OptionsPanel_Sound
	System.Void SetBusVolume(System.Guid busGuid, System.Single newValue)

		FMOD.RESULT busByID = .getBusByID()

		if (busByID == 0)

		    FMOD.RESULT rESULT = .setVolume(newValue) //(Single volume)
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.OptionsPanel_Sound
	System.Boolean GetBusMute(System.Guid busGuid)

		FMOD.RESULT busByID = .getBusByID()

		if (busByID == 0)

		    FMOD.RESULT mute = .getMute()

		    if (mute == 0)
		        return local4
		    endif
            
		    ulong local9 = 0
		    return local9



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.OptionsPanel_Sound
	System.Void SetBusMute(System.Guid busGuid, System.Boolean mute)

		FMOD.RESULT busByID = .getBusByID()

		if (busByID == 0)

		    FMOD.RESULT rESULT = .setMute(mute) //(Boolean mute)

		    if (rESULT != 0)

		        System.String string = rESULT.ToString()
		        local11 = rESULT

		        System.String string2 = System.String.Concat("Error setting Mute State: ", string) //(String str0, String str1)

		        UnityEngine.Debug.LogWarning(string2) //(Object message)
		    endif
            
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.OptionsPanel_Sound
	System.Single GetVcaVolume(System.Guid vcaGuid)

		FMOD.RESULT vCAByID = .getVCAByID()

		if (vCAByID == 0)

		    FMOD.RESULT volume = .getVolume()

		    if (volume == 0)
		        return local4
		    endif
            
		    ulong local9 = 0
		    return local9



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.OptionsPanel_Sound
	System.Void SetVcaVolume(System.Guid vcaGuid, System.Single newValue)

		FMOD.RESULT vCAByID = .getVCAByID()

		if (vCAByID == 0)

		    FMOD.RESULT rESULT = .setVolume(newValue) //(Single volume)
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.OptionsPanel_Sound
	System.Void SetVoiceVolume(System.Single newValue)
		ProjectM.SoundSettings _Settings = this._Settings
		_Settings.VOIPVolume = newValue
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.OptionsPanel_Sound
	System.Void LogAllBanksAndBuses()
		System.Text.StringBuilder stringBuilder = new System.Text.StringBuilder()
		ulong local3 = 0

		stringBuilder..ctor()

		FMOD.RESULT bankList = .getBankList(local3) //(Bank[]& array)

		if (bankList == 0)
		    ulong local6 = 0
		    ulong local7 = 0

		    if (local7 < bankList)

		        FMOD.RESULT path = local7.getPath(local3) //(String& path)

		        if (path == 0)

		            System.String string = System.String.Concat("BANK: ", local3) //(String str0, String str1)

		            System.Text.StringBuilder stringBuilder2 = stringBuilder.AppendLine(string) //(String value)

		            FMOD.RESULT busList = stringBuilder.getBusList()

		            if (busList == 0)
		                ulong local16 = 0

		                if (local16 < busList)
		                    ulong local17 = 0

		                    FMOD.RESULT path2 = stringBuilder.getPath(string) //(String& path)

		                    if (path2 == 0)

		                        FMOD.RESULT rESULT = .lookupID(string, local17) //(String path, Guid& id)

		                        System.String string2 = System.String.Format("    BUS: {0}, GUID: {1}", string, rESULT) //(String format, Object arg0, Object arg1)

		                        System.Text.StringBuilder stringBuilder3 = stringBuilder.AppendLine(string2) //(String value)
		                    endif
                            
		                    local16 += 1
		                endwhile
                        
		                goto INSN_182ABD00F
                        
		                local6 += 1
		            endif
                    

		            System.String string3 = stringBuilder.ToString()

		            UnityEngine.Debug.Log(string3) //(Object message)
		            return

		            INSN_182ABD00F:
		            throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.OptionsPanel_Sound
	System.Void .ctor()
		System.Collections.Generic.List`1<System.Tuple`2<System.Guid,System.String>> list = new System.Collections.Generic.List`1<System.Tuple`2<System.Guid,System.String>>()

		list..ctor()
		this._Drivers = list
		System.Collections.Generic.List`1<System.Tuple`2<System.Guid,System.String>> list2 = new System.Collections.Generic.List`1<System.Tuple`2<System.Guid,System.String>>()

		list2..ctor()
		this._DriversTmp = list2
		System.Collections.Generic.List`1<System.Tuple`2<System.String,System.String>> list3 = new System.Collections.Generic.List`1<System.Tuple`2<System.String,System.String>>()

		list3..ctor()
		this._VoipInputDrivers = list3
		System.Collections.Generic.List`1<System.Tuple`2<System.String,System.String>> list4 = new System.Collections.Generic.List`1<System.Tuple`2<System.String,System.String>>()

		list4..ctor()
		this._VoipOutputDrivers = list4
		System.Collections.Generic.List`1<System.String> list5 = new System.Collections.Generic.List`1<System.String>()

		list5..ctor()
		this._DriverDropdownOptions = list5
		System.Collections.Generic.List`1<System.String> list6 = new System.Collections.Generic.List`1<System.String>()

		list6..ctor()
		this._VoipInputDriverDropdownOptions = list6
		System.Collections.Generic.List`1<System.String> list7 = new System.Collections.Generic.List`1<System.String>()

		list7..ctor()
		this._VoipOutputDriverDropdownOptions = list7

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.OptionsPanel_Sound
	System.Boolean <Start>b__42_0()
		System.Guid masterBusGuid = ProjectM.Audio.FmodHelper.MasterBusGuid

		FMOD.RESULT busByID = .getBusByID()

		if (busByID == 0)

		    FMOD.RESULT mute = .getMute()

		    if (mute == 0)
		        return local3
		    endif
            
		    ulong local8 = 0
		    return local8



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.OptionsPanel_Sound
	System.Void <Start>b__42_1(System.Boolean v)
		System.Guid masterBusGuid = ProjectM.Audio.FmodHelper.MasterBusGuid

		this.SetBusMute(masterBusGuid, v) //(Guid busGuid, Boolean mute)
		ProjectM.SoundSettings _Settings = this._Settings
		_Settings.DisableAllSounds = v
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.OptionsPanel_Sound
	System.Boolean <Start>b__42_2()
		System.Guid musicBusGuid = ProjectM.Audio.FmodHelper.MusicBusGuid

		FMOD.RESULT busByID = .getBusByID()

		if (busByID == 0)

		    FMOD.RESULT mute = .getMute()

		    if (mute == 0)
		        return local3
		    endif
            
		    ulong local8 = 0
		    return local8



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.OptionsPanel_Sound
	System.Void <Start>b__42_3(System.Boolean v)
		System.Guid musicBusGuid = ProjectM.Audio.FmodHelper.MusicBusGuid

		this.SetBusMute(musicBusGuid, v) //(Guid busGuid, Boolean mute)
		ProjectM.SoundSettings _Settings = this._Settings
		_Settings.DisableMusic = v
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.OptionsPanel_Sound
	System.Boolean <Start>b__42_4()
		ProjectM.SoundSettings _Settings = this._Settings
		System.Boolean monoSound = _Settings.MonoSound
		return monoSound
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.OptionsPanel_Sound
	System.Void <Start>b__42_5(System.Boolean v)
		ProjectM.SoundSettings _Settings = this._Settings
		_Settings.MonoSound = v
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.OptionsPanel_Sound
	System.Boolean <Start>b__42_6()
		ProjectM.SoundSettings _Settings = this._Settings
		System.Boolean soundInBackground = _Settings.SoundInBackground
		return soundInBackground
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.OptionsPanel_Sound
	System.Void <Start>b__42_7(System.Boolean v)
		ProjectM.SoundSettings _Settings = this._Settings
		_Settings.SoundInBackground = v
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.OptionsPanel_Sound
	System.Void <Start>b__42_8(System.Single v)
		ProjectM.SoundSettings _Settings = this._Settings
		_Settings.MasterVolume = v
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.OptionsPanel_Sound
	System.Void <Start>b__42_9(System.Single v)
		ProjectM.SoundSettings _Settings = this._Settings
		_Settings.MusicVolume = v
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.OptionsPanel_Sound
	System.Void <Start>b__42_10(System.Single v)
		ProjectM.SoundSettings _Settings = this._Settings
		_Settings.SoundEffectsVolume = v
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.OptionsPanel_Sound
	System.Void <Start>b__42_11(System.Single v)
		ProjectM.SoundSettings _Settings = this._Settings
		_Settings.AmbienceVolume = v
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.OptionsPanel_Sound
	System.Void <Start>b__42_12(System.Single v)
		ProjectM.SoundSettings _Settings = this._Settings
		_Settings.VoiceOverVolume = v
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.OptionsPanel_Sound
	System.Void <Start>b__42_13(System.Single v)
		ProjectM.SoundSettings _Settings = this._Settings
		_Settings.UIVolume = v
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.OptionsPanel_Sound
	System.Boolean <Start>b__42_14()
		ProjectM.SoundSettings _Settings = this._Settings
		System.Boolean vOIPAutojoin = _Settings.VOIPAutojoin
		return vOIPAutojoin
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.OptionsPanel_Sound
	System.Void <Start>b__42_15(System.Boolean v)
		ProjectM.SoundSettings _Settings = this._Settings
		_Settings.VOIPAutojoin = v
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.OptionsPanel_Sound
	System.Boolean <Start>b__42_18()
		ProjectM.SoundSettings _Settings = this._Settings
		System.Boolean usePushToTalk = _Settings.UsePushToTalk
		return usePushToTalk
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.OptionsPanel_Sound
	System.Void <Start>b__42_19(System.Boolean v)
		ProjectM.SoundSettings _Settings = this._Settings
		_Settings.UsePushToTalk = v
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.OptionsPanel_Sound
	System.Void <Start>b__42_20(System.Int32 newIndex)
		System.Collections.Generic.List`1<System.Tuple`2<System.String,System.String>> _VoipInputDrivers = this._VoipInputDrivers
		ProjectM.VivoxClientSystem _Instance = ProjectM.VivoxClientSystem._Instance
		ulong local4 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()
		T[] _items = _VoipInputDrivers._items
		T t = _items[newIndex]
		  = .

		_Instance.SetDevice()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.OptionsPanel_Sound
	System.Void <Start>b__42_21(System.Int32 newIndex)
		System.Collections.Generic.List`1<System.Tuple`2<System.String,System.String>> _VoipOutputDrivers = this._VoipOutputDrivers
		ProjectM.VivoxClientSystem _Instance = ProjectM.VivoxClientSystem._Instance
		ulong local4 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()
		T[] _items = _VoipOutputDrivers._items
		T t = _items[newIndex]
		  = .

		_Instance.SetDevice()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.OptionsPanel_Sound
	System.Void <AddSoundDriverDropDown>b__48_0(System.Int32 newIndex)
		System.Collections.Generic.List`1<System.Tuple`2<System.Guid,System.String>> _Drivers = this._Drivers
		ulong local3 = 0
		ProjectM.Audio.StudioManagerSystem _StudioManagerSystem = this._StudioManagerSystem
		ulong local5 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()
		T[] _items = _Drivers._items
		 local7 = _items[]
		  = .

		System.Boolean boolean = _StudioManagerSystem.SetDriver()
		System.Collections.Generic.List`1<System.Tuple`2<System.Guid,System.String>> _Drivers2 = this._Drivers
		ProjectM.SoundSettings _Settings = this._Settings
		ulong local12 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()
		T[] _items2 = _Drivers2._items
		 local14 = _items2[]
		  = .

		System.String string = .ToString()
		_Settings.Driver = string
		ulong local17 = 0

		ProjectM.ClientSettings clientSettings = ProjectM.SettingsManager.ClientSettings
		ulong local19 = 0
		System.String localPath = ProjectM.ClientSettings.LocalPath

		clientSettings.SaveToPath(localPath, True, local19) //(String path, Boolean removeDefaultValues, Boolean saveWholeFile)
		return
		throw new System.NullReferenceException()


