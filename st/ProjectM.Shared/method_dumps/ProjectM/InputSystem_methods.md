Type: InputSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.InputSystem
	ProjectM.ControllerType get_ControllerType()
		ProjectM.ControllerType ControllerType = this.<ControllerType>k__BackingField
		return ControllerType



	Generated Pseudocode:

	Declaring Type: ProjectM.InputSystem
	System.Void set_ControllerType(ProjectM.ControllerType value)
		this.<ControllerType>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.InputSystem
	System.Void BumpVersion()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.InputSystem
	System.Void GetInputFlagFromAnalogInputMap(ProjectM.AnalogInput analogInputType, System.Boolean positive, System.String& inputText, UnityEngine.Sprite& inputIcon, System.Boolean primary)
		. = 18446744073709551614
		System.Int32 88 = 88
		ulong local7 = 0
		ulong local8 = 0
		Unity.Profiling.ProfilerMarker _GetInputFlagFromAnalogInputMapMarker = ProjectM.InputSystem._GetInputFlagFromAnalogInputMapMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()
		System.String empty = System.String.Empty
		inputText. = empty
		ControlsVisualMapping _ControlsVisualMapping = this._ControlsVisualMapping
		ulong local15 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(_ControlsVisualMapping, local15) //(Object x, Object y)

		if (boolean != False)

		    ControlsVisualMapping controlsVisualMapping = UnityEngine.Resources.Load<ControlsVisualMapping>("ControlsVisualsMapping") //(String path)
		    this._ControlsVisualMapping = controlsVisualMapping
		endif
        
		ControlsVisualMapping _ControlsVisualMapping2 = this._ControlsVisualMapping
		ulong local20 = 0

		System.Boolean boolean2 = UnityEngine.Object.op_Inequality(_ControlsVisualMapping2, local20) //(Object x, Object y)

		if (boolean2 == False)
            goto INSN_1818A6D80
        endif
		ProjectM.InputSettings mergedInputSettings = this.MergedInputSettings
		System.Collections.Generic.List`1<ProjectM.AnalogInputMapping> analogInputMappings = mergedInputSettings.AnalogInputMappings

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()
		T current = enumerator.current
		  = enumerator.
		  = enumerator.
		  = enumerator.

		System.Boolean boolean3 = .MoveNext()

		if (boolean3 == False)
            goto INSN_1818A6D2D
        endif

		if ( != analogInputType)
            goto INSN_1818A68A0
        endif

		if (current == 1)
            goto INSN_1818A6B90
        endif

		if (current == 2)
            goto INSN_1818A6A32
        endif

		if (current != 3)
            goto INSN_1818A6D2D
        endif
		ulong local30 = 0
		ControlsVisualMapping _ControlsVisualMapping3 = this._ControlsVisualMapping
		ControlsVisualMapping/AnalogMapping[] analogsData = _ControlsVisualMapping3.AnalogsData
		System.Int32 length = analogsData.Length

		if (local30 >= length)
            goto INSN_1818A6A0C
        endif
		System.Int32 1 = 1
		ControlsVisualMapping/AnalogMapping local35 = analogsData[]

		[instruction error - managed method being called is null]

		if (1 != 0)
            goto INSN_1818A6953
        endif
		local30 += 1

		INSN_1818A6953:
		ControlsVisualMapping _ControlsVisualMapping4 = this._ControlsVisualMapping
		ControlsVisualMapping/AnalogMapping[] analogsData2 = _ControlsVisualMapping4.AnalogsData
		ControlsVisualMapping/AnalogMapping local38 = analogsData2[local30]
		ControlsVisualMapping _ControlsVisualMapping5 = this._ControlsVisualMapping
		ControlsVisualMapping/AnalogMapping[] analogsData3 = _ControlsVisualMapping5.AnalogsData
		ControlsVisualMapping/AnalogMapping local41 = analogsData3[local30]

		System.Boolean isEmpty = .IsEmpty

		if (isEmpty != False)
            goto INSN_1818A69F5
        endif

		System.String string = StunLocalization.Localization.Get()
		inputText. = string

		INSN_1818A69F5:
		local8 += 1

		INSN_1818A6A0C:
		inputText. = 0
		local8 += 1

		INSN_1818A6A32:
		ulong local48 = 0
		ControlsVisualMapping _ControlsVisualMapping6 = this._ControlsVisualMapping
		ControlsVisualMapping/ButtonMapping[] buttonsData = _ControlsVisualMapping6.ButtonsData
		System.Int32 length2 = buttonsData.Length

		if (local48 >= length2)
            goto INSN_1818A6B6A
        endif
		System.Int32 1 = 1
		ControlsVisualMapping/ButtonMapping local53 = buttonsData[]

		[instruction error - managed method being called is null]

		if (1 != 0)
            goto INSN_1818A6AB1
        endif
		local48 += 1

		INSN_1818A6AB1:
		ControlsVisualMapping _ControlsVisualMapping7 = this._ControlsVisualMapping
		ControlsVisualMapping/ButtonMapping[] buttonsData2 = _ControlsVisualMapping7.ButtonsData
		ControlsVisualMapping/ButtonMapping local56 = buttonsData2[local48]
		ControlsVisualMapping _ControlsVisualMapping8 = this._ControlsVisualMapping
		ControlsVisualMapping/ButtonMapping[] buttonsData3 = _ControlsVisualMapping8.ButtonsData
		ControlsVisualMapping/ButtonMapping local59 = buttonsData3[local48]

		System.Boolean isEmpty2 = .IsEmpty

		if (isEmpty2 != False)
            goto INSN_1818A6B53
        endif

		System.String string2 = StunLocalization.Localization.Get()
		inputText. = string2

		INSN_1818A6B53:
		local8 += 1

		INSN_1818A6B6A:
		inputText. = 0
		local8 += 1

		INSN_1818A6B90:

		if (positive != False)
            goto INSN_1818A6BB7
        endif

		if ( == positive)
            goto INSN_1818A6BAD
        endif

		INSN_1818A6BAD:

		INSN_1818A6BB7:

		if ( == 0)
            goto INSN_1818A6BCF
        endif

		INSN_1818A6BCF:

		if (constant86 == 0)
            goto INSN_1818A6D17
        endif
		ulong local66 = 0
		ControlsVisualMapping _ControlsVisualMapping9 = this._ControlsVisualMapping
		ControlsVisualMapping/KeycodeMapping[] keysData = _ControlsVisualMapping9.KeysData
		System.Int32 length3 = keysData.Length

		if (local66 >= length3)
            goto INSN_1818A6CE6
        endif
		System.Int32 1 = 1
		local66 += 1
		endwhile
    
		goto INSN_1818A6EC2
    
		ControlsVisualMapping/KeycodeMapping local70 = keysData[local66]
		ControlsVisualMapping _ControlsVisualMapping10 = this._ControlsVisualMapping
		ControlsVisualMapping/KeycodeMapping[] keysData2 = _ControlsVisualMapping10.KeysData
		ControlsVisualMapping/KeycodeMapping local73 = keysData2[local66]

		System.Boolean isEmpty3 = .IsEmpty

		if (isEmpty3 != False)
        goto INSN_1818A6CD2
    endif

		System.String string3 = StunLocalization.Localization.Get()
		inputText. = string3

		INSN_1818A6CD2:
		local8 += 1

		INSN_1818A6CE6:

		System.String keyCodeString = this.GetKeyCodeString()
		inputText. = keyCodeString
		local8 += 1

		INSN_1818A6D17:
		local8 += 1

		INSN_1818A6D2D:
		local8 += 1

		.Dispose()

		if (constant102 != 0)
        goto INSN_1818A6EC8
    endif

		if (local8 == 0)
        goto INSN_1818A6D82
    endif
		System.Int32 -1 = 4294967295

		if ( != 728)
        goto INSN_1818A6D82
    endif

		INSN_1818A6D80:

		INSN_1818A6D82:

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		if (constant109 != 0)
        goto INSN_1818A6EDD
    endif
		return
		throw new System.IndexOutOfRangeException()
		throw new System.IndexOutOfRangeException()
		throw new System.IndexOutOfRangeException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.IndexOutOfRangeException()
		throw new System.IndexOutOfRangeException()
		throw new System.IndexOutOfRangeException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.IndexOutOfRangeException()
		throw new System.IndexOutOfRangeException()
		throw new System.IndexOutOfRangeException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_1818A6EC2:
		throw new System.NullReferenceException()

		INSN_1818A6EC8:
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_1818A6EDD:



	Generated Pseudocode:

	Declaring Type: ProjectM.InputSystem
	System.String GetKeyCodeString(UnityEngine.KeyCode keyCode)
		System.Collections.Generic.Dictionary`2<UnityEngine.KeyCode,System.String> _CachedKeycodeToString = this._CachedKeycodeToString

		System.Boolean boolean = _CachedKeycodeToString.TryGetValue()

		if (boolean == False)

		    System.String string = boolean.ToString()
		    System.Collections.Generic.Dictionary`2<UnityEngine.KeyCode,System.String> _CachedKeycodeToString2 = this._CachedKeycodeToString
		    local7 = boolean
		    throw new System.NullReferenceException()
		    return string
		endif
        
		return local3
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.InputSystem
	System.Void GetKeyInputMap(ProjectM.InputFlag input, System.String& inputText, UnityEngine.Sprite& inputIcon, System.Boolean primary)
		. = 18446744073709551614
		System.Int32 80 = 80
		ulong local6 = 0
		ulong local7 = 0
		Unity.Profiling.ProfilerMarker _GetInputMapProfilerMarker = ProjectM.InputSystem._GetInputMapProfilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()
		System.String empty = System.String.Empty
		inputText. = empty
		inputIcon. = local7
		ControlsVisualMapping _ControlsVisualMapping = this._ControlsVisualMapping
		ulong local14 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(_ControlsVisualMapping, local14) //(Object x, Object y)

		if (boolean != False)

		    ControlsVisualMapping controlsVisualMapping = UnityEngine.Resources.Load<ControlsVisualMapping>("ControlsVisualsMapping") //(String path)
		    this._ControlsVisualMapping = controlsVisualMapping
		endif
        
		ControlsVisualMapping _ControlsVisualMapping2 = this._ControlsVisualMapping
		ulong local19 = 0

		System.Boolean boolean2 = UnityEngine.Object.op_Inequality(_ControlsVisualMapping2, local19) //(Object x, Object y)

		if (boolean2 == False)
            goto INSN_1818A7719
        endif
		ProjectM.InputSettings mergedInputSettings = this.MergedInputSettings
		System.Collections.Generic.List`1<ProjectM.KeyInputMapping> keyInputMappings = mergedInputSettings.KeyInputMappings

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()
		T current = enumerator.current
		  = enumerator.
		  = enumerator.
		  = enumerator.

		System.Boolean boolean3 = .MoveNext()

		if (boolean3 == False)
            goto INSN_1818A76C3
        endif

		if (boolean3 != input)
            goto INSN_1818A7260
        endif

		if ( != 1)
            goto INSN_1818A7427
        endif

		if ( == 0)
            goto INSN_1818A72DD
        endif

		INSN_1818A72DD:

		if (local26 == 0)
            goto INSN_1818A7410
        endif

		System.String keyCodeString = this.GetKeyCodeString()
		inputText. = keyCodeString
		ControlsVisualMapping _ControlsVisualMapping3 = this._ControlsVisualMapping
		ControlsVisualMapping/KeycodeMapping[] keysData = _ControlsVisualMapping3.KeysData
		System.Int32 length = keysData.Length

		if (local7 >= length)
            goto INSN_1818A7427
        endif
		System.Int32 1 = 1
		local7 += 1
		endwhile
    
		goto INSN_1818A77AF
    
		ControlsVisualMapping/KeycodeMapping local34 = keysData[local7]
		ControlsVisualMapping _ControlsVisualMapping4 = this._ControlsVisualMapping
		ControlsVisualMapping/KeycodeMapping[] keysData2 = _ControlsVisualMapping4.KeysData
		ControlsVisualMapping/KeycodeMapping local37 = keysData2[local7]

		System.Boolean isEmpty = .IsEmpty

		if (isEmpty != False)
        goto INSN_1818A73F6
    endif

		System.String string = StunLocalization.Localization.Get()
		inputText. = string

		INSN_1818A73F6:
		local7 += 1

		INSN_1818A7410:
		local7 += 1

		INSN_1818A7427:

		if (current != 2)
        goto INSN_1818A756C
    endif
		ulong local45 = 0
		ControlsVisualMapping _ControlsVisualMapping5 = this._ControlsVisualMapping
		ControlsVisualMapping/ButtonMapping[] buttonsData = _ControlsVisualMapping5.ButtonsData
		System.Int32 length2 = buttonsData.Length

		if (local45 >= length2)
        goto INSN_1818A755D
    endif
		System.Int32 1 = 1
		ControlsVisualMapping/ButtonMapping local50 = buttonsData[]

		[instruction error - managed method being called is null]

		if (1 != 0)
        goto INSN_1818A74A4
    endif
		local45 += 1

		INSN_1818A74A4:
		ControlsVisualMapping _ControlsVisualMapping6 = this._ControlsVisualMapping
		ControlsVisualMapping/ButtonMapping[] buttonsData2 = _ControlsVisualMapping6.ButtonsData
		ControlsVisualMapping/ButtonMapping local53 = buttonsData2[local45]
		ControlsVisualMapping _ControlsVisualMapping7 = this._ControlsVisualMapping
		ControlsVisualMapping/ButtonMapping[] buttonsData3 = _ControlsVisualMapping7.ButtonsData
		ControlsVisualMapping/ButtonMapping local56 = buttonsData3[local45]

		System.Boolean isEmpty2 = .IsEmpty

		if (isEmpty2 != False)
        goto INSN_1818A7546
    endif

		System.String string2 = StunLocalization.Localization.Get()
		inputText. = string2

		INSN_1818A7546:
		local7 += 1

		INSN_1818A755D:
		inputText. = 0

		INSN_1818A756C:

		if (current != 3)
        goto INSN_1818A76C0
    endif
		ulong local62 = 0
		ControlsVisualMapping _ControlsVisualMapping8 = this._ControlsVisualMapping
		ControlsVisualMapping/AnalogMapping[] analogsData = _ControlsVisualMapping8.AnalogsData
		System.Int32 length3 = analogsData.Length

		if (local62 >= length3)
        goto INSN_1818A769A
    endif
		System.Int32 1 = 1
		ControlsVisualMapping/AnalogMapping local67 = analogsData[]

		[instruction error - managed method being called is null]

		if (1 != 0)
        goto INSN_1818A75E1
    endif
		local62 += 1

		INSN_1818A75E1:
		ControlsVisualMapping _ControlsVisualMapping9 = this._ControlsVisualMapping
		ControlsVisualMapping/AnalogMapping[] analogsData2 = _ControlsVisualMapping9.AnalogsData
		ControlsVisualMapping/AnalogMapping local70 = analogsData2[local62]
		ControlsVisualMapping _ControlsVisualMapping10 = this._ControlsVisualMapping
		ControlsVisualMapping/AnalogMapping[] analogsData3 = _ControlsVisualMapping10.AnalogsData
		ControlsVisualMapping/AnalogMapping local73 = analogsData3[local62]

		System.Boolean isEmpty3 = .IsEmpty

		if (isEmpty3 != False)
        goto INSN_1818A7683
    endif

		System.String string3 = StunLocalization.Localization.Get()
		inputText. = string3

		INSN_1818A7683:
		local7 += 1

		INSN_1818A769A:
		inputText. = 0
		local7 += 1

		INSN_1818A76C0:

		INSN_1818A76C3:
		local7 += 1

		.Dispose()

		if (constant95 != 0)
        goto INSN_1818A785F
    endif

		if (local7 == 0)
        goto INSN_1818A7719
    endif
		System.Int32 -1 = 4294967295

		if ( != 676)
        goto INSN_1818A7719
    endif

		INSN_1818A7719:

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		if (constant102 != 0)
        goto INSN_1818A7874
    endif
		return
		throw new System.IndexOutOfRangeException()
		throw new System.IndexOutOfRangeException()
		throw new System.IndexOutOfRangeException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_1818A77AF:
		throw new System.NullReferenceException()
		throw new System.IndexOutOfRangeException()
		throw new System.IndexOutOfRangeException()
		throw new System.IndexOutOfRangeException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.IndexOutOfRangeException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.IndexOutOfRangeException()
		throw new System.IndexOutOfRangeException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_1818A785F:
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_1818A7874:



	Generated Pseudocode:

	Declaring Type: ProjectM.InputSystem
	System.Void AddInputContext(TContext inputContext, System.Int32 order)

		this.AddInputContext()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.InputSystem
	System.Void AddInputContext(ProjectM.IInputContext inputContext, Unity.Entities.World contextOwner, System.Int32 order)

		this.AddInputContext(inputContext, contextOwner, order) //(IInputContext inputContext, Object contextOwner, Int32 order)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.InputSystem
	System.Void AddInputContext(ProjectM.IInputContext inputContext, System.Object contextOwner, System.Int32 order)
		ulong local4 = 0

		if (this._DenyModificationsOfInputContexts == local4)
		    ulong local5 = 0
		    System.Collections.Generic.List`1<ProjectM.InputSystem/InputContextState> _InputContexts = this._InputContexts
		    ulong local7 = 0

		    while (local7 < )
		        ulong local9 = 0

		        System.ThrowHelper.ThrowArgumentOutOfRangeException()
		        T[] _items = _InputContexts._items
		        System.Collections.Generic.List`1<ProjectM.InputSystem/InputContextState> _InputContexts2 = this._InputContexts
		        T t = _items[local7]

		        if (t < order)
		            ulong local13 = 0

		            System.ThrowHelper.ThrowArgumentOutOfRangeException()
		            System.Collections.Generic.List`1<ProjectM.InputSystem/InputContextState> _InputContexts3 = this._InputContexts
		            T[] _items2 = _InputContexts2._items
		            T t2 = _items2[local7]

		            if (_items2 == inputContext)
		            endif
                    
		            local7 += 1
		            local7 += 32
		        endwhile
                
		        goto INSN_1818A65C3
                

		        _InputContexts3.Insert()
		        return

		        INSN_1818A65C3:

		        if (constant19 != 0)
                    goto INSN_1818A658C
                endif

		        .Add()
		    endif
            

		    UnityEngine.Debug.LogError("You can not add an InputContext during GetConsumedInputs or HandleInput!") //(Object message)
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.InputSystem
	System.Void RemoveInputContext(ProjectM.IInputContext inputContext)

		if (this._DenyModificationsOfInputContexts == False)
		    System.Collections.Generic.List`1<ProjectM.InputSystem/InputContextState> _InputContexts = this._InputContexts
		    System.Int32 _size = _InputContexts._size
		    System.Collections.Generic.List`1<ProjectM.InputSystem/InputContextState> _InputContexts2 = this._InputContexts
		    ulong local5 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		    T[] _items = _InputContexts2._items
		    T t = _items[_size]

		    if (_items == inputContext)
		        System.Collections.Generic.List`1<ProjectM.InputSystem/InputContextState> _InputContexts3 = this._InputContexts

		        _InputContexts3.RemoveAt(_size) //(Int32 index)
		    endif
            
		    return
		endif
        

		UnityEngine.Debug.LogError("You can not remove an InputContext during GetConsumedInputs or HandleInput!") //(Object message)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.InputSystem
	System.Void OnCreate()
		ulong local2 = 0

		this.SetupController(local2) //(ControllerType controller)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.InputSystem
	System.Void RestoreToDefault()
		ProjectM.InputSettings inputSettings = new ProjectM.InputSettings()

		inputSettings..ctor()
		this.InputSettings = inputSettings

		this.SetupMergedSettings()

		this.SaveSettings()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.InputSystem
	System.Void SaveSettings()
		ProjectM.InputSettings inputSettings = this.InputSettings
		ulong local2 = 0
		System.String localPath = ProjectM.InputSettings.LocalPath

		inputSettings.SaveToPath(localPath, local2, True) //(String path, Boolean removeDefaultValues, Boolean saveWholeFile)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.InputSystem
	System.Void ModifyKeyInputSetting(ProjectM.InputFlag inputFlag, UnityEngine.KeyCode newKey, System.Boolean primary)
		System.Int32 local4 = newKey.value__
		ProjectM.InputSettings inputSettings = this.InputSettings
		ulong local6 = 0
		System.Collections.Generic.List`1<ProjectM.KeyInputMapping> keyInputMappings = inputSettings.KeyInputMappings

		if (local6 < )
		    System.Collections.Generic.List`1<ProjectM.KeyInputMapping> keyInputMappings2 = inputSettings.KeyInputMappings
		    ulong local9 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		    T[] _items = keyInputMappings2._items
		    T t = _items[local6]

		    if (_items != inputFlag)
		        ProjectM.InputSettings inputSettings2 = this.InputSettings
		        local6 += 1
		        local6 += 64
		    endif
            
		    ProjectM.InputSettings inputSettings3 = this.InputSettings
		    System.Collections.Generic.List`1<ProjectM.KeyInputMapping> keyInputMappings3 = inputSettings3.KeyInputMappings

		    keyInputMappings3.set_Item()
		else
		    ProjectM.InputSettings defaultInputSettings = this.DefaultInputSettings
		    System.Collections.Generic.List`1<ProjectM.KeyInputMapping> keyInputMappings4 = defaultInputSettings.KeyInputMappings

		    if (local6 < )
		        System.Collections.Generic.List`1<ProjectM.KeyInputMapping> keyInputMappings5 = defaultInputSettings.KeyInputMappings
		        ulong local21 = 0

		        System.ThrowHelper.ThrowArgumentOutOfRangeException()
		        T[] _items2 = keyInputMappings5._items
		        _items2 += local6
		        T local23 = _items2[2]
		        T local24 = _items2[0]
		        T local25 = _items2[4]
		        T local26 = _items2[6]

		        if (defaultInputSettings != inputFlag)
		            ProjectM.InputSettings defaultInputSettings2 = this.DefaultInputSettings
		            local6 += 1
		            local6 += 64

		            if (defaultInputSettings2 == 0)
		            else
		                T local28 = _items2[2]
		                T local29 = _items2[0]
		                T local30 = _items2[6]
		            endif
                    
		            ProjectM.InputSettings inputSettings4 = this.InputSettings
		            System.Collections.Generic.List`1<ProjectM.KeyInputMapping> keyInputMappings6 = inputSettings4.KeyInputMappings

		            keyInputMappings6.Add(local6) //(T item)
		        endif
                

		        this.SetupMergedSettings()

		        this.SaveSettings()
		        return
		    endif
            
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.InputSystem
	System.Void ModifyAnalogSetting(ProjectM.AnalogInput analogInput, UnityEngine.KeyCode newKey, System.Boolean positive, System.Boolean primary)
		System.Int32 local5 = newKey.value__
		ProjectM.InputSettings inputSettings = this.InputSettings
		ulong local7 = 0
		System.Collections.Generic.List`1<ProjectM.AnalogInputMapping> analogInputMappings = inputSettings.AnalogInputMappings

		if (local7 < )
		    System.Collections.Generic.List`1<ProjectM.AnalogInputMapping> analogInputMappings2 = inputSettings.AnalogInputMappings
		    ulong local10 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		    T[] _items = analogInputMappings2._items
		    T t = _items[local7]

		    if (_items != analogInput)
		        ProjectM.InputSettings inputSettings2 = this.InputSettings
		        local7 += 1
		        local7 += 72
		    endif
            
		    ProjectM.InputSettings inputSettings3 = this.InputSettings
		    System.Collections.Generic.List`1<ProjectM.AnalogInputMapping> analogInputMappings3 = inputSettings3.AnalogInputMappings

		    analogInputMappings3.set_Item()
		else
		    ulong local16 = 0
		    ProjectM.InputSettings defaultInputSettings = this.DefaultInputSettings
		    ulong local18 = 0
		    System.Collections.Generic.List`1<ProjectM.AnalogInputMapping> analogInputMappings4 = defaultInputSettings.AnalogInputMappings

		    if (local7 < )
		        System.Collections.Generic.List`1<ProjectM.AnalogInputMapping> analogInputMappings5 = defaultInputSettings.AnalogInputMappings
		        ulong local23 = 0

		        System.ThrowHelper.ThrowArgumentOutOfRangeException()
		        T[] _items2 = analogInputMappings5._items
		        T t2 = _items2[local7]

		        if (defaultInputSettings != analogInput)
		            ProjectM.InputSettings defaultInputSettings2 = this.DefaultInputSettings
		            local7 += 1
		            local7 += 72

		            if (defaultInputSettings2 == 0)
		            else
		                T t3 = _items2[local7]
		            endif
                    
		            ProjectM.InputSettings inputSettings4 = this.InputSettings
		            System.Collections.Generic.List`1<ProjectM.AnalogInputMapping> analogInputMappings6 = inputSettings4.AnalogInputMappings

		            analogInputMappings6.Add()
		        endif
                

		        this.SetupMergedSettings()

		        this.SaveSettings()
		        return
		    endif
            
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.InputSystem
	System.Void SetupMergedSettings()
		ProjectM.InputSettings inputSettings = new ProjectM.InputSettings()

		inputSettings..ctor()
		this.MergedInputSettings = inputSettings
		ProjectM.InputSettings mergedInputSettings = this.MergedInputSettings
		ProjectM.InputSettings defaultInputSettings = this.DefaultInputSettings
		System.Collections.Generic.List`1<ProjectM.AnalogInputMapping> analogInputMappings = mergedInputSettings.AnalogInputMappings
		System.Collections.Generic.List`1<ProjectM.AnalogInputMapping> analogInputMappings2 = defaultInputSettings.AnalogInputMappings

		analogInputMappings.AddRange(analogInputMappings2) //(IEnumerable`1 collection)
		ProjectM.InputSettings mergedInputSettings2 = this.MergedInputSettings
		ProjectM.InputSettings defaultInputSettings2 = this.DefaultInputSettings
		System.Collections.Generic.List`1<ProjectM.KeyInputMapping> keyInputMappings = mergedInputSettings2.KeyInputMappings
		System.Collections.Generic.List`1<ProjectM.KeyInputMapping> keyInputMappings2 = defaultInputSettings2.KeyInputMappings

		keyInputMappings.AddRange(keyInputMappings2) //(IEnumerable`1 collection)
		ProjectM.InputSettings inputSettings2 = this.InputSettings
		ulong local12 = 0
		ulong local13 = 0
		ulong local14 = 0
		System.Collections.Generic.List`1<ProjectM.AnalogInputMapping> analogInputMappings3 = inputSettings2.AnalogInputMappings

		if (local12 < )
		    ulong local16 = 0
		    ulong local17 = 0
		    ProjectM.InputSettings mergedInputSettings3 = this.MergedInputSettings
		    System.Collections.Generic.List`1<ProjectM.AnalogInputMapping> analogInputMappings4 = mergedInputSettings3.AnalogInputMappings

		    if (local16 < )
		        ProjectM.InputSettings inputSettings3 = this.InputSettings
		        System.Collections.Generic.List`1<ProjectM.AnalogInputMapping> analogInputMappings5 = inputSettings3.AnalogInputMappings
		        ulong local22 = 0

		        System.ThrowHelper.ThrowArgumentOutOfRangeException()
		        ProjectM.InputSettings mergedInputSettings4 = this.MergedInputSettings
		        T[] _items = analogInputMappings5._items
		        T t = _items[local14]
		        System.Collections.Generic.List`1<ProjectM.AnalogInputMapping> analogInputMappings6 = mergedInputSettings4.AnalogInputMappings
		        ulong local27 = 0

		        System.ThrowHelper.ThrowArgumentOutOfRangeException()
		        T[] _items2 = analogInputMappings6._items
		        T t2 = _items2[local17]
		        local16 += 1
		        local17 += 72
		        ProjectM.InputSettings mergedInputSettings5 = this.MergedInputSettings
		        ProjectM.InputSettings inputSettings4 = this.InputSettings
		        System.Collections.Generic.List`1<ProjectM.AnalogInputMapping> analogInputMappings7 = mergedInputSettings5.AnalogInputMappings
		        System.Collections.Generic.List`1<ProjectM.AnalogInputMapping> analogInputMappings8 = inputSettings4.AnalogInputMappings
		        ulong local34 = 0

		        System.ThrowHelper.ThrowArgumentOutOfRangeException()
		        T[] _items3 = analogInputMappings8._items
		        T t3 = _items3[local14]

		        analogInputMappings7.set_Item()
		    endif
            
		    ProjectM.InputSettings inputSettings5 = this.InputSettings
		    local13 += 1
		    local14 += 72

		    if (inputSettings5 == 0)
		    else
		        ulong local38 = 0
		        ulong local39 = 0
		        ulong local40 = 0
		        System.Collections.Generic.List`1<ProjectM.KeyInputMapping> keyInputMappings3 = inputSettings2.KeyInputMappings

		        if (local39 < )
		            ulong local42 = 0
		            ulong local43 = 0
		            ProjectM.InputSettings mergedInputSettings6 = this.MergedInputSettings
		            System.Collections.Generic.List`1<ProjectM.KeyInputMapping> keyInputMappings4 = mergedInputSettings6.KeyInputMappings

		            if (local42 < )
		                ProjectM.InputSettings inputSettings6 = this.InputSettings
		                System.Collections.Generic.List`1<ProjectM.KeyInputMapping> keyInputMappings5 = inputSettings6.KeyInputMappings
		                ulong local48 = 0

		                System.ThrowHelper.ThrowArgumentOutOfRangeException()
		                ProjectM.InputSettings mergedInputSettings7 = this.MergedInputSettings
		                T[] _items4 = keyInputMappings5._items
		                T t4 = _items4[local40]
		                System.Collections.Generic.List`1<ProjectM.KeyInputMapping> keyInputMappings6 = mergedInputSettings7.KeyInputMappings
		                ulong local53 = 0

		                System.ThrowHelper.ThrowArgumentOutOfRangeException()
		                T[] _items5 = keyInputMappings6._items
		                T t5 = _items5[local43]

		                if ( != _items5)
		                    local42 += 1
		                    local43 += 64
		                endif
                        
		                ProjectM.InputSettings mergedInputSettings8 = this.MergedInputSettings
		                ProjectM.InputSettings inputSettings7 = this.InputSettings
		                System.Collections.Generic.List`1<ProjectM.KeyInputMapping> keyInputMappings7 = mergedInputSettings8.KeyInputMappings
		                System.Collections.Generic.List`1<ProjectM.KeyInputMapping> keyInputMappings8 = inputSettings7.KeyInputMappings
		                ulong local60 = 0

		                System.ThrowHelper.ThrowArgumentOutOfRangeException()
		                T[] _items6 = keyInputMappings8._items
		                T t6 = _items6[local40]

		                keyInputMappings7.set_Item()
		            endif
                    
		            ProjectM.InputSettings inputSettings8 = this.InputSettings
		            local38 += 1
		            local40 += 64
		        endif
                
		        return
		    endif
            
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.InputSystem
	System.Void SetupController(ProjectM.ControllerType controller)
		System.Int32 local2 = controller.value__
		System.String defaultPath = ProjectM.InputSettings.DefaultPath
		ProjectM.InputSettings inputSettings = new ProjectM.InputSettings()
		System.Collections.Generic.List`1<ProjectM.AnalogInputMapping> list = new System.Collections.Generic.List`1<ProjectM.AnalogInputMapping>()

		list..ctor()
		inputSettings.AnalogInputMappings = list
		System.Collections.Generic.List`1<ProjectM.KeyInputMapping> list2 = new System.Collections.Generic.List`1<ProjectM.KeyInputMapping>()

		list2..ctor()
		inputSettings.KeyInputMappings = list2
		ulong local7 = 0
		ulong local8 = 0
		System.Int64 local9 = 1

		inputSettings..ctor(defaultPath, local9, local8) //(String defaultFilePath, Boolean loadDefault, Boolean applyEnvironmentVariables)
		this.DefaultInputSettings = inputSettings
		ProjectM.InputSettings inputSettings2 = new ProjectM.InputSettings()

		inputSettings2..ctor()
		this.InputSettings = inputSettings2
		ProjectM.InputSettings inputSettings3 = this.InputSettings
		ulong local14 = 0
		System.String localPath = ProjectM.InputSettings.LocalPath

		inputSettings3.LoadFromFile(localPath, local14) //(String filePath, Boolean logIfFileDoesntExist)
		this.<ControllerType>k__BackingField = local2
		ulong local16 = 0

		ProjectM.KeyboardLocale currentKeyboardLocale = ProjectM.KeyboardLocaleDetection.GetCurrentKeyboardLocale()
		ProjectM.InputSettings defaultInputSettings = this.DefaultInputSettings
		System.Int32 local19 = currentKeyboardLocale.value__
		System.Collections.Generic.List`1<ProjectM.AnalogInputMapping> analogInputMappings = defaultInputSettings.AnalogInputMappings

		if (local7 < )
		    System.Collections.Generic.List`1<ProjectM.AnalogInputMapping> analogInputMappings2 = defaultInputSettings.AnalogInputMappings
		    ulong local22 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		    T[] _items = analogInputMappings2._items
		    T t = _items[local7]

		    if ("{il2cpp array field local23->}" == 1)

		        UnityEngine.KeyCode keyCode = ProjectM.KeyboardLocaleDetection.LocalizeKeyCode()

		        UnityEngine.KeyCode keyCode2 = ProjectM.KeyboardLocaleDetection.LocalizeKeyCode()

		        UnityEngine.KeyCode keyCode3 = ProjectM.KeyboardLocaleDetection.LocalizeKeyCode()
		        ulong local31 = 0

		        UnityEngine.KeyCode keyCode4 = ProjectM.KeyboardLocaleDetection.LocalizeKeyCode()
		        ProjectM.InputSettings defaultInputSettings2 = this.DefaultInputSettings
		        System.Collections.Generic.List`1<ProjectM.AnalogInputMapping> analogInputMappings3 = defaultInputSettings2.AnalogInputMappings

		        analogInputMappings3.set_Item(local7, local31) //(Int32 index, T value)
		    endif
            
		    ProjectM.InputSettings defaultInputSettings3 = this.DefaultInputSettings
		    local7 += 1
		    local7 += 72
		endif
        
		System.Collections.Generic.List`1<ProjectM.KeyInputMapping> keyInputMappings = defaultInputSettings.KeyInputMappings

		if (local7 >= )
            goto INSN_1818A964F
        endif
		System.Collections.Generic.List`1<ProjectM.KeyInputMapping> keyInputMappings2 = defaultInputSettings.KeyInputMappings
		ulong local38 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()
		T[] _items2 = keyInputMappings2._items
		T t2 = _items2[local7]

		if ("{il2cpp array field local39->}" != 1)
            goto INSN_1818A9635
        endif

		UnityEngine.KeyCode keyCode5 = ProjectM.KeyboardLocaleDetection.LocalizeKeyCode()
		ulong local43 = 0

		UnityEngine.KeyCode keyCode6 = ProjectM.KeyboardLocaleDetection.LocalizeKeyCode()
		ProjectM.InputSettings defaultInputSettings4 = this.DefaultInputSettings
		System.Collections.Generic.List`1<ProjectM.KeyInputMapping> keyInputMappings3 = defaultInputSettings4.KeyInputMappings

		keyInputMappings3.set_Item(local7, local43) //(Int32 index, T value)

		INSN_1818A9635:
		ProjectM.InputSettings defaultInputSettings5 = this.DefaultInputSettings
		local7 += 1
		local7 += 64

		if (defaultInputSettings5 != 0)
            goto INSN_1818A9530
        endif

		INSN_1818A964F:

		this.SetupMergedSettings()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.InputSystem
	System.Void OnUpdate()
		. = 18446744073709551614
		ulong local1 = 0
		ProjectM.ControllerType ControllerType = this.<ControllerType>k__BackingField

		if (ControllerType != 0)

		    if (ControllerType == 1)
		        ulong local5 = 0

		        System.String inputString = UnityEngine.Input.inputString
		        System.Int64 local8 = 323

		        [instruction error - managed method being called is null]

		        if (inputString != 0)
		            ulong local10 = 0

		            this.SetupController(local10) //(ControllerType controller)
		        endif
                
		    else

		        System.Boolean buttonUp = UnityEngine.Input.GetButtonUp("Start_1") //(String buttonName)

		        if (buttonUp == False)

		            System.Boolean buttonUp2 = UnityEngine.Input.GetButtonUp("A_1") //(String buttonName)

		            if (buttonUp2 == False)

		                System.Boolean buttonUp3 = UnityEngine.Input.GetButtonUp("B_1") //(String buttonName)

		                if (buttonUp3 == False)

		                    System.Single axis = UnityEngine.Input.GetAxis("L_YAxis_1") //(String axisName)
		                    ulong local20 = 0

		                    if (axis > local20)
                                goto INSN_1818A8253
                            endif

		                    System.Single axis2 = UnityEngine.Input.GetAxis("L_YAxis_1") //(String axisName)

		                    if (local20 > axis2)
                                goto INSN_1818A8253
                            endif

		                    System.Single axis3 = UnityEngine.Input.GetAxis("L_XAxis_1") //(String axisName)

		                    if (axis3 > local20)
                                goto INSN_1818A8253
                            endif

		                    System.Single axis4 = UnityEngine.Input.GetAxis("L_XAxis_1") //(String axisName)

		                    if (local20 > axis4)
                                goto INSN_1818A8253
                            endif
		                else
		                    ulong local27 = 0

		                    INSN_1818A8253:
		                    System.Int32 1 = 1

		                    this.SetupController(1) //(ControllerType controller)
		                endif
                        
		                ProjectM.InputSettings mergedInputSettings = this.MergedInputSettings
		                System.Collections.Generic.List`1<ProjectM.KeyInputMapping> keyInputMappings = mergedInputSettings.KeyInputMappings

		                if (local1 >= )
                            goto INSN_1818A85B7
                        endif
		                System.Collections.Generic.List`1<ProjectM.KeyInputMapping> keyInputMappings2 = mergedInputSettings.KeyInputMappings
		                ulong local32 = 0

		                System.ThrowHelper.ThrowArgumentOutOfRangeException()
		                T[] _items = keyInputMappings2._items
		                T t = _items[local1]
		                T t2 = _items[local1]

		                if (t2 == 1)
                            goto INSN_1818A84F2
                        endif

		                if (t2 == 2)
                            goto INSN_1818A848A
                        endif

		                if (t2 != 3)
                            goto INSN_1818A8598
                        endif

		                System.Single axis5 = UnityEngine.Input.GetAxis()

		                if (t2 == 0)
                            goto INSN_1818A8392
                        endif

		                INSN_1818A8392:

		                if (local27 == axis5)
                            goto INSN_1818A83C2
                        endif
		                ulong local38 = 0

		                System.Single unscaledTime = UnityEngine.Time.unscaledTime

		                INSN_1818A83C2:

		                if (local1 == 0)
                            goto INSN_1818A8405
                        endif

		                if (local1 != 0)
                            goto INSN_1818A840A
                        endif

		                if (local1 == 0)
                            goto INSN_1818A83FB
                        endif
		                ulong local40 = 0

		                System.Single unscaledTime2 = UnityEngine.Time.unscaledTime

		                INSN_1818A83FB:

		                INSN_1818A8405:

		                INSN_1818A840A:

		                if (local1 == null)
                            goto INSN_1818A8422
                        endif

		                INSN_1818A8422:
		                ProjectM.InputSettings mergedInputSettings2 = this.MergedInputSettings
		                System.Collections.Generic.List`1<ProjectM.KeyInputMapping> keyInputMappings3 = mergedInputSettings2.KeyInputMappings

		                keyInputMappings3.set_Item()

		                INSN_1818A848A:

		                System.Boolean buttonDown = UnityEngine.Input.GetButtonDown()

		                if (buttonDown == False)
                            goto INSN_1818A84BB
                        endif

		                INSN_1818A84BB:

		                System.Boolean buttonUp4 = UnityEngine.Input.GetButtonUp()

		                if (buttonUp4 == False)
                            goto INSN_1818A84D6
                        endif

		                INSN_1818A84D6:

		                System.Boolean button = UnityEngine.Input.GetButton()

		                if (button == False)
                            goto INSN_1818A8590
                        endif

		                INSN_1818A84F2:

		                [instruction error - managed method being called is null]

		                if (button != False)
                            goto INSN_1818A8530
                        endif

		                [instruction error - managed method being called is null]

		                if (button != False)
                            goto INSN_1818A8530
                        endif

		                INSN_1818A8530:

		                [instruction error - managed method being called is null]

		                if (button != False)
                            goto INSN_1818A8562
                        endif

		                [instruction error - managed method being called is null]

		                if (button == False)
                            goto INSN_1818A8567
                        endif

		                INSN_1818A8562:

		                INSN_1818A8567:

		                [instruction error - managed method being called is null]

		                if (button != False)
                            goto INSN_1818A8586
                        endif

		                [instruction error - managed method being called is null]

		                if (button == False)
                            goto INSN_1818A858B
                        endif

		                INSN_1818A8586:

		                INSN_1818A858B:

		                INSN_1818A8590:

		                INSN_1818A8598:
		                local1 += 1
		                local1 += 64
		                ProjectM.InputSettings mergedInputSettings3 = this.MergedInputSettings

		                INSN_1818A85B7:
		                System.Collections.Generic.List`1<ProjectM.AnalogInputMapping> analogInputMappings = mergedInputSettings3.AnalogInputMappings

		                if (local1 >= )
                            goto INSN_1818A8904
                        endif
		                System.Collections.Generic.List`1<ProjectM.AnalogInputMapping> analogInputMappings2 = mergedInputSettings3.AnalogInputMappings
		                ulong local60 = 0

		                System.ThrowHelper.ThrowArgumentOutOfRangeException()
		                T[] _items2 = analogInputMappings2._items
		                T t3 = _items2[local1]
		                T t4 = _items2[local1]

		                if (t4 == 1)
                            goto INSN_1818A8802
                        endif

		                if (t4 == 3)
                            goto INSN_1818A8779
                        endif

		                if (t4 != 2)
                            goto INSN_1818A88AB
                        endif
		                T t5 = _items2[local1]

		                System.Boolean button2 = UnityEngine.Input.GetButton()

		                if (button2 == False)
                            goto INSN_1818A8765
                        endif

		                INSN_1818A8765:

		                System.Boolean button3 = UnityEngine.Input.GetButton()

		                INSN_1818A8779:

		                System.Single axis6 = UnityEngine.Input.GetAxis()

		                INSN_1818A8802:

		                [instruction error - managed method being called is null]

		                if (button3 != False)
                            goto INSN_1818A886D
                        endif

		                [instruction error - managed method being called is null]

		                if (button3 != False)
                            goto INSN_1818A886D
                        endif

		                INSN_1818A886D:

		                [instruction error - managed method being called is null]

		                if (button3 != False)
                            goto INSN_1818A88A7
                        endif

		                [instruction error - managed method being called is null]

		                if (button3 == False)
                            goto INSN_1818A88AB
                        endif

		                INSN_1818A88A7:

		                INSN_1818A88AB:

		                System.Int32 int32 = ProjectM.AnalogInputExtensions.ToIndex()
		                System.Single[] _AnalogValues = this._AnalogValues

		                if ( == local1)
                            goto INSN_1818A88CC
                        endif

		                INSN_1818A88CC:
		                _AnalogValues[0] = local27
		                local1 += 1
		                local1 += 72
		                ProjectM.InputSettings mergedInputSettings4 = this.MergedInputSettings

		                INSN_1818A8904:
		                ProjectM.ControllerType ControllerType2 = this.<ControllerType>k__BackingField
		                System.Single single = this.MouseWorldPosition.z
		                System.Single single2 = this.MouseWorldPositionPerspectivePlane.z
		                System.Single single3 = this.MouseWorldPositionPlayerPlane.z
		                System.Single single4 = this.MouseWorldPositionPlayerPlaneTerrainProjection.z
		                System.Collections.Generic.List`1<ProjectM.AnalogInputMapping> analogInputMappings3 = mergedInputSettings4.AnalogInputMappings

		                if (local1 >= )
                            goto INSN_1818A8A40
                        endif
		                System.Collections.Generic.List`1<ProjectM.AnalogInputMapping> analogInputMappings4 = mergedInputSettings4.AnalogInputMappings
		                ulong local86 = 0

		                System.ThrowHelper.ThrowArgumentOutOfRangeException()
		                T[] _items3 = analogInputMappings4._items
		                T t6 = _items3[local1]

		                System.Int32 int322 = ProjectM.AnalogInputExtensions.ToIndex(local86) //(AnalogInput analogInput)
		                System.Single[] _AnalogValues2 = this._AnalogValues
		                System.Single single5 = _AnalogValues2[int322]
		                local1 += 1
		                local1 += 72
		                ProjectM.InputSettings mergedInputSettings5 = this.MergedInputSettings

		                INSN_1818A8A40:
		                System.Collections.Generic.List`1<ProjectM.InputSystem/InputContextState> _InputContexts = this._InputContexts
		                System.Int32 _size = _InputContexts._size

		                if (local1 >= _size)
                            goto INSN_1818A8E24
                        endif
		                ulong local96 = 0

		                System.ThrowHelper.ThrowArgumentOutOfRangeException()
		                T[] _items4 = _InputContexts._items
		                local1 += 1
		                 local98 = _items4[local1]
		                 local99 = _items4[local1]
		                ProjectM.InputSettings mergedInputSettings6 = this.MergedInputSettings
		                System.Collections.Generic.List`1<ProjectM.AnalogInputMapping> analogInputMappings5 = mergedInputSettings6.AnalogInputMappings
		                System.Int32 _size2 = analogInputMappings5._size

		                if (local1 >= _size2)
                            goto INSN_1818A8BF9
                        endif
		                ulong local103 = 0

		                System.ThrowHelper.ThrowArgumentOutOfRangeException()
		                T[] _items5 = analogInputMappings5._items
		                T t7 = _items5[local1]

		                System.Int32 int323 = ProjectM.AnalogInputExtensions.ToIndex(local103) //(AnalogInput analogInput)
		                ProjectM.InputSettings mergedInputSettings7 = this.MergedInputSettings
		                System.Collections.Generic.List`1<ProjectM.AnalogInputMapping> analogInputMappings6 = mergedInputSettings7.AnalogInputMappings
		                ulong local110 = 0

		                System.ThrowHelper.ThrowArgumentOutOfRangeException()
		                T[] _items6 = analogInputMappings6._items
		                T t8 = _items6[local1]

		                if (local1 == _items6)
                            goto INSN_1818A8BEB
                        endif
		                ulong local113 = 0
		                local1 += 1
		                local1 += 72

		                INSN_1818A8BEB:
		                ulong local114 = 0
		                local1 += 1
		                local1 += 72

		                INSN_1818A8BF9:
		                this._DenyModificationsOfInputContexts = True
		                ProjectM.ControllerType ControllerType3 = this.<ControllerType>k__BackingField

		                if (local114 >= local116)
                            goto INSN_1818A8C5B
                        endif
		                local114 += local114
		                local114 += 1

		                INSN_1818A8C5B:
		                  = local114.
		                System.Int32 local118 = ControllerType3.value__
		                local1 += 1
		                 += IInputContext
		                local1 += 312
		                local1 += constant104
		                . = 0

		                if (local1 != 0)
                            goto INSN_1818A8EE6
                        endif

		                if (local1 == 0)
                            goto INSN_1818A8DE9
                        endif
		                System.Int32 -1 = 4294967295

		                INSN_1818A8DE9:

		                .set_Item()
		                local1 += 1

		                INSN_1818A8E24:
		                return
		                throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.InputSystem
	System.Boolean IsContextRegistered(ProjectM.IInputContext inputContext)

		if (inputContext != 0)
		    System.Collections.Generic.List`1<ProjectM.InputSystem/InputContextState> _InputContexts = this._InputContexts
		    ulong local3 = 0

		    if (local3 < )
		        ulong local4 = 0

		        System.ThrowHelper.ThrowArgumentOutOfRangeException()
		        T[] _items = _InputContexts._items
		        T t = _items[local3]

		        if (_items != inputContext)
		            System.Collections.Generic.List`1<ProjectM.InputSystem/InputContextState> _InputContexts2 = this._InputContexts
		            local3 += 1
		            local3 += 32
		        endwhile
                
		        goto INSN_1818A7928
                
		    else
		        ulong local9 = 0
		    endif
            
		    return local9
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.InputSystem
	System.Boolean TryGetAnalogInputLocalization(ProjectM.AnalogInput analogInput, System.Boolean positive, StunLocalization.LocalizationKey& loc)
		ulong local4 = 0
		loc.Key = local4
		loc. = local4
		ControlsVisualMapping _ControlsVisualMapping = this._ControlsVisualMapping
		ulong local7 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(_ControlsVisualMapping, local7) //(Object x, Object y)

		if (boolean == False)
		    ControlsVisualMapping _ControlsVisualMapping2 = this._ControlsVisualMapping
		    ControlsVisualMapping/AnalogInputMapping[] analogInputsData = _ControlsVisualMapping2.AnalogInputsData
		    ulong local11 = 0
		    System.Int32 length = analogInputsData.Length

		    if (local11 < length)
		        local11 += 1
		        local11 += analogInputsData
		          = local11.

		        if (constant11 == analogInput)

		            if (local11 == positive)
                        goto INSN_1818A9C15
                    endif
		        endif
                
		        local11 += 1
		    endwhile
            
		    goto INSN_1818A9C32
            
		      = local11.
		    loc.Key = 0
		else
		    ulong local15 = 0
		endif
        
		return local15
		throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: ProjectM.InputSystem
	System.Boolean TryGetInputFlagLocalization(ProjectM.InputFlag inputFlag, StunLocalization.LocalizationKey& loc)
		ulong local3 = 0
		loc.Key = local3
		loc. = local3
		ControlsVisualMapping _ControlsVisualMapping = this._ControlsVisualMapping
		ulong local6 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(_ControlsVisualMapping, local6) //(Object x, Object y)

		if (boolean == False)
		    ControlsVisualMapping _ControlsVisualMapping2 = this._ControlsVisualMapping
		    ControlsVisualMapping/InputFlagMapping[] inputFlagsData = _ControlsVisualMapping2.InputFlagsData
		    ulong local10 = 0
		    System.Int32 length = inputFlagsData.Length

		    if (local10 < length)
		        System.Int32 0 = 0
		        ControlsVisualMapping/InputFlagMapping inputFlagMapping = inputFlagsData[]

		        if (inputFlagMapping != inputFlag)
		            local10 += 1
		        endwhile
                
		        goto INSN_1818A9D54
                
		        loc.Key = 0
		    else
		        ulong local13 = 0
		    endif
            
		    return local13
		    throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: ProjectM.InputSystem
	System.Void .ctor()
		System.Collections.Generic.List`1<ProjectM.InputSystem/InputContextState> list = new System.Collections.Generic.List`1<ProjectM.InputSystem/InputContextState>()

		list..ctor()
		this._InputContexts = list
		System.Single[] local2 = new System.Single[10]
		this._AnalogValues = local2
		this.InputChangeVersion = 1
		System.Collections.Generic.Dictionary`2<UnityEngine.KeyCode,System.String> dictionary = new System.Collections.Generic.Dictionary`2<UnityEngine.KeyCode,System.String>()

		dictionary..ctor()
		this._CachedKeycodeToString = dictionary

		this.OnCreateForCompiler()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.InputSystem
	static System.Void .cctor()
		ulong local0 = 0
		ulong local1 = 0
		System.Int32 constant7 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("GetInputMap", {'constant7' (constant value of type System.UInt16)}, local0, local1) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		ulong local3 = 0
		ProjectM.InputSystem._GetInputMapProfilerMarker = intPtr
		ulong local4 = 0
		System.Int32 constant11 = 1

		System.IntPtr intPtr2 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("GetInputFlagFromAnalogInputMap", {'constant11' (constant value of type System.UInt16)}, local4, local3) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		ProjectM.InputSystem._GetInputFlagFromAnalogInputMapMarker = intPtr2
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.InputSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		return


