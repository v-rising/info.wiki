Type: DebugMenuMapper


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugMenuMapper
	System.Void GetConsumedInputs(ProjectM.ControllerType controllerType, ProjectM.InputFlag& keyFlags, ProjectM.AnalogInput& analogFlags)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugMenuMapper
	System.Void HandleInput(ProjectM.InputState inputState)



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugMenuMapper
	System.Void OnCreate()
		ulong local1 = 0

		ProjectM.InputSystem inputSystem = ProjectM.InputHelper.GetInputSystem()
		this._InputSystem = inputSystem
		Unity.Entities.ComponentType[] local3 = new Unity.Entities.ComponentType[1]

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'DebugMenu' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.op_Implicit(typeFromHandle) //(Type type)
		local3[0] = componentType

		[instruction error - managed method being called is null]
		this._Query = constant19

		base.RequireForUpdate()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugMenuMapper
	System.Void OnStartRunning()
		ProjectM.UI.DebugMenu _DebugMenu = this._DebugMenu
		ulong local3 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(_DebugMenu, local3) //(Object x, Object y)
		ulong local5 = 0

		if (boolean != False)
		    ProjectM.UI.DebugMenuMapper/<>c__DisplayClass41_0 enumeratorInstance = new ProjectM.UI.DebugMenuMapper/<>c__DisplayClass41_0()

		    enumeratorInstance..ctor()
		    enumeratorInstance.returnValue = local5

		    Unity.Entities.EntityQueryBuilder entities = .Entities
		    System.Int32 112 = 112
		      = entities.
		      = entities.
		      = entities.
		      = entities.

		    ..ctor(enumeratorInstance, {'<GetDebugMenu>b__0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		    .ForEach<ProjectM.UI.DebugMenu>()
		    ProjectM.UI.DebugMenu returnValue = enumeratorInstance.returnValue
		    this._DebugMenu = returnValue
		    ProjectM.UI.DebugMenu _DebugMenu2 = this._DebugMenu
		    ProjectM.UI.DebugMenuTabButton tabButtonPrefab = _DebugMenu2.TabButtonPrefab
		    UnityEngine.RectTransform tabButtonsParent = _DebugMenu2.TabButtonsParent
		    StunShared.UI.UI_Cache`1<ProjectM.UI.DebugMenuTabButton> uI_Cache = new StunShared.UI.UI_Cache`1<ProjectM.UI.DebugMenuTabButton>()
		    System.Int64 local28 = 0xFFFFFFFF

		    uI_Cache..ctor(tabButtonPrefab, tabButtonsParent, local28, local5) //(T prefab, RectTransform parent, Int32 cachedEntries, List`1 preInstantiatedEntries)
		    this._ButtonCache = uI_Cache
		    ProjectM.UI.DebugMenu _DebugMenu3 = this._DebugMenu
		    ProjectM.UI.DebugMenuItem itemPrefab = _DebugMenu3.ItemPrefab
		    UnityEngine.RectTransform layoutParent = _DebugMenu3.LayoutParent
		    StunShared.UI.UI_Cache`1<ProjectM.UI.DebugMenuItem> uI_Cache2 = new StunShared.UI.UI_Cache`1<ProjectM.UI.DebugMenuItem>()
		    System.Int64 local34 = 0xFFFFFFFF

		    uI_Cache2..ctor(itemPrefab, layoutParent, local34, local5) //(T prefab, RectTransform parent, Int32 cachedEntries, List`1 preInstantiatedEntries)
		    this._MenuItemCache = uI_Cache2
		endif
        
		ProjectM.InputSystem _InputSystem = this._InputSystem

		Unity.Entities.World world = base.World
		System.Int64 local39 = 500

		_InputSystem.AddInputContext(this, world, local39) //(IInputContext inputContext, World contextOwner, Int32 order)

		this.InitTabButtons()

		this.DrawCurrentTab()

		System.Int32 int = UnityEngine.PlayerPrefs.GetInt()

		this.SetCurrentTab()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugMenuMapper
	System.Void OnStopRunning()
		ProjectM.InputSystem _InputSystem = this._InputSystem

		_InputSystem.RemoveInputContext(this) //(IInputContext inputContext)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugMenuMapper
	System.Void OnUpdate()
		ProjectM.UI.DebugMenu _DebugMenu = this._DebugMenu
		ulong local3 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(_DebugMenu, local3) //(Object x, Object y)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugMenuMapper
	System.Void DrawCurrentTab()
		ProjectM.UI.DebugTab _CurrentTab = this._CurrentTab

		if (_CurrentTab <= 9)
		    il2cppMethodInfo += constant2

		    this.InitTab_General()
		    return

		    this.InitTab_Graphics()
		    return
		    StunShared.UI.UI_Cache`1<ProjectM.UI.DebugMenuItem> _MenuItemCache = this._MenuItemCache

		    _MenuItemCache.StartUpdate()
		    StunShared.UI.UI_Cache`1<ProjectM.UI.DebugMenuItem> _MenuItemCache2 = this._MenuItemCache

		    _MenuItemCache2.EndUpdate()
		    return
		    StunShared.UI.UI_Cache`1<ProjectM.UI.DebugMenuItem> _MenuItemCache3 = this._MenuItemCache

		    _MenuItemCache3.StartUpdate()

		    this.AddHeader("Audio/Sound settings can be found in the main game Options now.", 16, 15) //(String text, Single fontSize, Single marginBottom)
		endwhile
        
		goto INSN_181428438
        

		this.InitTab_AI()
		return

		this.InitTab_HUD()
		return

		this.InitTab_Progression()
		return

		this.InitTab_BugReporting()
		return

		this.InitTab_Build()
		return

		this.InitTab_Other()
		return
		endif
    
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugMenuMapper
	System.Void StartTab()
		StunShared.UI.UI_Cache`1<ProjectM.UI.DebugMenuItem> _MenuItemCache = this._MenuItemCache

		_MenuItemCache.StartUpdate()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugMenuMapper
	System.Void EndTab()
		StunShared.UI.UI_Cache`1<ProjectM.UI.DebugMenuItem> _MenuItemCache = this._MenuItemCache

		_MenuItemCache.EndUpdate()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugMenuMapper
	System.Void InitMenuItems()

		this.InitTabButtons()

		this.DrawCurrentTab()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugMenuMapper
	System.Void InitTabButtons()
		StunShared.UI.UI_Cache`1<ProjectM.UI.DebugMenuTabButton> _ButtonCache = this._ButtonCache

		_ButtonCache.StartUpdate()
		UnityEngine.Events.UnityAction unityAction = new UnityEngine.Events.UnityAction()

		unityAction..ctor(this, {'<InitTabButtons>b__20_0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		this.InitializeTabButton("General", unityAction) //(String buttonText, UnityAction onButtonClick)
		UnityEngine.Events.UnityAction unityAction2 = new UnityEngine.Events.UnityAction()

		unityAction2..ctor(this, {'<InitTabButtons>b__20_1' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		this.InitializeTabButton("Graphics", unityAction2) //(String buttonText, UnityAction onButtonClick)
		UnityEngine.Events.UnityAction unityAction3 = new UnityEngine.Events.UnityAction()

		unityAction3..ctor(this, {'<InitTabButtons>b__20_2' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		this.InitializeTabButton("Graphics II", unityAction3) //(String buttonText, UnityAction onButtonClick)
		UnityEngine.Events.UnityAction unityAction4 = new UnityEngine.Events.UnityAction()

		unityAction4..ctor(this, {'<InitTabButtons>b__20_3' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		this.InitializeTabButton("Audio", unityAction4) //(String buttonText, UnityAction onButtonClick)
		UnityEngine.Events.UnityAction unityAction5 = new UnityEngine.Events.UnityAction()

		unityAction5..ctor(this, {'<InitTabButtons>b__20_4' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		this.InitializeTabButton("AI", unityAction5) //(String buttonText, UnityAction onButtonClick)
		UnityEngine.Events.UnityAction unityAction6 = new UnityEngine.Events.UnityAction()

		unityAction6..ctor(this, {'<InitTabButtons>b__20_5' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		this.InitializeTabButton("HUD", unityAction6) //(String buttonText, UnityAction onButtonClick)
		UnityEngine.Events.UnityAction unityAction7 = new UnityEngine.Events.UnityAction()

		unityAction7..ctor(this, {'<InitTabButtons>b__20_6' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		this.InitializeTabButton("Progression", unityAction7) //(String buttonText, UnityAction onButtonClick)
		UnityEngine.Events.UnityAction unityAction8 = new UnityEngine.Events.UnityAction()

		unityAction8..ctor(this, {'<InitTabButtons>b__20_7' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		this.InitializeTabButton("Bugs", unityAction8) //(String buttonText, UnityAction onButtonClick)
		UnityEngine.Events.UnityAction unityAction9 = new UnityEngine.Events.UnityAction()

		unityAction9..ctor(this, {'<InitTabButtons>b__20_8' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		this.InitializeTabButton("Building", unityAction9) //(String buttonText, UnityAction onButtonClick)
		UnityEngine.Events.UnityAction unityAction10 = new UnityEngine.Events.UnityAction()

		unityAction10..ctor(this, {'<InitTabButtons>b__20_9' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		this.InitializeTabButton("Other", unityAction10) //(String buttonText, UnityAction onButtonClick)
		StunShared.UI.UI_Cache`1<ProjectM.UI.DebugMenuTabButton> _ButtonCache2 = this._ButtonCache

		_ButtonCache2.EndUpdate()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugMenuMapper
	System.Void InitializeTabButton(System.String buttonText, UnityEngine.Events.UnityAction onButtonClick)
		StunShared.UI.UI_Cache`1<ProjectM.UI.DebugMenuTabButton> _ButtonCache = this._ButtonCache

		System.Boolean element = _ButtonCache.GetElement()
		  = local4.

		[instruction error - managed method being called is null]
		  = local4.
		  = _ButtonCache.

		_ButtonCache.AddListener(onButtonClick) //(UnityAction call)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugMenuMapper
	System.Void SetCurrentTab(ProjectM.UI.DebugTab tabValue)
		ulong local2 = 0
		this._CurrentTab = 0

		UnityEngine.PlayerPrefs.SetInt()
		StunShared.UI.UI_Cache`1<ProjectM.UI.DebugMenuTabButton> _ButtonCache = this._ButtonCache
		ulong local4 = 0
		System.Int32 32 = 32
		System.Collections.Generic.List`1<T> Elements = _ButtonCache.<Elements>k__BackingField

		if (local4 < )
		    System.Collections.Generic.List`1<T> Elements2 = _ButtonCache.<Elements>k__BackingField
		    ulong local7 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		    T[] _items = Elements2._items
		     local9 = _items[]
		      = .

		    [instruction error - managed method being called is null]
		    //UNKNOWN CLASS OFFSET READ HERE
		      = local2.
		    //UNKNOWN CLASS OFFSET READ HERE

		    [instruction error - managed method being called is null]
		    StunShared.UI.UI_Cache`1<ProjectM.UI.DebugMenuTabButton> _ButtonCache2 = this._ButtonCache

		    if (constant17 == 0)
		        System.Collections.Generic.List`1<T> Elements3 = _ButtonCache2.<Elements>k__BackingField
		        //UNKNOWN CLASS OFFSET READ HERE
		          = Elements3.
		    else
		        System.Collections.Generic.List`1<T> Elements4 = _ButtonCache2.<Elements>k__BackingField
		        //UNKNOWN CLASS OFFSET READ HERE
		          = Elements4.
		    endif
            

		    Elements4.fontStyle = local4
		    StunShared.UI.UI_Cache`1<ProjectM.UI.DebugMenuTabButton> _ButtonCache3 = this._ButtonCache
		    local4 += 1
		     += 8
		endif
        

		this.DrawCurrentTab()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugMenuMapper
	System.Void InitTab_General()

		if (constant1 == 0)
		endif
        
		StunShared.UI.UI_Cache`1<ProjectM.UI.DebugMenuItem> _MenuItemCache = this._MenuItemCache

		_MenuItemCache.StartUpdate()

		this.AddSpacing(25) //(Single height)
		UnityEngine.Events.UnityAction`1<System.Boolean> unityAction = new UnityEngine.Events.UnityAction`1<System.Boolean>()

		unityAction..ctor(this, {'DisableCooldowns_OnValueChanged' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		System.Func`1<System.Boolean> func = new System.Func`1<System.Boolean>()

		func..ctor(this, {'GetDisableCooldowns' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ulong local5 = 0

		this.AddCheckBox("Disable Cooldowns & Blood Mana Costs", unityAction, func) //(String checkBoxText, UnityAction`1 onValueChanged, Func`1 getInitialValueFunc)
		UnityEngine.Events.UnityAction`1<System.Boolean> unityAction2 = new UnityEngine.Events.UnityAction`1<System.Boolean>()

		unityAction2..ctor(this, {'Invulnerable_OnValueChanged' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		System.Func`1<System.Boolean> func2 = new System.Func`1<System.Boolean>()

		func2..ctor(this, {'GetPlayersInvulnerabilityEnabled' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		this.AddCheckBox("All Players Invulnerable", unityAction2, func2) //(String checkBoxText, UnityAction`1 onValueChanged, Func`1 getInitialValueFunc)
		UnityEngine.Events.UnityAction`1<System.Boolean> unityAction3 = new UnityEngine.Events.UnityAction`1<System.Boolean>()

		unityAction3..ctor(this, {'SunDamageDisabled_OnValueChanged' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		System.Func`1<System.Boolean> func3 = new System.Func`1<System.Boolean>()

		func3..ctor(this, {'GetSunDamageDisabled' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		this.AddCheckBox("Disable Sun Damage", unityAction3, func3) //(String checkBoxText, UnityAction`1 onValueChanged, Func`1 getInitialValueFunc)
		UnityEngine.Events.UnityAction`1<System.Boolean> unityAction4 = new UnityEngine.Events.UnityAction`1<System.Boolean>()

		unityAction4..ctor(this, {'DurabilityDisabled_OnValueChanged' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		System.Func`1<System.Boolean> func4 = new System.Func`1<System.Boolean>()

		func4..ctor(this, {'GetDurabilityDisabled' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		this.AddCheckBox("Disable Durability Drain", unityAction4, func4) //(String checkBoxText, UnityAction`1 onValueChanged, Func`1 getInitialValueFunc)
		UnityEngine.Events.UnityAction`1<System.Boolean> unityAction5 = new UnityEngine.Events.UnityAction`1<System.Boolean>()

		unityAction5..ctor(this, {'DrainBloodDisabled_OnValueChanged' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		System.Func`1<System.Boolean> func5 = new System.Func`1<System.Boolean>()

		func5..ctor(this, {'GetDrainBloodDisabled' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		this.AddCheckBox("Disable Blood Drain", unityAction5, func5) //(String checkBoxText, UnityAction`1 onValueChanged, Func`1 getInitialValueFunc)
		UnityEngine.Events.UnityAction`1<System.Boolean> unityAction6 = new UnityEngine.Events.UnityAction`1<System.Boolean>()

		unityAction6..ctor(this, {'DropsDisabled_OnValueChanged' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		System.Func`1<System.Boolean> func6 = new System.Func`1<System.Boolean>()

		func6..ctor(this, {'GetDropsDisabled' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		this.AddCheckBox("Disable Drops", unityAction6, func6) //(String checkBoxText, UnityAction`1 onValueChanged, Func`1 getInitialValueFunc)
		UnityEngine.Events.UnityAction`1<System.Boolean> unityAction7 = new UnityEngine.Events.UnityAction`1<System.Boolean>()

		unityAction7..ctor(this, {'UnlockAllWaypoints_OnValueChanged' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		System.Func`1<System.Boolean> func7 = new System.Func`1<System.Boolean>()

		func7..ctor(this, {'GetAllWaypointsUnlocked' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		this.AddCheckBox("Unlock All Waypoints", unityAction7, func7) //(String checkBoxText, UnityAction`1 onValueChanged, Func`1 getInitialValueFunc)
		UnityEngine.Events.UnityAction`1<System.Boolean> unityAction8 = new UnityEngine.Events.UnityAction`1<System.Boolean>()

		unityAction8..ctor(this, {'UseDeathSequencesInsteadOfRagdolls_OnValueChanged' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		System.Func`1<System.Boolean> func8 = new System.Func`1<System.Boolean>()

		func8..ctor(this, {'GetUseDeathSequencesInsteadOfRagdolls' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		this.AddCheckBox("Use Death Sequences Instead of Ragdolls", unityAction8, func8) //(String checkBoxText, UnityAction`1 onValueChanged, Func`1 getInitialValueFunc)
		UnityEngine.Events.UnityAction`1<System.Boolean> unityAction9 = new UnityEngine.Events.UnityAction`1<System.Boolean>()

		unityAction9..ctor(this, {'DisableDynamicClouds_OnValueChanged' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		System.Func`1<System.Boolean> func9 = new System.Func`1<System.Boolean>()

		func9..ctor(this, {'GetDisableDynamicClouds' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		this.AddCheckBox("Disable Dynamic Clouds", unityAction9, func9) //(String checkBoxText, UnityAction`1 onValueChanged, Func`1 getInitialValueFunc)
		UnityEngine.Events.UnityAction unityAction10 = new UnityEngine.Events.UnityAction()

		unityAction10..ctor(this, {'SetNightButton' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		this.AddButton("Set Night", unityAction10) //(String buttonText, UnityAction onButtonClick)
		UnityEngine.Events.UnityAction unityAction11 = new UnityEngine.Events.UnityAction()

		unityAction11..ctor(this, {'SetDayButton' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		this.AddButton("Set Day", unityAction11) //(String buttonText, UnityAction onButtonClick)
		UnityEngine.Events.UnityAction`1<System.Boolean> unityAction12 = new UnityEngine.Events.UnityAction`1<System.Boolean>()

		unityAction12..ctor(this, {'DayNightCycleDisabled_OnValueChanged' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		System.Func`1<System.Boolean> func10 = new System.Func`1<System.Boolean>()

		func10..ctor(this, {'GetDayNightCycleDisabled' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		this.AddCheckBox("Freeze Day Night cycle", unityAction12, func10) //(String checkBoxText, UnityAction`1 onValueChanged, Func`1 getInitialValueFunc)

		this.AddHeader("Time scale", 18, 4) //(String text, Single fontSize, Single marginBottom)
		UnityEngine.Events.UnityAction unityAction13 = new UnityEngine.Events.UnityAction()
		ulong local32 = 0

		unityAction13..ctor(local32, {'IncreaseSpeed' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		this.AddButton("(+) Increase", unityAction13) //(String buttonText, UnityAction onButtonClick)
		UnityEngine.Events.UnityAction unityAction14 = new UnityEngine.Events.UnityAction()
		ulong local36 = 0

		unityAction14..ctor(local36, {'DecreaseSpeed' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		this.AddButton("(-) Reduce", unityAction14) //(String buttonText, UnityAction onButtonClick)
		UnityEngine.Events.UnityAction <>9__23_0 = ProjectM.UI.DebugMenuMapper/<>c.<>9__23_0

		if (<>9__23_0 != 0)
            goto INSN_18142C167
        endif
		ProjectM.UI.DebugMenuMapper/<>c <>c = ProjectM.UI.DebugMenuMapper/<>c.<>9
		UnityEngine.Events.UnityAction unityAction15 = new UnityEngine.Events.UnityAction()

		unityAction15..ctor(<>c, {'<InitTab_General>b__23_0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		 += 8
		ProjectM.UI.DebugMenuMapper/<>c.<>9 = unityAction15

		INSN_18142C167:

		this.AddButton("Reset", unityAction15) //(String buttonText, UnityAction onButtonClick)
		StunShared.UI.UI_Cache`1<ProjectM.UI.DebugMenuItem> _MenuItemCache2 = this._MenuItemCache

		_MenuItemCache2.EndUpdate()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugMenuMapper
	System.Void InitTab_Graphics()
		StunShared.UI.UI_Cache`1<ProjectM.UI.DebugMenuItem> _MenuItemCache = this._MenuItemCache

		_MenuItemCache.StartUpdate()
		ulong local2 = 0

		this.AddHeader("General", 20, 20) //(String text, Single fontSize, Single marginBottom)

		this.AddSpacing(5) //(Single height)
		UnityEngine.Events.UnityAction`1<System.Boolean> unityAction = new UnityEngine.Events.UnityAction`1<System.Boolean>()

		unityAction..ctor(this, {'SetLineOfSight_OnValueChanged' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		System.Func`1<System.Boolean> func = new System.Func`1<System.Boolean>()

		func..ctor(this, {'GetLineOfSightState' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		this.AddCheckBox("Enable Line of Sight", unityAction, func) //(String checkBoxText, UnityAction`1 onValueChanged, Func`1 getInitialValueFunc)
		UnityEngine.Events.UnityAction`1<System.Boolean> unityAction2 = new UnityEngine.Events.UnityAction`1<System.Boolean>()

		unityAction2..ctor(this, {'EnableFluff_OnValueChanged' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		System.Func`1<System.Boolean> func2 = new System.Func`1<System.Boolean>()

		func2..ctor(this, {'GetEnableFluffState' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		this.AddCheckBox("Enable Fluff Rendering", unityAction2, func2) //(String checkBoxText, UnityAction`1 onValueChanged, Func`1 getInitialValueFunc)

		this.AddSpacing(5) //(Single height)
		UnityEngine.Events.UnityAction unityAction3 = new UnityEngine.Events.UnityAction()

		unityAction3..ctor(this, {'UnloadClientChunks_OnButtonClick' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		this.AddButton("Unload Client Chunks", unityAction3) //(String buttonText, UnityAction onButtonClick)

		this.AddHeader("Other", 20, 20) //(String text, Single fontSize, Single marginBottom)
		UnityEngine.Events.UnityAction`1<System.Boolean> unityAction4 = new UnityEngine.Events.UnityAction`1<System.Boolean>()

		unityAction4..ctor(this, {'FadeOutEnabled_OnValueChanged' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		System.Func`1<System.Boolean> func3 = new System.Func`1<System.Boolean>()

		func3..ctor(this, {'GetFadeOutEnabledState' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		this.AddCheckBox("Fade out enabled", unityAction4, func3) //(String checkBoxText, UnityAction`1 onValueChanged, Func`1 getInitialValueFunc)
		UnityEngine.Events.UnityAction`1<System.Boolean> unityAction5 = new UnityEngine.Events.UnityAction`1<System.Boolean>()

		unityAction5..ctor(this, {'HitEffectsEnabled_OnValueChanged' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		System.Func`1<System.Boolean> func4 = new System.Func`1<System.Boolean>()

		func4..ctor(this, {'GetHitEffectsEnabled' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		this.AddCheckBox("Hit effects enabled", unityAction5, func4) //(String checkBoxText, UnityAction`1 onValueChanged, Func`1 getInitialValueFunc)
		UnityEngine.Events.UnityAction`1<System.Boolean> unityAction6 = new UnityEngine.Events.UnityAction`1<System.Boolean>()

		unityAction6..ctor(this, {'MaterialChangesEnabled_OnValueChanged' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		System.Func`1<System.Boolean> func5 = new System.Func`1<System.Boolean>()

		func5..ctor(this, {'GetMaterialChangesEnabledState' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		this.AddCheckBox("Material Changes Enabled", unityAction6, func5) //(String checkBoxText, UnityAction`1 onValueChanged, Func`1 getInitialValueFunc)
		UnityEngine.Events.UnityAction`1<System.Boolean> unityAction7 = new UnityEngine.Events.UnityAction`1<System.Boolean>()

		unityAction7..ctor(this, {'ForceRainEnabled_OnValueChanged' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		System.Func`1<System.Boolean> func6 = new System.Func`1<System.Boolean>()

		func6..ctor(this, {'GetForceRainEnabledState' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		this.AddCheckBox("Force Rain enabled", unityAction7, func6) //(String checkBoxText, UnityAction`1 onValueChanged, Func`1 getInitialValueFunc)
		UnityEngine.Events.UnityAction`1<System.Boolean> unityAction8 = new UnityEngine.Events.UnityAction`1<System.Boolean>()

		unityAction8..ctor(this, {'AimPreviewsEnabled_OnValueChanged' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		System.Func`1<System.Boolean> func7 = new System.Func`1<System.Boolean>()

		func7..ctor(this, {'GetAimPreviewsEnabledState' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		this.AddCheckBox("Aim Previews Enabled", unityAction8, func7) //(String checkBoxText, UnityAction`1 onValueChanged, Func`1 getInitialValueFunc)
		StunShared.UI.UI_Cache`1<ProjectM.UI.DebugMenuItem> _MenuItemCache2 = this._MenuItemCache

		_MenuItemCache2.EndUpdate()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugMenuMapper
	System.Void InitTab_GraphicsII()
		StunShared.UI.UI_Cache`1<ProjectM.UI.DebugMenuItem> _MenuItemCache = this._MenuItemCache

		_MenuItemCache.StartUpdate()
		StunShared.UI.UI_Cache`1<ProjectM.UI.DebugMenuItem> _MenuItemCache2 = this._MenuItemCache

		_MenuItemCache2.EndUpdate()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugMenuMapper
	System.Void InitTab_Audio()
		StunShared.UI.UI_Cache`1<ProjectM.UI.DebugMenuItem> _MenuItemCache = this._MenuItemCache

		_MenuItemCache.StartUpdate()

		this.AddHeader("Audio/Sound settings can be found in the main game Options now.", 16, 15) //(String text, Single fontSize, Single marginBottom)
		StunShared.UI.UI_Cache`1<ProjectM.UI.DebugMenuItem> _MenuItemCache2 = this._MenuItemCache

		_MenuItemCache2.EndUpdate()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugMenuMapper
	System.Void InitTab_AI()
		StunShared.UI.UI_Cache`1<ProjectM.UI.DebugMenuItem> _MenuItemCache = this._MenuItemCache

		_MenuItemCache.StartUpdate()
		ulong local2 = 0

		this.AddHeader("General", 20, 20) //(String text, Single fontSize, Single marginBottom)
		UnityEngine.Events.UnityAction`1<System.Boolean> unityAction = new UnityEngine.Events.UnityAction`1<System.Boolean>()

		unityAction..ctor(this, {'DisableNpcs_OnValueChanged' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		System.Func`1<System.Boolean> func = new System.Func`1<System.Boolean>()

		func..ctor(this, {'GetDisableNpcsState' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		this.AddCheckBox("Disable NPCs", unityAction, func) //(String checkBoxText, UnityAction`1 onValueChanged, Func`1 getInitialValueFunc)
		UnityEngine.Events.UnityAction`1<System.Boolean> unityAction2 = new UnityEngine.Events.UnityAction`1<System.Boolean>()

		unityAction2..ctor(this, {'ShowAiStateInfo_OnValueChanged' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		System.Func`1<System.Boolean> func2 = new System.Func`1<System.Boolean>()

		func2..ctor(this, {'GetShowAiStateInfo' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		this.AddCheckBox("Show State Info", unityAction2, func2) //(String checkBoxText, UnityAction`1 onValueChanged, Func`1 getInitialValueFunc)
		UnityEngine.Events.UnityAction`1<System.Boolean> unityAction3 = new UnityEngine.Events.UnityAction`1<System.Boolean>()

		unityAction3..ctor(this, {'ShowAiPaths_OnValueChanged' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		System.Func`1<System.Boolean> func3 = new System.Func`1<System.Boolean>()

		func3..ctor(this, {'GetShowAiPaths' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		this.AddCheckBox("Show AI Paths", unityAction3, func3) //(String checkBoxText, UnityAction`1 onValueChanged, Func`1 getInitialValueFunc)
		UnityEngine.Events.UnityAction`1<System.Boolean> unityAction4 = new UnityEngine.Events.UnityAction`1<System.Boolean>()

		unityAction4..ctor(this, {'ShowWorldPaths_OnValueChanged' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		System.Func`1<System.Boolean> func4 = new System.Func`1<System.Boolean>()

		func4..ctor(this, {'GetShowWorldPaths' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		this.AddCheckBox("Show World Paths", unityAction4, func4) //(String checkBoxText, UnityAction`1 onValueChanged, Func`1 getInitialValueFunc)
		UnityEngine.Events.UnityAction`1<System.Boolean> unityAction5 = new UnityEngine.Events.UnityAction`1<System.Boolean>()

		unityAction5..ctor(this, {'ShowAiDistances_OnValueChanged' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		System.Func`1<System.Boolean> func5 = new System.Func`1<System.Boolean>()

		func5..ctor(this, {'GetShowAiDistances' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		this.AddCheckBox("Show Distances", unityAction5, func5) //(String checkBoxText, UnityAction`1 onValueChanged, Func`1 getInitialValueFunc)

		this.AddHeader("Aggro", 20, 20) //(String text, Single fontSize, Single marginBottom)
		UnityEngine.Events.UnityAction`1<System.Boolean> unityAction6 = new UnityEngine.Events.UnityAction`1<System.Boolean>()

		unityAction6..ctor(this, {'DisableAggro_OnValueChanged' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		System.Func`1<System.Boolean> func6 = new System.Func`1<System.Boolean>()

		func6..ctor(this, {'GetDisableAggroState' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		this.AddCheckBox("Disable Aggro", unityAction6, func6) //(String checkBoxText, UnityAction`1 onValueChanged, Func`1 getInitialValueFunc)
		UnityEngine.Events.UnityAction`1<System.Boolean> unityAction7 = new UnityEngine.Events.UnityAction`1<System.Boolean>()

		unityAction7..ctor(this, {'ShowAggro_OnValueChanged' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		System.Func`1<System.Boolean> func7 = new System.Func`1<System.Boolean>()

		func7..ctor(this, {'GetShowAggro' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		this.AddCheckBox("Show Aggro", unityAction7, func7) //(String checkBoxText, UnityAction`1 onValueChanged, Func`1 getInitialValueFunc)
		UnityEngine.Events.UnityAction`1<System.Boolean> unityAction8 = new UnityEngine.Events.UnityAction`1<System.Boolean>()

		unityAction8..ctor(this, {'ShowAlert_OnValueChanged' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		System.Func`1<System.Boolean> func8 = new System.Func`1<System.Boolean>()

		func8..ctor(this, {'GetShowAlert' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		this.AddCheckBox("Show Alert", unityAction8, func8) //(String checkBoxText, UnityAction`1 onValueChanged, Func`1 getInitialValueFunc)
		StunShared.UI.UI_Cache`1<ProjectM.UI.DebugMenuItem> _MenuItemCache2 = this._MenuItemCache

		_MenuItemCache2.EndUpdate()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugMenuMapper
	System.Void InitTab_HUD()
		StunShared.UI.UI_Cache`1<ProjectM.UI.DebugMenuItem> _MenuItemCache = this._MenuItemCache

		_MenuItemCache.StartUpdate()
		ulong local2 = 0

		this.AddHeader("HUD Elements", 20, 20) //(String text, Single fontSize, Single marginBottom)
		UnityEngine.Events.UnityAction`1<System.Boolean> unityAction = new UnityEngine.Events.UnityAction`1<System.Boolean>()

		unityAction..ctor(this, {'DebugView_OnValueChanged' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		System.Func`1<System.Boolean> func = new System.Func`1<System.Boolean>()

		func..ctor(this, {'GetDebugViewEnabled' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		this.AddCheckBox("Debug View", unityAction, func) //(String checkBoxText, UnityAction`1 onValueChanged, Func`1 getInitialValueFunc)
		UnityEngine.Events.UnityAction`1<System.Boolean> unityAction2 = new UnityEngine.Events.UnityAction`1<System.Boolean>()

		unityAction2..ctor(this, {'DisableHudElement_Logs_OnValueChanged' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		System.Func`1<System.Boolean> func2 = new System.Func`1<System.Boolean>()

		func2..ctor(this, {'GetHudState_Logs' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		this.AddCheckBox("Debug Logs", unityAction2, func2) //(String checkBoxText, UnityAction`1 onValueChanged, Func`1 getInitialValueFunc)
		UnityEngine.Events.UnityAction`1<System.Boolean> unityAction3 = new UnityEngine.Events.UnityAction`1<System.Boolean>()

		unityAction3..ctor(this, {'DisableHudElement_HUD_OnValueChanged' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		System.Func`1<System.Boolean> func3 = new System.Func`1<System.Boolean>()

		func3..ctor(this, {'GetHudState_HUD' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		this.AddCheckBox("Main HUD", unityAction3, func3) //(String checkBoxText, UnityAction`1 onValueChanged, Func`1 getInitialValueFunc)
		UnityEngine.Events.UnityAction`1<System.Boolean> unityAction4 = new UnityEngine.Events.UnityAction`1<System.Boolean>()

		unityAction4..ctor(this, {'DisableHudElement_CharacterHUDs_OnValueChanged' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		System.Func`1<System.Boolean> func4 = new System.Func`1<System.Boolean>()

		func4..ctor(this, {'GetHudState_CharacterHUDs' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		this.AddCheckBox("Character HUDs", unityAction4, func4) //(String checkBoxText, UnityAction`1 onValueChanged, Func`1 getInitialValueFunc)
		UnityEngine.Events.UnityAction`1<System.Boolean> unityAction5 = new UnityEngine.Events.UnityAction`1<System.Boolean>()

		unityAction5..ctor(this, {'DisableHudElement_Minimap_OnValueChanged' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		System.Func`1<System.Boolean> func5 = new System.Func`1<System.Boolean>()

		func5..ctor(this, {'GetHudState_Minimap' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		this.AddCheckBox("Minimap", unityAction5, func5) //(String checkBoxText, UnityAction`1 onValueChanged, Func`1 getInitialValueFunc)
		UnityEngine.Events.UnityAction`1<System.Boolean> unityAction6 = new UnityEngine.Events.UnityAction`1<System.Boolean>()

		unityAction6..ctor(this, {'DisableHudElement_EdgeIcons_OnValueChanged' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		System.Func`1<System.Boolean> func6 = new System.Func`1<System.Boolean>()

		func6..ctor(this, {'GetHudState_EdgeIcons' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		this.AddCheckBox("Edge Icons", unityAction6, func6) //(String checkBoxText, UnityAction`1 onValueChanged, Func`1 getInitialValueFunc)
		UnityEngine.Events.UnityAction`1<System.Boolean> unityAction7 = new UnityEngine.Events.UnityAction`1<System.Boolean>()

		unityAction7..ctor(this, {'DisableHudElement_Achievements_OnValueChanged' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		System.Func`1<System.Boolean> func7 = new System.Func`1<System.Boolean>()

		func7..ctor(this, {'GetHudState_Achievements' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		this.AddCheckBox("Journal", unityAction7, func7) //(String checkBoxText, UnityAction`1 onValueChanged, Func`1 getInitialValueFunc)
		UnityEngine.Events.UnityAction`1<System.Boolean> unityAction8 = new UnityEngine.Events.UnityAction`1<System.Boolean>()

		unityAction8..ctor(this, {'DisableHudElement_HudMenus_OnValueChanged' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		System.Func`1<System.Boolean> func8 = new System.Func`1<System.Boolean>()

		func8..ctor(this, {'GetHudState_HudMenus' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		this.AddCheckBox("Hud Menus", unityAction8, func8) //(String checkBoxText, UnityAction`1 onValueChanged, Func`1 getInitialValueFunc)
		UnityEngine.Events.UnityAction`1<System.Boolean> unityAction9 = new UnityEngine.Events.UnityAction`1<System.Boolean>()

		unityAction9..ctor(this, {'DisableHudElement_Clan_OnValueChanged' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		System.Func`1<System.Boolean> func9 = new System.Func`1<System.Boolean>()

		func9..ctor(this, {'GetHudState_Clan' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		this.AddCheckBox("Clan", unityAction9, func9) //(String checkBoxText, UnityAction`1 onValueChanged, Func`1 getInitialValueFunc)
		UnityEngine.Events.UnityAction`1<System.Boolean> unityAction10 = new UnityEngine.Events.UnityAction`1<System.Boolean>()

		unityAction10..ctor(this, {'DisableHudElement_Replay_OnValueChanged' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		System.Func`1<System.Boolean> func10 = new System.Func`1<System.Boolean>()

		func10..ctor(this, {'GetHudState_Replay' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		this.AddCheckBox("Replay (normally only shown when hovered, disabling this will cause it to never show)", unityAction10, func10) //(String checkBoxText, UnityAction`1 onValueChanged, Func`1 getInitialValueFunc)
		UnityEngine.Events.UnityAction`1<System.Boolean> unityAction11 = new UnityEngine.Events.UnityAction`1<System.Boolean>()

		unityAction11..ctor(this, {'DisableHudElement_SCT_OnValueChanged' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		System.Func`1<System.Boolean> func11 = new System.Func`1<System.Boolean>()

		func11..ctor(this, {'GetHudState_SCT' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		this.AddCheckBox("Scrolling Combat Text", unityAction11, func11) //(String checkBoxText, UnityAction`1 onValueChanged, Func`1 getInitialValueFunc)
		UnityEngine.Events.UnityAction`1<System.Boolean> unityAction12 = new UnityEngine.Events.UnityAction`1<System.Boolean>()

		unityAction12..ctor(this, {'DisableHudElement_MenuLinks_OnValueChanged' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		System.Func`1<System.Boolean> func12 = new System.Func`1<System.Boolean>()

		func12..ctor(this, {'GetHudState_MenuLinks' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		this.AddCheckBox("Menu Links", unityAction12, func12) //(String checkBoxText, UnityAction`1 onValueChanged, Func`1 getInitialValueFunc)
		UnityEngine.Events.UnityAction`1<System.Boolean> unityAction13 = new UnityEngine.Events.UnityAction`1<System.Boolean>()

		unityAction13..ctor(this, {'DisableHudElement_SpecialWakeupMenu_OnValueChanged' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		System.Func`1<System.Boolean> func13 = new System.Func`1<System.Boolean>()

		func13..ctor(this, {'GetHudState_SpecialWakeupText' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		this.AddCheckBox("Special Wakeup Menu Text", unityAction13, func13) //(String checkBoxText, UnityAction`1 onValueChanged, Func`1 getInitialValueFunc)
		UnityEngine.Events.UnityAction`1<System.Boolean> unityAction14 = new UnityEngine.Events.UnityAction`1<System.Boolean>()

		unityAction14..ctor(this, {'DisableHudElement_VersionData_OnValueChanged' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		System.Func`1<System.Boolean> func14 = new System.Func`1<System.Boolean>()

		func14..ctor(this, {'GetHudState_VersionData' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		this.AddCheckBox("Version Data Text", unityAction14, func14) //(String checkBoxText, UnityAction`1 onValueChanged, Func`1 getInitialValueFunc)

		this.AddHeader("Others", 20, 20) //(String text, Single fontSize, Single marginBottom)
		UnityEngine.Events.UnityAction`1<System.Boolean> unityAction15 = new UnityEngine.Events.UnityAction`1<System.Boolean>()

		unityAction15..ctor(this, {'DisableTutorial_OnValueChanged' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		System.Func`1<System.Boolean> func15 = new System.Func`1<System.Boolean>()

		func15..ctor(this, {'GetTutorialPopupDisabled' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		this.AddCheckBox("Disable Tutorial Popups", unityAction15, func15) //(String checkBoxText, UnityAction`1 onValueChanged, Func`1 getInitialValueFunc)
		StunShared.UI.UI_Cache`1<ProjectM.UI.DebugMenuItem> _MenuItemCache2 = this._MenuItemCache

		_MenuItemCache2.EndUpdate()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugMenuMapper
	System.Void InitTab_Progression()
		StunShared.UI.UI_Cache`1<ProjectM.UI.DebugMenuItem> _MenuItemCache = this._MenuItemCache

		_MenuItemCache.StartUpdate()
		ulong local2 = 0

		this.AddHeader("HUD Elements", 20, 20) //(String text, Single fontSize, Single marginBottom)
		UnityEngine.Events.UnityAction`1<System.Boolean> unityAction = new UnityEngine.Events.UnityAction`1<System.Boolean>()

		unityAction..ctor(this, {'AllProgressionUnlocked_OnValueChanged' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		System.Func`1<System.Boolean> func = new System.Func`1<System.Boolean>()

		func..ctor(this, {'GetAllProgressionUnlocked' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		this.AddCheckBox("Unlock All Progression", unityAction, func) //(String checkBoxText, UnityAction`1 onValueChanged, Func`1 getInitialValueFunc)
		UnityEngine.Events.UnityAction`1<System.Boolean> unityAction2 = new UnityEngine.Events.UnityAction`1<System.Boolean>()

		unityAction2..ctor(this, {'RevealMap_OnValueChanged' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		System.Func`1<System.Boolean> func2 = new System.Func`1<System.Boolean>()

		func2..ctor(this, {'GetRevealedMap' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		this.AddCheckBox("Reveal Map (Only client)", unityAction2, func2) //(String checkBoxText, UnityAction`1 onValueChanged, Func`1 getInitialValueFunc)

		this.AddHeader("V Blood", 20, 20) //(String text, Single fontSize, Single marginBottom)
		UnityEngine.Events.UnityAction unityAction3 = new UnityEngine.Events.UnityAction()

		unityAction3..ctor(this, {'UnlockVBloodAbilities_OnClick' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		this.AddButton("Unlock VBlood Abilities", unityAction3) //(String buttonText, UnityAction onButtonClick)
		UnityEngine.Events.UnityAction unityAction4 = new UnityEngine.Events.UnityAction()

		unityAction4..ctor(this, {'UnlockVBloodPassives_OnClick' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		this.AddButton("Unlock VBlood Passives", unityAction4) //(String buttonText, UnityAction onButtonClick)
		UnityEngine.Events.UnityAction unityAction5 = new UnityEngine.Events.UnityAction()

		unityAction5..ctor(this, {'UnlockVBloodShapeshifts_OnClick' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		this.AddButton("Unlock VBlood Shapeshifts", unityAction5) //(String buttonText, UnityAction onButtonClick)

		this.AddHeader("Tutorial", 20, 20) //(String text, Single fontSize, Single marginBottom)
		UnityEngine.Events.UnityAction unityAction6 = new UnityEngine.Events.UnityAction()

		unityAction6..ctor(this, {'ClearTutorialProgression_OnClick' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		this.AddButton("Clear Tutorial Progression", unityAction6) //(String buttonText, UnityAction onButtonClick)
		StunShared.UI.UI_Cache`1<ProjectM.UI.DebugMenuItem> _MenuItemCache2 = this._MenuItemCache

		_MenuItemCache2.EndUpdate()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugMenuMapper
	System.Void InitTab_BugReporting()
		StunShared.UI.UI_Cache`1<ProjectM.UI.DebugMenuItem> _MenuItemCache = this._MenuItemCache

		_MenuItemCache.StartUpdate()

		this.AddHeader("Bug Reporting", 20, 15) //(String text, Single fontSize, Single marginBottom)
		UnityEngine.Events.UnityAction unityAction = new UnityEngine.Events.UnityAction()

		unityAction..ctor(this, {'CopyPositionDump_OnClick' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		this.AddButton("Copy Position Dump", unityAction) //(String buttonText, UnityAction onButtonClick)
		UnityEngine.Events.UnityAction unityAction2 = new UnityEngine.Events.UnityAction()

		unityAction2..ctor(this, {'CopyDebugDump_OnClick' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		this.AddButton("Copy Debug Dump", unityAction2) //(String buttonText, UnityAction onButtonClick)
		UnityEngine.Events.UnityAction unityAction3 = new UnityEngine.Events.UnityAction()

		unityAction3..ctor(this, {'CreateDebugDump_OnClick' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		this.AddButton("Create DebugDump.txt", unityAction3) //(String buttonText, UnityAction onButtonClick)
		UnityEngine.Events.UnityAction unityAction4 = new UnityEngine.Events.UnityAction()

		unityAction4..ctor(this, {'CreatePerformanceDump_OnClick' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		this.AddButton("Create PerformanceDump.txt", unityAction4) //(String buttonText, UnityAction onButtonClick)

		this.AddHeader("Data Folders", 20, 15) //(String text, Single fontSize, Single marginBottom)
		UnityEngine.Events.UnityAction unityAction5 = new UnityEngine.Events.UnityAction()

		unityAction5..ctor(this, {'OpenCrashDumpFolder_OnClick' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		this.AddButton("Open Crash Dump Folder", unityAction5) //(String buttonText, UnityAction onButtonClick)
		UnityEngine.Events.UnityAction unityAction6 = new UnityEngine.Events.UnityAction()

		unityAction6..ctor(this, {'OpenLogsFolder_OnClick' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		this.AddButton("Open Log File Folder", unityAction6) //(String buttonText, UnityAction onButtonClick)
		StunShared.UI.UI_Cache`1<ProjectM.UI.DebugMenuItem> _MenuItemCache2 = this._MenuItemCache

		_MenuItemCache2.EndUpdate()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugMenuMapper
	System.Void InitTab_Build()
		StunShared.UI.UI_Cache`1<ProjectM.UI.DebugMenuItem> _MenuItemCache = this._MenuItemCache

		_MenuItemCache.StartUpdate()
		ulong local2 = 0

		this.AddHeader("Debug Building", 18, 20) //(String text, Single fontSize, Single marginBottom)
		UnityEngine.Events.UnityAction`1<System.Boolean> unityAction = new UnityEngine.Events.UnityAction`1<System.Boolean>()

		unityAction..ctor(this, {'BuildCosts_OnValueChanged' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		System.Func`1<System.Boolean> func = new System.Func`1<System.Boolean>()

		func..ctor(this, {'GetBuildCostsDisabled' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		this.AddCheckBox("Disable Build Cost", unityAction, func) //(String checkBoxText, UnityAction`1 onValueChanged, Func`1 getInitialValueFunc)
		UnityEngine.Events.UnityAction`1<System.Boolean> unityAction2 = new UnityEngine.Events.UnityAction`1<System.Boolean>()

		unityAction2..ctor(this, {'EnableBuildGridData_OnValueChanged' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		System.Func`1<System.Boolean> func2 = new System.Func`1<System.Boolean>()

		func2..ctor(this, {'GetShowBuildGridDataState' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		this.AddCheckBox("Enable Build Grid", unityAction2, func2) //(String checkBoxText, UnityAction`1 onValueChanged, Func`1 getInitialValueFunc)
		UnityEngine.Events.UnityAction`1<System.Boolean> unityAction3 = new UnityEngine.Events.UnityAction`1<System.Boolean>()

		unityAction3..ctor(this, {'BuildingEnableDebugging_OnValueChanged' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		System.Func`1<System.Boolean> func3 = new System.Func`1<System.Boolean>()

		func3..ctor(this, {'GetBuildingEnableDebugging' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		this.AddCheckBox("Enable Building Debugging", unityAction3, func3) //(String checkBoxText, UnityAction`1 onValueChanged, Func`1 getInitialValueFunc)
		UnityEngine.Events.UnityAction`1<System.Boolean> unityAction4 = new UnityEngine.Events.UnityAction`1<System.Boolean>()

		unityAction4..ctor(this, {'CastleHeartBloodEssenceDisabled_OnValueChanged' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		System.Func`1<System.Boolean> func4 = new System.Func`1<System.Boolean>()

		func4..ctor(this, {'GetCastleHeartBloodEssenceDisabled' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		this.AddCheckBox("Disable Castle Heart Blood Essence Requirement", unityAction4, func4) //(String checkBoxText, UnityAction`1 onValueChanged, Func`1 getInitialValueFunc)
		UnityEngine.Events.UnityAction`1<System.Boolean> unityAction5 = new UnityEngine.Events.UnityAction`1<System.Boolean>()

		unityAction5..ctor(this, {'CastleBuildingLimitsDisabled_OnValueChanged' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		System.Func`1<System.Boolean> func5 = new System.Func`1<System.Boolean>()

		func5..ctor(this, {'GetCastleBuildingLimitsDisabled' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		this.AddCheckBox("Disable Castle Building Limits", unityAction5, func5) //(String checkBoxText, UnityAction`1 onValueChanged, Func`1 getInitialValueFunc)

		this.AddHeader("Advanced Debug Building", 18, 5) //(String text, Single fontSize, Single marginBottom)

		this.AddHeader("(Don't touch unless you know what you're doing)", 14, 25) //(String text, Single fontSize, Single marginBottom)
		UnityEngine.Events.UnityAction`1<System.Boolean> unityAction6 = new UnityEngine.Events.UnityAction`1<System.Boolean>()

		unityAction6..ctor(this, {'BuildingPlacementRestrictionsDisabled_OnValueChanged' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		System.Func`1<System.Boolean> func6 = new System.Func`1<System.Boolean>()

		func6..ctor(this, {'GetPlacementRestrictionsDisabled' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		this.AddCheckBox("Disable Placement Restrictions (breaks castle building)", unityAction6, func6) //(String checkBoxText, UnityAction`1 onValueChanged, Func`1 getInitialValueFunc)
		UnityEngine.Events.UnityAction`1<System.Boolean> unityAction7 = new UnityEngine.Events.UnityAction`1<System.Boolean>()

		unityAction7..ctor(this, {'BuildingAreaRestrictionDisabled_OnValueChanged' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		System.Func`1<System.Boolean> func7 = new System.Func`1<System.Boolean>()

		func7..ctor(this, {'GetBuildingAreaRestrictionDisabled' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		this.AddCheckBox("Disable Building Area Restriction", unityAction7, func7) //(String checkBoxText, UnityAction`1 onValueChanged, Func`1 getInitialValueFunc)
		UnityEngine.Events.UnityAction`1<System.Boolean> unityAction8 = new UnityEngine.Events.UnityAction`1<System.Boolean>()

		unityAction8..ctor(this, {'BuildingFloorTerritoryDisabled_OnValueChanged' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		System.Func`1<System.Boolean> func8 = new System.Func`1<System.Boolean>()

		func8..ctor(this, {'GetBuildingFloorTerritoryDisabled' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		this.AddCheckBox("Disable Floor Territory / CastleHeart Restrictions", unityAction8, func8) //(String checkBoxText, UnityAction`1 onValueChanged, Func`1 getInitialValueFunc)

		this.AddHeader("Disclaimer: These advanced settings give you freedom when building, such as the ability to place objects inside of each other and to build in restricted areas. But they also cause side-effects such as trees growing indoors, workstations not working, objects not being connected to the blood fountain etc", 14, 25) //(String text, Single fontSize, Single marginBottom)
		StunShared.UI.UI_Cache`1<ProjectM.UI.DebugMenuItem> _MenuItemCache2 = this._MenuItemCache

		_MenuItemCache2.EndUpdate()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugMenuMapper
	System.Void InitTab_Other()
		StunShared.UI.UI_Cache`1<ProjectM.UI.DebugMenuItem> _MenuItemCache = this._MenuItemCache

		_MenuItemCache.StartUpdate()
		ulong local2 = 0

		this.AddHeader("Misc", 18, 20) //(String text, Single fontSize, Single marginBottom)
		UnityEngine.Events.UnityAction`1<System.Boolean> unityAction = new UnityEngine.Events.UnityAction`1<System.Boolean>()

		unityAction..ctor(this, {'HighCastleRoofsEnabled_OnValueChanged' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		System.Func`1<System.Boolean> func = new System.Func`1<System.Boolean>()

		func..ctor(this, {'GetHighCastleRoofsEnabled' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		this.AddCheckBox("High Castle Roofs", unityAction, func) //(String checkBoxText, UnityAction`1 onValueChanged, Func`1 getInitialValueFunc)
		UnityEngine.Events.UnityAction`1<System.Boolean> unityAction2 = new UnityEngine.Events.UnityAction`1<System.Boolean>()

		unityAction2..ctor(this, {'LinnCastleRoofsEnabled_OnValueChanged' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		System.Func`1<System.Boolean> func2 = new System.Func`1<System.Boolean>()

		func2..ctor(this, {'GetLinnCastleRoofsEnabled' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		this.AddCheckBox("Linn's Custom Castle Roofs", unityAction2, func2) //(String checkBoxText, UnityAction`1 onValueChanged, Func`1 getInitialValueFunc)

		this.AddHeader("Debug Visuals", 18, 20) //(String text, Single fontSize, Single marginBottom)
		UnityEngine.Events.UnityAction`1<System.Boolean> unityAction3 = new UnityEngine.Events.UnityAction`1<System.Boolean>()

		unityAction3..ctor(this, {'ShowCollision_OnValueChanged' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		System.Func`1<System.Boolean> func3 = new System.Func`1<System.Boolean>()

		func3..ctor(this, {'GetShowCollisionState' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		this.AddCheckBox("Show Collision", unityAction3, func3) //(String checkBoxText, UnityAction`1 onValueChanged, Func`1 getInitialValueFunc)
		UnityEngine.Events.UnityAction`1<System.Boolean> unityAction4 = new UnityEngine.Events.UnityAction`1<System.Boolean>()

		unityAction4..ctor(this, {'ShowPlacement_OnValueChanged' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		System.Func`1<System.Boolean> func4 = new System.Func`1<System.Boolean>()

		func4..ctor(this, {'GetShowPlacementState' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		this.AddCheckBox("Show Placement", unityAction4, func4) //(String checkBoxText, UnityAction`1 onValueChanged, Func`1 getInitialValueFunc)
		UnityEngine.Events.UnityAction`1<System.Boolean> unityAction5 = new UnityEngine.Events.UnityAction`1<System.Boolean>()

		unityAction5..ctor(this, {'ShowPhysicsColliders_OnValueChanged' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		System.Func`1<System.Boolean> func5 = new System.Func`1<System.Boolean>()

		func5..ctor(this, {'GetPhysicsCollidersState' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		this.AddCheckBox("Show Physics Colliders", unityAction5, func5) //(String checkBoxText, UnityAction`1 onValueChanged, Func`1 getInitialValueFunc)
		UnityEngine.Events.UnityAction`1<System.Boolean> unityAction6 = new UnityEngine.Events.UnityAction`1<System.Boolean>()

		unityAction6..ctor(this, {'ShowFluffData_OnValueChanged' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		System.Func`1<System.Boolean> func6 = new System.Func`1<System.Boolean>()

		func6..ctor(this, {'GetShowFluffDataState' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		this.AddCheckBox("Show Fluff Allowance", unityAction6, func6) //(String checkBoxText, UnityAction`1 onValueChanged, Func`1 getInitialValueFunc)
		UnityEngine.Events.UnityAction`1<System.Boolean> unityAction7 = new UnityEngine.Events.UnityAction`1<System.Boolean>()

		unityAction7..ctor(this, {'ShowGameplayHeightData_OnValueChanged' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		System.Func`1<System.Boolean> func7 = new System.Func`1<System.Boolean>()

		func7..ctor(this, {'GetShowGameplayHeightDataState' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		this.AddCheckBox("Show Gameplay Heights", unityAction7, func7) //(String checkBoxText, UnityAction`1 onValueChanged, Func`1 getInitialValueFunc)
		UnityEngine.Events.UnityAction`1<System.Boolean> unityAction8 = new UnityEngine.Events.UnityAction`1<System.Boolean>()

		unityAction8..ctor(this, {'ShowGameplayBaseHeightData_OnValueChanged' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		System.Func`1<System.Boolean> func8 = new System.Func`1<System.Boolean>()

		func8..ctor(this, {'GetShowGameplayBaseHeightDataState' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		this.AddCheckBox("Show Gameplay Base Heights", unityAction8, func8) //(String checkBoxText, UnityAction`1 onValueChanged, Func`1 getInitialValueFunc)
		UnityEngine.Events.UnityAction`1<System.Boolean> unityAction9 = new UnityEngine.Events.UnityAction`1<System.Boolean>()

		unityAction9..ctor(this, {'ShowTerrainHeightData_OnValueChanged' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		System.Func`1<System.Boolean> func9 = new System.Func`1<System.Boolean>()

		func9..ctor(this, {'GetShowTerrainHeightDataState' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		this.AddCheckBox("Show Terrain Heights", unityAction9, func9) //(String checkBoxText, UnityAction`1 onValueChanged, Func`1 getInitialValueFunc)
		UnityEngine.Events.UnityAction`1<System.Boolean> unityAction10 = new UnityEngine.Events.UnityAction`1<System.Boolean>()

		unityAction10..ctor(this, {'ShowTerrainBaseHeightData_OnValueChanged' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		System.Func`1<System.Boolean> func10 = new System.Func`1<System.Boolean>()

		func10..ctor(this, {'GetShowTerrainBaseHeightDataState' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		this.AddCheckBox("Show Terrain Base Heights", unityAction10, func10) //(String checkBoxText, UnityAction`1 onValueChanged, Func`1 getInitialValueFunc)
		UnityEngine.Events.UnityAction`1<System.Boolean> unityAction11 = new UnityEngine.Events.UnityAction`1<System.Boolean>()

		unityAction11..ctor(this, {'ShowControllableAreas_OnValueChanged' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		System.Func`1<System.Boolean> func11 = new System.Func`1<System.Boolean>()

		func11..ctor(this, {'GetShowControllableAreasState' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		this.AddCheckBox("Show Controllable Areas", unityAction11, func11) //(String checkBoxText, UnityAction`1 onValueChanged, Func`1 getInitialValueFunc)
		StunShared.UI.UI_Cache`1<ProjectM.UI.DebugMenuItem> _MenuItemCache2 = this._MenuItemCache

		_MenuItemCache2.EndUpdate()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugMenuMapper
	System.Void AddSpacing(System.Single height)
		StunShared.UI.UI_Cache`1<ProjectM.UI.DebugMenuItem> _MenuItemCache = this._MenuItemCache

		System.Boolean element = _MenuItemCache.GetElement()

		local2.SetHeight(height) //(Single height)

		local2.DisableAllSections()
		  = local2.

		UnityEngine.GameObject gameObject = local2.gameObject
		ulong local11 = 0

		gameObject.SetActive(local11) //(Boolean value)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugMenuMapper
	System.Void AddHeader(System.String text, System.Single fontSize, System.Single marginBottom)
		StunShared.UI.UI_Cache`1<ProjectM.UI.DebugMenuItem> _MenuItemCache = this._MenuItemCache

		System.Boolean element = _MenuItemCache.GetElement()
		  = local4.

		local4.DisableAllSections()

		local4.SetActive(True) //(Boolean value)
		  = local4.

		UnityEngine.GameObject gameObject = local4.gameObject
		ulong local13 = 0

		gameObject.SetActive(local13) //(Boolean value)
		  = local4.

		[instruction error - managed method being called is null]
		  = local4.

		gameObject.fontSize = fontSize

		local4.SetHeight(fontSize) //(Single height)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugMenuMapper
	System.Void AddInputField(System.String headerText, UnityEngine.Events.UnityAction`1<System.String> onInputSubmitted, System.Func`1<System.String> getInitialValueFunc, TMPro.TMP_InputField/ContentType contentType, System.String placeholderText)
		StunShared.UI.UI_Cache`1<ProjectM.UI.DebugMenuItem> _MenuItemCache = this._MenuItemCache

		System.Boolean element = _MenuItemCache.GetElement()

		local6.InitInputField()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugMenuMapper
	System.Void AddButton(System.String buttonText, UnityEngine.Events.UnityAction onButtonClick)
		StunShared.UI.UI_Cache`1<ProjectM.UI.DebugMenuItem> _MenuItemCache = this._MenuItemCache

		System.Boolean element = _MenuItemCache.GetElement()

		local3.SetHeight(52) //(Single height)
		  = local3.

		local3.DisableAllSections()

		local3.SetActive(True) //(Boolean value)
		  = local3.

		UnityEngine.GameObject gameObject = local3.gameObject
		ulong local13 = 0

		gameObject.SetActive(local13) //(Boolean value)
		  = local3.

		[instruction error - managed method being called is null]
		  = local3.
		  = gameObject.

		gameObject.RemoveAllListeners()
		  = local3.
		  = gameObject.

		gameObject.AddListener(onButtonClick) //(UnityAction call)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugMenuMapper
	System.Void AddButton(System.String headerText, System.String buttonText, UnityEngine.Events.UnityAction onButtonClick)
		StunShared.UI.UI_Cache`1<ProjectM.UI.DebugMenuItem> _MenuItemCache = this._MenuItemCache

		System.Boolean element = _MenuItemCache.GetElement()

		local4.SetDefaultHeight()
		  = local4.

		local4.DisableAllSections()

		local4.SetActive(True) //(Boolean value)
		  = local4.

		UnityEngine.GameObject gameObject = local4.gameObject

		gameObject.SetActive(True) //(Boolean value)
		  = local4.

		[instruction error - managed method being called is null]
		  = local4.

		gameObject.fontSize = 18
		  = local4.

		[instruction error - managed method being called is null]
		  = local4.
		  = gameObject.

		gameObject.RemoveAllListeners()
		  = local4.
		  = gameObject.

		gameObject.AddListener(onButtonClick) //(UnityAction call)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugMenuMapper
	System.Void AddSlider(System.String headerText, System.Single minValue, System.Single maxValue, System.Single initialValue, UnityEngine.Events.UnityAction`1<System.Single> onValueChanged)
		StunShared.UI.UI_Cache`1<ProjectM.UI.DebugMenuItem> _MenuItemCache = this._MenuItemCache

		System.Boolean element = _MenuItemCache.GetElement()

		local6.SetDefaultHeight()
		  = local6.

		local6.DisableAllSections()

		local6.SetActive(True) //(Boolean value)
		  = local6.

		UnityEngine.GameObject gameObject = local6.gameObject

		gameObject.SetActive(True) //(Boolean value)
		  = local6.

		[instruction error - managed method being called is null]
		  = local6.

		gameObject.fontSize = 18
		  = local6.
		  = gameObject.

		gameObject.RemoveAllListeners()
		  = local6.
		  = gameObject.

		gameObject.AddListener()
		  = local6.

		gameObject.minValue = minValue
		  = local6.
		minValue = maxValue

		gameObject.maxValue = minValue
		  = local6.

		[instruction error - managed method being called is null]
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugMenuMapper
	System.Void AddCheckBox(System.String headerText, System.String checkBoxText, UnityEngine.Events.UnityAction`1<System.Boolean> onValueChanged, System.Func`1<System.Boolean> getInitialValue)
		StunShared.UI.UI_Cache`1<ProjectM.UI.DebugMenuItem> _MenuItemCache = this._MenuItemCache

		System.Boolean element = _MenuItemCache.GetElement()

		local5.InitCheckBox()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugMenuMapper
	System.Void AddCheckBox(System.String checkBoxText, UnityEngine.Events.UnityAction`1<System.Boolean> onValueChanged, System.Func`1<System.Boolean> getInitialValueFunc)
		StunShared.UI.UI_Cache`1<ProjectM.UI.DebugMenuItem> _MenuItemCache = this._MenuItemCache

		System.Boolean element = _MenuItemCache.GetElement()

		local4.SetHeight(30) //(Single height)
		  = local4.

		local4.DisableAllSections()

		local4.SetActive(True) //(Boolean value)
		  = local4.

		UnityEngine.GameObject gameObject = local4.gameObject
		ulong local14 = 0

		gameObject.SetActive(local14) //(Boolean value)
		  = local4.

		[instruction error - managed method being called is null]

		if (getInitialValueFunc != 0)

		    System.Boolean boolean = getInitialValueFunc.Invoke()
		else
		    ulong local16 = 0
		endif
        
		  = local4.
		//UNKNOWN CLASS OFFSET READ HERE
		. = 0
		  = local4.

		gameObject.SetIsOnWithoutNotify(local16) //(Boolean value)
		  = local4.
		  = local4.
		//UNKNOWN CLASS OFFSET READ HERE

		gameObject.RemoveAllListeners()
		  = local4.
		  = gameObject.

		gameObject.AddListener(onValueChanged) //(UnityAction`1 call)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugMenuMapper
	ProjectM.UI.DebugMenu GetDebugMenu()
		ProjectM.UI.DebugMenuMapper/<>c__DisplayClass41_0 enumeratorInstance = new ProjectM.UI.DebugMenuMapper/<>c__DisplayClass41_0()

		enumeratorInstance..ctor()
		enumeratorInstance.returnValue = 0

		Unity.Entities.EntityQueryBuilder entities = .Entities
		  = entities.
		  = entities.
		  = entities.
		  = entities.
		System.Int32 112 = 112

		..ctor(enumeratorInstance, {'<GetDebugMenu>b__0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		.ForEach<ProjectM.UI.DebugMenu>()
		ProjectM.UI.DebugMenu returnValue = enumeratorInstance.returnValue
		return returnValue
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugMenuMapper
	System.String GetLocalPlayerTeamIdString()
		ProjectM.UI.DebugMenuMapper/<>c__DisplayClass43_0 enumeratorInstance = new ProjectM.UI.DebugMenuMapper/<>c__DisplayClass43_0()

		enumeratorInstance..ctor()
		enumeratorInstance.<>4__this = this
		enumeratorInstance.teamId = 0

		Unity.Entities.EntityQueryBuilder entities = .Entities
		System.Int32 112 = 112
		  = entities.
		  = entities.
		  = entities.
		  = entities.

		..ctor(enumeratorInstance, {'<GetLocalPlayerTeamId>b__0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		.ForEach<ProjectM.Network.LocalUser, ProjectM.Controller>()
		System.Int32 teamId = enumeratorInstance.teamId

		System.String string = .ToString()
		return string
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugMenuMapper
	System.Int32 GetLocalPlayerTeamId()
		ProjectM.UI.DebugMenuMapper/<>c__DisplayClass43_0 enumeratorInstance = new ProjectM.UI.DebugMenuMapper/<>c__DisplayClass43_0()

		enumeratorInstance..ctor()
		enumeratorInstance.<>4__this = this
		enumeratorInstance.teamId = 0

		Unity.Entities.EntityQueryBuilder entities = .Entities
		System.Int32 112 = 112
		  = entities.
		  = entities.
		  = entities.
		  = entities.

		..ctor(enumeratorInstance, {'<GetLocalPlayerTeamId>b__0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		.ForEach<ProjectM.Network.LocalUser, ProjectM.Controller>()
		System.Int32 teamId = enumeratorInstance.teamId
		return teamId
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugMenuMapper
	System.Boolean TryGetLocalUser(Unity.Entities.Entity& entity)
		. = 18446744073709551614
		ulong local2 = 0
		ulong local3 = 0
		System.Int32 1 = 1
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[0]

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'LocalUser' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.op_Implicit(typeFromHandle) //(Type type)
		local4[0] = componentType

		[instruction error - managed method being called is null]

		System.Int32 int32 = .CalculateEntityCount()

		if (int32 != 0)
		    System.Int32 3 = 3

		    Unity.Collections.NativeArray`1<Unity.Entities.Entity> nativeArray = .ToEntityArray()
		    entity.Index = constant23
		    throw new System.MissingMethodException()

		    if (constant24 != 0)
                goto INSN_181430604
            endif
		    return True
		endif
        
		ulong local17 = 0
		entity.Index = local17
		throw new System.NullReferenceException()

		INSN_181430604:



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugMenuMapper
	System.Boolean GetTabElement(ProjectM.UI.DebugMenuItem& element)
		StunShared.UI.UI_Cache`1<ProjectM.UI.DebugMenuItem> _MenuItemCache = this._MenuItemCache

		System.Boolean element = _MenuItemCache.GetElement()
		return element
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugMenuMapper
	System.Void TeamId_OnInputSubmitted(System.String input)

		if (input != 0)

		    System.String string = input.Trim()

		    System.Boolean boolean = System.Int32.TryParse()

		    if (boolean != False)

		        if (local2 <= 254)

		            System.String string2 = .ToString()

		            System.String string3 = System.String.Concat("SetPlayerTeam", " ", string2) //(String str0, String str1, String str2)
		            ulong local13 = 0

		            local2.TryCommand(string3, local13) //(String text, Boolean showInConsole)
		            return
		        endif
                

		        Engine.Console.StunConsole.Write("Invalid TeamId!") //(String message)
		    endif
            
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugMenuMapper
	System.Void ShowCollision_OnValueChanged(System.Boolean state)
		Engine.Console.PublicInterface.ConsoleCommandHandler Commands = Engine.Console.StunConsole.<Commands>k__BackingField

		System.String string = .ToString()

		System.String string2 = System.String.Concat("showcollision", " ", string) //(String str0, String str1, String str2)
		ulong local8 = 0

		Commands.TryCommand(string2, local8) //(String text, Boolean showInConsole)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugMenuMapper
	System.Void ShowPlacement_OnValueChanged(System.Boolean state)
		Engine.Console.PublicInterface.ConsoleCommandHandler Commands = Engine.Console.StunConsole.<Commands>k__BackingField

		System.String string = .ToString()

		System.String string2 = System.String.Concat("showplacement", " ", string) //(String str0, String str1, String str2)
		ulong local8 = 0

		Commands.TryCommand(string2, local8) //(String text, Boolean showInConsole)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugMenuMapper
	System.Void ShowLineOfSight_OnValueChanged(System.Boolean state)

		if (state == False)
		    Engine.Console.PublicInterface.ConsoleCommandHandler Commands = Engine.Console.StunConsole.<Commands>k__BackingField

		    System.String string = System.String.Concat("showlineofsight", " 0") //(String str0, String str1)
		    ulong local6 = 0

		    Commands.TryCommand(string, local6) //(String text, Boolean showInConsole)
		    return
		endif
        
		Engine.Console.PublicInterface.ConsoleCommandHandler Commands2 = Engine.Console.StunConsole.<Commands>k__BackingField
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugMenuMapper
	System.Boolean GetShowCollisionState()
		ulong local1 = 0

		System.Boolean boolean = this.TryGetLocalUser(local1) //(Entity& entity)

		if (boolean == False)
		    return boolean
		endif
        

		Unity.Entities.EntityManager entityManager = base.EntityManager

		System.Boolean boolean2 = .HasComponent<ProjectM.ShowTileCollision>(local1) //(Entity entity)
		return boolean2



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugMenuMapper
	System.Boolean GetShowPlacementState()
		ulong local1 = 0

		System.Boolean boolean = this.TryGetLocalUser(local1) //(Entity& entity)

		if (boolean == False)
		    return boolean
		endif
        

		Unity.Entities.EntityManager entityManager = base.EntityManager

		System.Boolean boolean2 = .HasComponent<ProjectM.ShowTilePlacement>(local1) //(Entity entity)
		return boolean2



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugMenuMapper
	System.Void TakeControl_OnButtonClick()
		Engine.Console.PublicInterface.ConsoleCommandHandler Commands = Engine.Console.StunConsole.<Commands>k__BackingField
		ulong local3 = 0

		Commands.TryCommand("takecontrolofclosest", local3) //(String text, Boolean showInConsole)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugMenuMapper
	System.Void ShowPhysicsColliders_OnValueChanged(System.Boolean state)

		if (state == False)
		    Engine.Console.PublicInterface.ConsoleCommandHandler Commands = Engine.Console.StunConsole.<Commands>k__BackingField
		    ulong local4 = 0

		    Commands.TryCommand("showphysicscolliders 0", local4) //(String text, Boolean showInConsole)
		    return
		endif
        
		Engine.Console.PublicInterface.ConsoleCommandHandler Commands2 = Engine.Console.StunConsole.<Commands>k__BackingField
		ulong local7 = 0

		Commands2.TryCommand("showphysicscolliders all", local7) //(String text, Boolean showInConsole)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugMenuMapper
	System.Boolean GetPhysicsCollidersState()

		Unity.Entities.EntityManager entityManager = base.EntityManager

		SingletonAccessor`1<T> singletonAccessor = SingletonAccessor`1.Create()

		System.Boolean boolean = .HasSingleton()

		.Dispose()

		if (constant11 == 0)
		    return boolean
		endif
        



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugMenuMapper
	System.Void HighCastleRoofsEnabled_OnValueChanged(System.Boolean state)
		Engine.Console.PublicInterface.ConsoleCommandHandler Commands = Engine.Console.StunConsole.<Commands>k__BackingField

		System.String string = .ToString()

		System.String string2 = System.String.Concat("HighCastleRoofs ", string) //(String str0, String str1)
		ulong local8 = 0

		Commands.TryCommand(string2, local8) //(String text, Boolean showInConsole)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugMenuMapper
	System.Void LinnCastleRoofsEnabled_OnValueChanged(System.Boolean state)
		Engine.Console.PublicInterface.ConsoleCommandHandler Commands = Engine.Console.StunConsole.<Commands>k__BackingField

		System.String string = .ToString()

		System.String string2 = System.String.Concat("LinnCastleRoofs ", string) //(String str0, String str1)
		ulong local8 = 0

		Commands.TryCommand(string2, local8) //(String text, Boolean showInConsole)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugMenuMapper
	System.Void ShowFluffData_OnValueChanged(System.Boolean state)
		Engine.Console.PublicInterface.ConsoleCommandHandler Commands = Engine.Console.StunConsole.<Commands>k__BackingField

		System.String string = .ToString()

		System.String string2 = System.String.Concat("showsurfacefluff ", string) //(String str0, String str1)
		ulong local8 = 0

		Commands.TryCommand(string2, local8) //(String text, Boolean showInConsole)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugMenuMapper
	System.Boolean GetShowFluffDataState()
		ulong local1 = 0

		System.Boolean boolean = this.TryGetLocalUser(local1) //(Entity& entity)

		if (boolean == False)
		    return boolean
		endif
        

		Unity.Entities.EntityManager entityManager = base.EntityManager

		System.Boolean boolean2 = .HasComponent<ProjectM.Terrain.ShowSurfaceFluffDebug>(local1) //(Entity entity)
		return boolean2



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugMenuMapper
	System.Void EnableBuildGridData_OnValueChanged(System.Boolean state)
		Engine.Console.PublicInterface.ConsoleCommandHandler Commands = Engine.Console.StunConsole.<Commands>k__BackingField

		System.String string = .ToString()

		System.String string2 = System.String.Concat("enablebuildgrid ", string) //(String str0, String str1)
		ulong local8 = 0

		Commands.TryCommand(string2, local8) //(String text, Boolean showInConsole)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugMenuMapper
	System.Boolean GetShowTerrainHeightDataState()
		ulong local1 = 0

		System.Boolean boolean = this.TryGetLocalUser(local1) //(Entity& entity)

		if (boolean != False)

		    Unity.Entities.EntityManager entityManager = base.EntityManager

		    System.Boolean boolean2 = .HasComponent<ProjectM.Terrain.ShowTileHeightsDebug>(local1) //(Entity entity)

		    if (boolean2 != False)
                goto INSN_18142A1A2
            endif
		endif
        
		ulong local7 = 0
		return local7

		INSN_18142A1A2:

		Unity.Entities.EntityManager entityManager2 = base.EntityManager

		ProjectM.Terrain.ShowTileHeightsDebug componentData = .GetComponentData<ProjectM.Terrain.ShowTileHeightsDebug>()
		System.Boolean local12 =  == 0
		return local12



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugMenuMapper
	System.Void ShowGameplayHeightData_OnValueChanged(System.Boolean state)
		Engine.Console.PublicInterface.ConsoleCommandHandler Commands = Engine.Console.StunConsole.<Commands>k__BackingField

		System.String string = .ToString()

		System.String string2 = System.String.Concat("ShowGameplayHeights ", string) //(String str0, String str1)
		ulong local8 = 0

		Commands.TryCommand(string2, local8) //(String text, Boolean showInConsole)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugMenuMapper
	System.Boolean GetShowGameplayHeightDataState()
		ulong local1 = 0

		System.Boolean boolean = this.TryGetLocalUser(local1) //(Entity& entity)

		if (boolean != False)

		    Unity.Entities.EntityManager entityManager = base.EntityManager

		    System.Boolean boolean2 = .HasComponent<ProjectM.Terrain.ShowTileHeightsDebug>(local1) //(Entity entity)

		    if (boolean2 != False)
                goto INSN_181429F82
            endif
		endif
        
		ulong local7 = 0
		return local7

		INSN_181429F82:

		Unity.Entities.EntityManager entityManager2 = base.EntityManager

		ProjectM.Terrain.ShowTileHeightsDebug componentData = .GetComponentData<ProjectM.Terrain.ShowTileHeightsDebug>()
		System.Boolean local12 =  == 1
		return local12



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugMenuMapper
	System.Void ShowTerrainBaseHeightData_OnValueChanged(System.Boolean state)
		Engine.Console.PublicInterface.ConsoleCommandHandler Commands = Engine.Console.StunConsole.<Commands>k__BackingField

		System.String string = .ToString()

		System.String string2 = System.String.Concat("ShowTerrainBaseHeights ", string) //(String str0, String str1)
		ulong local8 = 0

		Commands.TryCommand(string2, local8) //(String text, Boolean showInConsole)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugMenuMapper
	System.Boolean GetShowTerrainBaseHeightDataState()
		ulong local1 = 0

		System.Boolean boolean = this.TryGetLocalUser(local1) //(Entity& entity)

		if (boolean != False)

		    Unity.Entities.EntityManager entityManager = base.EntityManager

		    System.Boolean boolean2 = .HasComponent<ProjectM.Terrain.ShowTileHeightsDebug>(local1) //(Entity entity)

		    if (boolean2 != False)
                goto INSN_18142A0D2
            endif
		endif
        
		ulong local7 = 0
		return local7

		INSN_18142A0D2:

		Unity.Entities.EntityManager entityManager2 = base.EntityManager

		ProjectM.Terrain.ShowTileHeightsDebug componentData = .GetComponentData<ProjectM.Terrain.ShowTileHeightsDebug>()
		System.Boolean local12 =  == 2
		return local12



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugMenuMapper
	System.Void ShowGameplayBaseHeightData_OnValueChanged(System.Boolean state)
		Engine.Console.PublicInterface.ConsoleCommandHandler Commands = Engine.Console.StunConsole.<Commands>k__BackingField

		System.String string = .ToString()

		System.String string2 = System.String.Concat("ShowGameplayBaseHeights ", string) //(String str0, String str1)
		ulong local8 = 0

		Commands.TryCommand(string2, local8) //(String text, Boolean showInConsole)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugMenuMapper
	System.Boolean GetShowGameplayBaseHeightDataState()
		ulong local1 = 0

		System.Boolean boolean = this.TryGetLocalUser(local1) //(Entity& entity)

		if (boolean != False)

		    Unity.Entities.EntityManager entityManager = base.EntityManager

		    System.Boolean boolean2 = .HasComponent<ProjectM.Terrain.ShowTileHeightsDebug>(local1) //(Entity entity)

		    if (boolean2 != False)
                goto INSN_181429EB2
            endif
		endif
        
		ulong local7 = 0
		return local7

		INSN_181429EB2:

		Unity.Entities.EntityManager entityManager2 = base.EntityManager

		ProjectM.Terrain.ShowTileHeightsDebug componentData = .GetComponentData<ProjectM.Terrain.ShowTileHeightsDebug>()
		System.Boolean local12 =  == 3
		return local12



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugMenuMapper
	System.Void ShowControllableAreas_OnValueChanged(System.Boolean state)
		Engine.Console.PublicInterface.ConsoleCommandHandler Commands = Engine.Console.StunConsole.<Commands>k__BackingField

		System.String string = .ToString()

		System.String string2 = System.String.Concat("ShowControllableAreas ", string) //(String str0, String str1)
		ulong local8 = 0

		Commands.TryCommand(string2, local8) //(String text, Boolean showInConsole)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugMenuMapper
	System.Boolean GetShowControllableAreasState()
		ulong local1 = 0

		System.Boolean boolean = this.TryGetLocalUser(local1) //(Entity& entity)

		if (boolean == False)
		    return boolean
		endif
        

		Unity.Entities.EntityManager entityManager = base.EntityManager

		System.Boolean boolean2 = .HasComponent<ProjectM.Terrain.ShowControllableAreaGrid>(local1) //(Entity entity)
		return boolean2



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugMenuMapper
	System.Boolean GetLineOfSightState()

		System.Boolean boolean = ProjectM.ClientDebugSettingsSystem.TryGetSettings()

		if (boolean == False)
		    return boolean
		endif
        
		  = local2.
		return local2
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugMenuMapper
	System.Void SetLineOfSight_OnValueChanged(System.Boolean state)
		Engine.Console.PublicInterface.ConsoleCommandHandler Commands = Engine.Console.StunConsole.<Commands>k__BackingField

		System.String string = .ToString()

		System.String string2 = System.String.Concat("lineofsight ", string) //(String str0, String str1)
		ulong local8 = 0

		Commands.TryCommand(string2, local8) //(String text, Boolean showInConsole)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugMenuMapper
	System.Boolean GetEnableFluffState()
		ulong local2 = 0

		System.Int32 int = UnityEngine.PlayerPrefs.GetInt("Settings.Graphics.DeleteFluff", local2) //(String key, Int32 defaultValue)
		ulong local5 = 0

		System.Int32 int2 = UnityEngine.PlayerPrefs.GetInt("Settings.Graphics.DisableFluff", local5) //(String key, Int32 defaultValue)
		System.Boolean local7 = int2 != 1
		System.Boolean local8 = int != 1
		return local7



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugMenuMapper
	System.Void EnableFluff_OnValueChanged(System.Boolean state)

		if (state == False)
		    Engine.Console.PublicInterface.ConsoleCommandHandler Commands = Engine.Console.StunConsole.<Commands>k__BackingField
		    ulong local4 = 0

		    Commands.TryCommand("fluffenabled false false", local4) //(String text, Boolean showInConsole)
		    return
		endif
        
		Engine.Console.PublicInterface.ConsoleCommandHandler Commands2 = Engine.Console.StunConsole.<Commands>k__BackingField
		ulong local7 = 0

		Commands2.TryCommand("fluffenabled true true", local7) //(String text, Boolean showInConsole)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugMenuMapper
	System.Void UnloadClientChunks_OnButtonClick()
		Engine.Console.PublicInterface.ConsoleCommandHandler Commands = Engine.Console.StunConsole.<Commands>k__BackingField

		Commands.TryCommand("unloadchunk all client", True) //(String text, Boolean showInConsole)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugMenuMapper
	System.Boolean GetFadeOutEnabledState()
		ulong local2 = 0

		System.Int32 int = UnityEngine.PlayerPrefs.GetInt("fadeoutmode", local2) //(String key, Int32 defaultValue)
		System.Boolean local4 = int != 2
		return local4



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugMenuMapper
	System.Void FadeOutEnabled_OnValueChanged(System.Boolean state)

		if (state == False)
		    Engine.Console.PublicInterface.ConsoleCommandHandler Commands = Engine.Console.StunConsole.<Commands>k__BackingField
		    ulong local4 = 0

		    Commands.TryCommand("fadeoutmode none", local4) //(String text, Boolean showInConsole)
		    return
		endif
        
		Engine.Console.PublicInterface.ConsoleCommandHandler Commands2 = Engine.Console.StunConsole.<Commands>k__BackingField
		ulong local7 = 0

		Commands2.TryCommand("fadeoutmode full", local7) //(String text, Boolean showInConsole)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugMenuMapper
	System.Void HitEffectsEnabled_OnValueChanged(System.Boolean state)
		Engine.Console.PublicInterface.ConsoleCommandHandler Commands = Engine.Console.StunConsole.<Commands>k__BackingField

		System.String string = .ToString()

		System.String string2 = System.String.Concat("hiteffectsdisabled ", string) //(String str0, String str1)
		ulong local9 = 0

		Commands.TryCommand(string2, local9) //(String text, Boolean showInConsole)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugMenuMapper
	System.Boolean GetForceRainEnabledState()
		ulong local2 = 0

		System.Int32 int = UnityEngine.PlayerPrefs.GetInt("forcerainenabled", local2) //(String key, Int32 defaultValue)
		System.Boolean local4 = int == 1
		return local4



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugMenuMapper
	System.Void ForceRainEnabled_OnValueChanged(System.Boolean state)
		Engine.Console.PublicInterface.ConsoleCommandHandler Commands = Engine.Console.StunConsole.<Commands>k__BackingField

		System.String string = .ToString()

		System.String string2 = System.String.Concat("forcerainenabled ", string) //(String str0, String str1)
		ulong local8 = 0

		Commands.TryCommand(string2, local8) //(String text, Boolean showInConsole)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugMenuMapper
	System.Boolean GetAimPreviewsEnabledState()
		ulong local1 = 0

		System.Boolean aimPreviewsEnabled = ProjectM.AimPreviewUtility.AimPreviewsEnabled
		return aimPreviewsEnabled



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugMenuMapper
	System.Void AimPreviewsEnabled_OnValueChanged(System.Boolean state)
		Engine.Console.PublicInterface.ConsoleCommandHandler Commands = Engine.Console.StunConsole.<Commands>k__BackingField

		System.String string = .ToString()

		System.String string2 = System.String.Concat("aimpreviewsenabled ", string) //(String str0, String str1)
		ulong local8 = 0

		Commands.TryCommand(string2, local8) //(String text, Boolean showInConsole)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugMenuMapper
	System.Boolean GetMaterialChangesEnabledState()
		ulong local1 = 0

		System.Boolean materialChangeEnabled = ProjectM.Sequencer.MaterialChangeUtility.MaterialChangeEnabled
		return materialChangeEnabled



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugMenuMapper
	System.Void MaterialChangesEnabled_OnValueChanged(System.Boolean state)
		Engine.Console.PublicInterface.ConsoleCommandHandler Commands = Engine.Console.StunConsole.<Commands>k__BackingField

		System.String string = .ToString()

		System.String string2 = System.String.Concat("materialchangeenabled ", string) //(String str0, String str1)
		ulong local8 = 0

		Commands.TryCommand(string2, local8) //(String text, Boolean showInConsole)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugMenuMapper
	System.Void AllProgressionUnlocked_OnValueChanged(System.Boolean state)
		Engine.Console.PublicInterface.ConsoleCommandHandler Commands = Engine.Console.StunConsole.<Commands>k__BackingField

		System.String string = .ToString()

		System.String string2 = System.String.Concat("unlockallprogression ", string) //(String str0, String str1)
		ulong local8 = 0

		Commands.TryCommand(string2, local8) //(String text, Boolean showInConsole)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugMenuMapper
	System.Void RevealMap_OnValueChanged(System.Boolean state)
		Engine.Console.PublicInterface.ConsoleCommandHandler Commands = Engine.Console.StunConsole.<Commands>k__BackingField

		System.String string = System.String.Format()
		ulong local6 = 0

		Commands.TryCommand(string, local6) //(String text, Boolean showInConsole)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugMenuMapper
	System.Void ShowTerrainHeightData_OnValueChanged(System.Boolean state)

		if (constant1 == 0)
		endif
        
		Engine.Console.PublicInterface.ConsoleCommandHandler Commands = Engine.Console.StunConsole.<Commands>k__BackingField

		System.String string = .ToString()

		System.String string2 = System.String.Concat("showterrainheights ", string) //(String str0, String str1)
		ulong local8 = 0

		Commands.TryCommand(string2, local8) //(String text, Boolean showInConsole)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugMenuMapper
	System.Void Invulnerable_OnValueChanged(System.Boolean state)
		Engine.Console.PublicInterface.ConsoleCommandHandler Commands = Engine.Console.StunConsole.<Commands>k__BackingField

		System.String string = .ToString()

		System.String string2 = System.String.Concat("invulnerable ", string) //(String str0, String str1)
		ulong local8 = 0

		Commands.TryCommand(string2, local8) //(String text, Boolean showInConsole)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugMenuMapper
	System.Void DebugView_OnValueChanged(System.Boolean state)
		Engine.Console.PublicInterface.ConsoleCommandHandler Commands = Engine.Console.StunConsole.<Commands>k__BackingField

		System.String string = .ToString()

		System.String string2 = System.String.Concat("debugviewenabled ", string) //(String str0, String str1)
		ulong local8 = 0

		Commands.TryCommand(string2, local8) //(String text, Boolean showInConsole)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugMenuMapper
	System.Void BuildCosts_OnValueChanged(System.Boolean state)
		Engine.Console.PublicInterface.ConsoleCommandHandler Commands = Engine.Console.StunConsole.<Commands>k__BackingField

		System.String string = .ToString()

		System.String string2 = System.String.Concat("disablebuildcosts ", string) //(String str0, String str1)
		ulong local8 = 0

		Commands.TryCommand(string2, local8) //(String text, Boolean showInConsole)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugMenuMapper
	System.Void DisableTutorial_OnValueChanged(System.Boolean state)
		Engine.Console.PublicInterface.ConsoleCommandHandler Commands = Engine.Console.StunConsole.<Commands>k__BackingField

		System.String string = .ToString()

		System.String string2 = System.String.Concat("disabletutorialpopups ", string) //(String str0, String str1)
		ulong local8 = 0

		Commands.TryCommand(string2, local8) //(String text, Boolean showInConsole)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugMenuMapper
	System.Void DisableCooldowns_OnValueChanged(System.Boolean state)
		Engine.Console.PublicInterface.ConsoleCommandHandler Commands = Engine.Console.StunConsole.<Commands>k__BackingField

		System.String string = .ToString()

		System.String string2 = System.String.Concat("disablecooldowns ", string) //(String str0, String str1)
		ulong local8 = 0

		Commands.TryCommand(string2, local8) //(String text, Boolean showInConsole)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugMenuMapper
	System.Void SunDamageDisabled_OnValueChanged(System.Boolean state)
		Engine.Console.PublicInterface.ConsoleCommandHandler Commands = Engine.Console.StunConsole.<Commands>k__BackingField

		System.String string = .ToString()

		System.String string2 = System.String.Concat("disablesundamage ", string) //(String str0, String str1)
		ulong local8 = 0

		Commands.TryCommand(string2, local8) //(String text, Boolean showInConsole)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugMenuMapper
	System.Void DurabilityDisabled_OnValueChanged(System.Boolean state)
		Engine.Console.PublicInterface.ConsoleCommandHandler Commands = Engine.Console.StunConsole.<Commands>k__BackingField

		System.String string = .ToString()

		System.String string2 = System.String.Concat("disabledurability ", string) //(String str0, String str1)
		ulong local8 = 0

		Commands.TryCommand(string2, local8) //(String text, Boolean showInConsole)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugMenuMapper
	System.Void DrainBloodDisabled_OnValueChanged(System.Boolean state)
		Engine.Console.PublicInterface.ConsoleCommandHandler Commands = Engine.Console.StunConsole.<Commands>k__BackingField

		System.String string = .ToString()

		System.String string2 = System.String.Concat("disabledrainblood ", string) //(String str0, String str1)
		ulong local8 = 0

		Commands.TryCommand(string2, local8) //(String text, Boolean showInConsole)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugMenuMapper
	System.Void BuildingAreaRestrictionDisabled_OnValueChanged(System.Boolean state)
		Engine.Console.PublicInterface.ConsoleCommandHandler Commands = Engine.Console.StunConsole.<Commands>k__BackingField

		System.String string = .ToString()

		System.String string2 = System.String.Concat("disablebuildingarearestriction ", string) //(String str0, String str1)
		ulong local8 = 0

		Commands.TryCommand(string2, local8) //(String text, Boolean showInConsole)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugMenuMapper
	System.Void BuildingPlacementRestrictionsDisabled_OnValueChanged(System.Boolean state)
		Engine.Console.PublicInterface.ConsoleCommandHandler Commands = Engine.Console.StunConsole.<Commands>k__BackingField

		System.String string = .ToString()

		System.String string2 = System.String.Concat("disableplacementrestrictions ", string) //(String str0, String str1)
		ulong local8 = 0

		Commands.TryCommand(string2, local8) //(String text, Boolean showInConsole)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugMenuMapper
	System.Void BuildingFloorTerritoryDisabled_OnValueChanged(System.Boolean state)
		Engine.Console.PublicInterface.ConsoleCommandHandler Commands = Engine.Console.StunConsole.<Commands>k__BackingField

		System.String string = .ToString()

		System.String string2 = System.String.Concat("disablebuildingfloorterritory ", string) //(String str0, String str1)
		ulong local8 = 0

		Commands.TryCommand(string2, local8) //(String text, Boolean showInConsole)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugMenuMapper
	System.Void CastleHeartBloodEssenceDisabled_OnValueChanged(System.Boolean state)
		Engine.Console.PublicInterface.ConsoleCommandHandler Commands = Engine.Console.StunConsole.<Commands>k__BackingField

		System.String string = .ToString()

		System.String string2 = System.String.Concat("disablecastleheartbloodessence ", string) //(String str0, String str1)
		ulong local8 = 0

		Commands.TryCommand(string2, local8) //(String text, Boolean showInConsole)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugMenuMapper
	System.Void CastleBuildingLimitsDisabled_OnValueChanged(System.Boolean state)
		Engine.Console.PublicInterface.ConsoleCommandHandler Commands = Engine.Console.StunConsole.<Commands>k__BackingField

		System.String string = .ToString()

		System.String string2 = System.String.Concat("disablecastlebuildinglimits ", string) //(String str0, String str1)
		ulong local8 = 0

		Commands.TryCommand(string2, local8) //(String text, Boolean showInConsole)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugMenuMapper
	System.Void BuildingEnableDebugging_OnValueChanged(System.Boolean state)
		Engine.Console.PublicInterface.ConsoleCommandHandler Commands = Engine.Console.StunConsole.<Commands>k__BackingField

		System.String string = .ToString()

		System.String string2 = System.String.Concat("buildingenabledebugging ", string) //(String str0, String str1)
		ulong local8 = 0

		Commands.TryCommand(string2, local8) //(String text, Boolean showInConsole)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugMenuMapper
	System.Void DropsDisabled_OnValueChanged(System.Boolean state)
		Engine.Console.PublicInterface.ConsoleCommandHandler Commands = Engine.Console.StunConsole.<Commands>k__BackingField

		System.String string = .ToString()

		System.String string2 = System.String.Concat("disabledrops ", string) //(String str0, String str1)
		ulong local8 = 0

		Commands.TryCommand(string2, local8) //(String text, Boolean showInConsole)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugMenuMapper
	System.Void UnlockAllWaypoints_OnValueChanged(System.Boolean state)
		Engine.Console.PublicInterface.ConsoleCommandHandler Commands = Engine.Console.StunConsole.<Commands>k__BackingField

		System.String string = .ToString()

		System.String string2 = System.String.Concat("unlockallwaypoints ", string) //(String str0, String str1)
		ulong local8 = 0

		Commands.TryCommand(string2, local8) //(String text, Boolean showInConsole)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugMenuMapper
	System.Boolean GetDebugViewEnabled()

		Unity.Entities.World world = base.World

		ProjectM.UI.DebugViewBinderSystem existingSystem = world.GetExistingSystem<ProjectM.UI.DebugViewBinderSystem>()
		return existingSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugMenuMapper
	System.Boolean GetShowBuildGridDataState()

		Unity.Entities.World world = base.World

		ProjectM.UI.BuildGridSystem existingSystem = world.GetExistingSystem<ProjectM.UI.BuildGridSystem>()
		System.Boolean buildGridEnabled = existingSystem.BuildGridEnabled
		return buildGridEnabled
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugMenuMapper
	System.Boolean GetBuildCostsDisabled()

		ProjectM.SyncedServerDebugSettings syncedServerDebugSettings = ProjectM.SyncedServerDebugSettings.Get()
		return constant2



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugMenuMapper
	System.Boolean GetTutorialPopupDisabled()

		ProjectM.SyncedServerDebugSettings syncedServerDebugSettings = ProjectM.SyncedServerDebugSettings.Get()
		return constant2



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugMenuMapper
	System.Boolean GetAllProgressionUnlocked()

		ProjectM.SyncedServerDebugSettings syncedServerDebugSettings = ProjectM.SyncedServerDebugSettings.Get()
		return constant2



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugMenuMapper
	System.Boolean GetRevealedMap()

		System.Boolean boolean = ProjectM.ClientDebugSettingsSystem.TryGetSettings()

		if (boolean == False)
		    return boolean
		endif
        
		  = local2.
		return local2
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugMenuMapper
	System.Boolean GetDisableCooldowns()

		ProjectM.SyncedServerDebugSettings syncedServerDebugSettings = ProjectM.SyncedServerDebugSettings.Get()
		return constant2



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugMenuMapper
	System.Boolean GetPlayersInvulnerabilityEnabled()

		ProjectM.SyncedServerDebugSettings syncedServerDebugSettings = ProjectM.SyncedServerDebugSettings.Get()
		return constant2



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugMenuMapper
	System.Boolean GetSunDamageDisabled()

		ProjectM.SyncedServerDebugSettings syncedServerDebugSettings = ProjectM.SyncedServerDebugSettings.Get()
		return constant2



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugMenuMapper
	System.Boolean GetDurabilityDisabled()

		ProjectM.SyncedServerDebugSettings syncedServerDebugSettings = ProjectM.SyncedServerDebugSettings.Get()
		return constant2



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugMenuMapper
	System.Boolean GetDrainBloodDisabled()

		ProjectM.SyncedServerDebugSettings syncedServerDebugSettings = ProjectM.SyncedServerDebugSettings.Get()
		return constant2



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugMenuMapper
	System.Boolean GetBuildingAreaRestrictionDisabled()

		ProjectM.SyncedServerDebugSettings syncedServerDebugSettings = ProjectM.SyncedServerDebugSettings.Get()
		return syncedServerDebugSettings



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugMenuMapper
	System.Boolean GetPlacementRestrictionsDisabled()

		ProjectM.SyncedServerDebugSettings syncedServerDebugSettings = ProjectM.SyncedServerDebugSettings.Get()
		return syncedServerDebugSettings



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugMenuMapper
	System.Boolean GetBuildingFloorTerritoryDisabled()

		ProjectM.SyncedServerDebugSettings syncedServerDebugSettings = ProjectM.SyncedServerDebugSettings.Get()
		return syncedServerDebugSettings



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugMenuMapper
	System.Boolean GetCastleHeartBloodEssenceDisabled()

		ProjectM.SyncedServerDebugSettings syncedServerDebugSettings = ProjectM.SyncedServerDebugSettings.Get()
		System.Boolean everyoneIsAdmin = syncedServerDebugSettings.EveryoneIsAdmin
		return constant2



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugMenuMapper
	System.Boolean GetCastleBuildingLimitsDisabled()

		ProjectM.SyncedServerDebugSettings syncedServerDebugSettings = ProjectM.SyncedServerDebugSettings.Get()
		return syncedServerDebugSettings



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugMenuMapper
	System.Boolean GetBuildingEnableDebugging()

		ProjectM.SyncedServerDebugSettings syncedServerDebugSettings = ProjectM.SyncedServerDebugSettings.Get()
		return syncedServerDebugSettings



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugMenuMapper
	System.Boolean GetDropsDisabled()

		ProjectM.SyncedServerDebugSettings syncedServerDebugSettings = ProjectM.SyncedServerDebugSettings.Get()
		System.Boolean allWaypointsUnlocked = syncedServerDebugSettings.AllWaypointsUnlocked
		return allWaypointsUnlocked



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugMenuMapper
	System.Boolean GetAllWaypointsUnlocked()

		ProjectM.SyncedServerDebugSettings syncedServerDebugSettings = ProjectM.SyncedServerDebugSettings.Get()
		System.Boolean allWaypointsUnlocked = syncedServerDebugSettings.AllWaypointsUnlocked
		return allWaypointsUnlocked



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugMenuMapper
	System.Boolean GetHitEffectsEnabled()

		ProjectM.SyncedServerDebugSettings syncedServerDebugSettings = ProjectM.SyncedServerDebugSettings.Get()
		System.Boolean allWaypointsUnlocked = syncedServerDebugSettings.AllWaypointsUnlocked
		System.Boolean local4 = allWaypointsUnlocked == False
		return local4



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugMenuMapper
	System.Boolean GetHighCastleRoofsEnabled()

		ProjectM.SyncedServerDebugSettings syncedServerDebugSettings = ProjectM.SyncedServerDebugSettings.Get()
		return syncedServerDebugSettings



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugMenuMapper
	System.Boolean GetLinnCastleRoofsEnabled()

		ProjectM.SyncedServerDebugSettings syncedServerDebugSettings = ProjectM.SyncedServerDebugSettings.Get()
		return syncedServerDebugSettings



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugMenuMapper
	System.Void SetDayButton()
		Engine.Console.PublicInterface.ConsoleCommandHandler Commands = Engine.Console.StunConsole.<Commands>k__BackingField
		ulong local3 = 0

		Commands.TryCommand("settime 9", local3) //(String text, Boolean showInConsole)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugMenuMapper
	System.Void SetNightButton()
		Engine.Console.PublicInterface.ConsoleCommandHandler Commands = Engine.Console.StunConsole.<Commands>k__BackingField
		ulong local3 = 0

		Commands.TryCommand("settime 17", local3) //(String text, Boolean showInConsole)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugMenuMapper
	System.Boolean GetDayNightCycleDisabled()

		ProjectM.SyncedServerDebugSettings syncedServerDebugSettings = ProjectM.SyncedServerDebugSettings.Get()
		return syncedServerDebugSettings



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugMenuMapper
	System.Void DayNightCycleDisabled_OnValueChanged(System.Boolean state)
		Engine.Console.PublicInterface.ConsoleCommandHandler Commands = Engine.Console.StunConsole.<Commands>k__BackingField

		if (state == False)
		endif
        

		System.String string = System.String.Concat("freezedaynightcycle ", "true") //(String str0, String str1)
		ulong local6 = 0

		Commands.TryCommand(string, local6) //(String text, Boolean showInConsole)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugMenuMapper
	System.Boolean GetUseDeathSequencesInsteadOfRagdolls()

		ProjectM.SyncedServerDebugSettings syncedServerDebugSettings = ProjectM.SyncedServerDebugSettings.Get()
		return syncedServerDebugSettings



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugMenuMapper
	System.Boolean GetDisableDynamicClouds()

		ProjectM.SyncedServerDebugSettings syncedServerDebugSettings = ProjectM.SyncedServerDebugSettings.Get()
		System.Boolean allWaypointsUnlocked = syncedServerDebugSettings.AllWaypointsUnlocked
		return allWaypointsUnlocked



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugMenuMapper
	System.Void UseDeathSequencesInsteadOfRagdolls_OnValueChanged(System.Boolean state)
		Engine.Console.PublicInterface.ConsoleCommandHandler Commands = Engine.Console.StunConsole.<Commands>k__BackingField

		if (state == False)
		endif
        

		System.String string = System.String.Concat("usedeathsequencesinsteadofragdolls ", "true") //(String str0, String str1)
		ulong local6 = 0

		Commands.TryCommand(string, local6) //(String text, Boolean showInConsole)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugMenuMapper
	System.Void DisableDynamicClouds_OnValueChanged(System.Boolean state)
		Engine.Console.PublicInterface.ConsoleCommandHandler Commands = Engine.Console.StunConsole.<Commands>k__BackingField

		if (state == False)
		endif
        

		System.String string = System.String.Concat("disabledynamicclouds ", "true") //(String str0, String str1)
		ulong local6 = 0

		Commands.TryCommand(string, local6) //(String text, Boolean showInConsole)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugMenuMapper
	System.Boolean GetDisableNpcsState()

		ProjectM.SyncedServerDebugSettings syncedServerDebugSettings = ProjectM.SyncedServerDebugSettings.Get()
		return syncedServerDebugSettings



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugMenuMapper
	System.Void DisableNpcs_OnValueChanged(System.Boolean state)
		Engine.Console.PublicInterface.ConsoleCommandHandler Commands = Engine.Console.StunConsole.<Commands>k__BackingField

		if (state == False)
		endif
        

		System.String string = System.String.Concat("disablenpcs ", "true") //(String str0, String str1)
		ulong local6 = 0

		Commands.TryCommand(string, local6) //(String text, Boolean showInConsole)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugMenuMapper
	System.Boolean GetDisableAggroState()

		ProjectM.SyncedServerDebugSettings syncedServerDebugSettings = ProjectM.SyncedServerDebugSettings.Get()
		System.Boolean allWaypointsUnlocked = syncedServerDebugSettings.AllWaypointsUnlocked
		return allWaypointsUnlocked



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugMenuMapper
	System.Void DisableAggro_OnValueChanged(System.Boolean state)
		Engine.Console.PublicInterface.ConsoleCommandHandler Commands = Engine.Console.StunConsole.<Commands>k__BackingField

		if (state == False)
		endif
        

		System.String string = System.String.Concat("disableaggro ", "true") //(String str0, String str1)
		ulong local6 = 0

		Commands.TryCommand(string, local6) //(String text, Boolean showInConsole)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugMenuMapper
	System.Boolean GetShowAiPaths()
		ulong local1 = 0

		System.Boolean boolean = this.TryGetServerShowAi(local1) //(ShowAi& showAi)

		if (boolean != False)
		    return local1
		endif
        
		ulong local4 = 0
		return local4



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugMenuMapper
	System.Void ShowAiPaths_OnValueChanged(System.Boolean state)
		Engine.Console.PublicInterface.ConsoleCommandHandler Commands = Engine.Console.StunConsole.<Commands>k__BackingField

		System.String string = .ToString()

		System.String string2 = System.String.Concat("showpaths ", string, " 0") //(String str0, String str1, String str2)
		ulong local8 = 0

		Commands.TryCommand(string2, local8) //(String text, Boolean showInConsole)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugMenuMapper
	System.Boolean GetShowWorldPaths()
		ulong local2 = 0

		Unity.Entities.World world = base.World

		Unity.Entities.EntityManager entityManager = world.EntityManager

		SingletonAccessor`1<T> singletonAccessor = SingletonAccessor`1.Create()

		System.Boolean boolean = .HasSingleton()

		.Dispose()

		if (constant12 == 0)
		    return boolean
		    throw new System.NullReferenceException()
		endif
        



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugMenuMapper
	System.Void ShowWorldPaths_OnValueChanged(System.Boolean state)
		Engine.Console.PublicInterface.ConsoleCommandHandler Commands = Engine.Console.StunConsole.<Commands>k__BackingField

		System.String string = .ToString()

		System.String string2 = System.String.Concat("ShowWorldPaths ", string) //(String str0, String str1)
		ulong local8 = 0

		Commands.TryCommand(string2, local8) //(String text, Boolean showInConsole)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugMenuMapper
	System.Boolean GetShowAiDistances()
		ulong local1 = 0

		System.Boolean boolean = this.TryGetServerShowAi(local1) //(ShowAi& showAi)

		if (boolean != False)
		    return local1
		endif
        
		ulong local4 = 0
		return local4



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugMenuMapper
	System.Void ShowAiDistances_OnValueChanged(System.Boolean state)
		Engine.Console.PublicInterface.ConsoleCommandHandler Commands = Engine.Console.StunConsole.<Commands>k__BackingField

		System.String string = .ToString()

		System.String string2 = System.String.Concat("showaidistances ", string) //(String str0, String str1)
		ulong local8 = 0

		Commands.TryCommand(string2, local8) //(String text, Boolean showInConsole)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugMenuMapper
	System.Boolean GetShowAiStateInfo()
		ulong local1 = 0

		System.Boolean boolean = this.TryGetServerShowAi(local1) //(ShowAi& showAi)
		return local1



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugMenuMapper
	System.Void ShowAiStateInfo_OnValueChanged(System.Boolean state)
		Engine.Console.PublicInterface.ConsoleCommandHandler Commands = Engine.Console.StunConsole.<Commands>k__BackingField

		System.String string = .ToString()

		System.String string2 = System.String.Concat("showaistateinfo ", string) //(String str0, String str1)
		ulong local8 = 0

		Commands.TryCommand(string2, local8) //(String text, Boolean showInConsole)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugMenuMapper
	System.Boolean GetShowAggro()
		ulong local1 = 0

		System.Boolean boolean = this.TryGetServerShowAi(local1) //(ShowAi& showAi)

		if (boolean != False)
		    return local1
		endif
        
		ulong local4 = 0
		return local4



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugMenuMapper
	System.Void ShowAggro_OnValueChanged(System.Boolean state)

		Unity.Entities.World world = ProjectM.WorldUtility.FindWorld("Server", True) //(String name, Boolean includeInactive)

		if (world != 0)

		    System.Boolean boolean = ProjectM.ConsoleShared.TryGetLocalUser()

		    if (boolean != False)
		        ulong local7 = 0

		        Unity.Entities.EntityManager entityManager = world.EntityManager

		        System.Boolean boolean2 = world.HasComponent<ProjectM.ShowAi>(local7) //(Entity entity)

		        if (boolean2 != False)
		            ulong local10 = 0

		            Unity.Entities.EntityManager entityManager2 = world.EntityManager

		            ProjectM.ShowAi componentData = world.GetComponentData<ProjectM.ShowAi>(local10) //(Entity entity)
		        else
		            ulong local15 = 0
		        endif
                

		        Unity.Entities.EntityManager entityManager3 = world.EntityManager

		        if (local15 != 0)
                    goto INSN_18142F07E
                endif

		        System.Boolean boolean3 = world.AddComponentData<ProjectM.ShowAi>()
		        return

		        INSN_18142F07E:

		        world.SetComponentData<ProjectM.ShowAi>()
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugMenuMapper
	System.Boolean GetShowAlert()
		ulong local1 = 0

		System.Boolean boolean = this.TryGetServerShowAi(local1) //(ShowAi& showAi)

		if (boolean != False)
		    return local1
		endif
        
		ulong local4 = 0
		return local4



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugMenuMapper
	System.Void ShowAlert_OnValueChanged(System.Boolean state)

		Unity.Entities.World world = ProjectM.WorldUtility.FindWorld("Server", True) //(String name, Boolean includeInactive)

		if (world != 0)

		    System.Boolean boolean = ProjectM.ConsoleShared.TryGetLocalUser()

		    if (boolean != False)
		        ulong local7 = 0

		        Unity.Entities.EntityManager entityManager = world.EntityManager

		        System.Boolean boolean2 = world.HasComponent<ProjectM.ShowAi>(local7) //(Entity entity)

		        if (boolean2 != False)
		            ulong local10 = 0

		            Unity.Entities.EntityManager entityManager2 = world.EntityManager

		            ProjectM.ShowAi componentData = world.GetComponentData<ProjectM.ShowAi>(local10) //(Entity entity)
		        else
		            ulong local15 = 0
		        endif
                

		        Unity.Entities.EntityManager entityManager3 = world.EntityManager

		        if (local15 != 0)
                    goto INSN_18142F53E
                endif

		        System.Boolean boolean3 = world.AddComponentData<ProjectM.ShowAi>()
		        return

		        INSN_18142F53E:

		        world.SetComponentData<ProjectM.ShowAi>()
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugMenuMapper
	System.Boolean TryGetServerShowAi(ProjectM.ShowAi& showAi)
		ulong local2 = 0

		Unity.Entities.World world = ProjectM.WorldUtility.FindWorld("Server", True) //(String name, Boolean includeInactive)

		if (world != 0)

		    System.Boolean boolean = ProjectM.ConsoleShared.TryGetLocalUser(local2, world) //(Entity& entity, World world)

		    if (boolean != False)

		        Unity.Entities.EntityManager entityManager = world.EntityManager

		        System.Boolean boolean2 = .HasComponent<ProjectM.ShowAi>(local2) //(Entity entity)

		        if (boolean2 != False)

		            Unity.Entities.EntityManager entityManager2 = world.EntityManager

		            ProjectM.ShowAi componentData = .GetComponentData<ProjectM.ShowAi>()
		            System.Boolean drawState = componentData.DrawState
		            showAi.DrawState = drawState
		            return True
		        endif
                
		        ulong local14 = 0
		        showAi.DrawUnsmoothedPath = local14
		        showAi.DrawState = local14
		        return local14



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugMenuMapper
	System.Void LevelUp_OnClick()
		Engine.Console.PublicInterface.ConsoleCommandHandler Commands = Engine.Console.StunConsole.<Commands>k__BackingField
		ulong local3 = 0

		Commands.TryCommand("levelup", local3) //(String text, Boolean showInConsole)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugMenuMapper
	System.Void ResetLevel_OnClick()
		Engine.Console.PublicInterface.ConsoleCommandHandler Commands = Engine.Console.StunConsole.<Commands>k__BackingField
		ulong local3 = 0

		Commands.TryCommand("resetlevel", local3) //(String text, Boolean showInConsole)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugMenuMapper
	System.Void UnlockVBloodPassives_OnClick()
		Engine.Console.PublicInterface.ConsoleCommandHandler Commands = Engine.Console.StunConsole.<Commands>k__BackingField
		ulong local3 = 0

		Commands.TryCommand("unlockallvbloodpassives", local3) //(String text, Boolean showInConsole)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugMenuMapper
	System.Void UnlockVBloodAbilities_OnClick()
		Engine.Console.PublicInterface.ConsoleCommandHandler Commands = Engine.Console.StunConsole.<Commands>k__BackingField
		ulong local3 = 0

		Commands.TryCommand("unlockallvbloodabilities", local3) //(String text, Boolean showInConsole)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugMenuMapper
	System.Void UnlockVBloodShapeshifts_OnClick()
		Engine.Console.PublicInterface.ConsoleCommandHandler Commands = Engine.Console.StunConsole.<Commands>k__BackingField
		ulong local3 = 0

		Commands.TryCommand("unlockallvbloodshapeshifts", local3) //(String text, Boolean showInConsole)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugMenuMapper
	System.Void ClearTutorialProgression_OnClick()
		Engine.Console.PublicInterface.ConsoleCommandHandler Commands = Engine.Console.StunConsole.<Commands>k__BackingField
		ulong local3 = 0

		Commands.TryCommand("cleartutorialprogression", local3) //(String text, Boolean showInConsole)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugMenuMapper
	System.Void CopyPositionDump_OnClick()
		Engine.Console.PublicInterface.ConsoleCommandHandler Commands = Engine.Console.StunConsole.<Commands>k__BackingField
		ulong local3 = 0

		Commands.TryCommand("CopyPositionDump", local3) //(String text, Boolean showInConsole)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugMenuMapper
	System.Void CopyDebugDump_OnClick()
		Engine.Console.PublicInterface.ConsoleCommandHandler Commands = Engine.Console.StunConsole.<Commands>k__BackingField
		ulong local3 = 0

		Commands.TryCommand("CopyDebugDump", local3) //(String text, Boolean showInConsole)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugMenuMapper
	System.Void CreateDebugDump_OnClick()
		Engine.Console.PublicInterface.ConsoleCommandHandler Commands = Engine.Console.StunConsole.<Commands>k__BackingField
		ulong local3 = 0

		Commands.TryCommand("CreateDebugDump", local3) //(String text, Boolean showInConsole)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugMenuMapper
	System.Void CreatePerformanceDump_OnClick()
		Engine.Console.PublicInterface.ConsoleCommandHandler Commands = Engine.Console.StunConsole.<Commands>k__BackingField
		ulong local3 = 0

		Commands.TryCommand("CreatePerformanceDump", local3) //(String text, Boolean showInConsole)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugMenuMapper
	System.Void OpenCrashDumpFolder_OnClick()
		Engine.Console.PublicInterface.ConsoleCommandHandler Commands = Engine.Console.StunConsole.<Commands>k__BackingField
		ulong local3 = 0

		Commands.TryCommand("OpenCrashDumpFolder", local3) //(String text, Boolean showInConsole)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugMenuMapper
	System.Void OpenLogsFolder_OnClick()
		Engine.Console.PublicInterface.ConsoleCommandHandler Commands = Engine.Console.StunConsole.<Commands>k__BackingField
		ulong local3 = 0

		Commands.TryCommand("OpenLogsFolder", local3) //(String text, Boolean showInConsole)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugMenuMapper
	System.Void OpenEditorLogsFolder_OnClick()
		Engine.Console.PublicInterface.ConsoleCommandHandler Commands = Engine.Console.StunConsole.<Commands>k__BackingField
		ulong local3 = 0

		Commands.TryCommand("OpenEditorLogsFolder", local3) //(String text, Boolean showInConsole)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugMenuMapper
	System.Void DummySpawnThing_OnButtonClick()

		UnityEngine.Debug.Log("Button Click: DummySpawnThing_OnButtonClick") //(Object message)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugMenuMapper
	System.Void DummyDoOther_OnButtonClick()

		UnityEngine.Debug.Log("Button Click: DummySpawnThing_DoOther") //(Object message)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugMenuMapper
	System.Void DummySliderTest_OnValueChanged(System.Single newValue)

		System.String string = .ToString()

		System.String string2 = System.String.Concat("Slider Value: ", string) //(String str0, String str1)

		UnityEngine.Debug.Log(string2) //(Object message)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugMenuMapper
	System.Void DebugGrid_OnValueChanged(System.Boolean state)

		System.String string = .ToString()

		System.String string2 = System.String.Concat("Debug Grid State: ", string) //(String str0, String str1)

		UnityEngine.Debug.Log(string2) //(Object message)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugMenuMapper
	System.Boolean GetHudState_HUD()
		ulong local1 = 0

		System.Boolean hideHUD = ProjectM.UI.DisableUISettings.GetHideHUD()
		System.Boolean local3 = hideHUD == False
		return local3



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugMenuMapper
	System.Boolean GetHudState_CharacterHUDs()
		ulong local1 = 0

		System.Boolean hideCharacterHUDs = ProjectM.UI.DisableUISettings.GetHideCharacterHUDs()
		System.Boolean local3 = hideCharacterHUDs == False
		return local3



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugMenuMapper
	System.Boolean GetHudState_Minimap()
		ulong local1 = 0

		System.Boolean hideMinimap = ProjectM.UI.DisableUISettings.GetHideMinimap()
		System.Boolean local3 = hideMinimap == False
		return local3



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugMenuMapper
	System.Boolean GetHudState_EdgeIcons()
		ulong local1 = 0

		System.Boolean hideEdgeIcons = ProjectM.UI.DisableUISettings.GetHideEdgeIcons()
		System.Boolean local3 = hideEdgeIcons == False
		return local3



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugMenuMapper
	System.Boolean GetHudState_Achievements()
		ulong local1 = 0

		System.Boolean hideAchievements = ProjectM.UI.DisableUISettings.GetHideAchievements()
		System.Boolean local3 = hideAchievements == False
		return local3



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugMenuMapper
	System.Boolean GetHudState_Clan()
		ulong local1 = 0

		System.Boolean hideClan = ProjectM.UI.DisableUISettings.GetHideClan()
		System.Boolean local3 = hideClan == False
		return local3



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugMenuMapper
	System.Boolean GetHudState_Replay()
		ulong local1 = 0

		System.Boolean hideReplay = ProjectM.UI.DisableUISettings.GetHideReplay()
		System.Boolean local3 = hideReplay == False
		return local3



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugMenuMapper
	System.Boolean GetHudState_SCT()
		ulong local1 = 0

		System.Boolean hideSCT = ProjectM.UI.DisableUISettings.GetHideSCT()
		System.Boolean local3 = hideSCT == False
		return local3



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugMenuMapper
	System.Boolean GetHudState_Logs()
		ulong local1 = 0

		System.Boolean hideLogs = ProjectM.UI.DisableUISettings.GetHideLogs()
		System.Boolean local3 = hideLogs == False
		return local3



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugMenuMapper
	System.Boolean GetHudState_HudMenus()
		ulong local1 = 0

		System.Boolean hideHUDMenus = ProjectM.UI.DisableUISettings.GetHideHUDMenus()
		System.Boolean local3 = hideHUDMenus == False
		return local3



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugMenuMapper
	System.Boolean GetHudState_MenuLinks()
		ulong local1 = 0

		System.Boolean hideMenuLinks = ProjectM.UI.DisableUISettings.GetHideMenuLinks()
		System.Boolean local3 = hideMenuLinks == False
		return local3



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugMenuMapper
	System.Boolean GetHudState_SpecialWakeupText()
		ulong local1 = 0

		System.Boolean hideWakeupMenu = ProjectM.UI.DisableUISettings.GetHideWakeupMenu()
		System.Boolean local3 = hideWakeupMenu == False
		return local3



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugMenuMapper
	System.Boolean GetHudState_VersionData()
		ulong local1 = 0

		System.Boolean hideVersionData = ProjectM.UI.DisableUISettings.GetHideVersionData()
		System.Boolean local3 = hideVersionData == False
		return local3



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugMenuMapper
	System.Void DisableHudElement_HUD_OnValueChanged(System.Boolean show)

		Unity.Entities.World world = base.World

		ProjectM.UI.DisableUISettings.SetHideHUD(show, world) //(Boolean newValue, World clientWorld)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugMenuMapper
	System.Void DisableHudElement_CharacterHUDs_OnValueChanged(System.Boolean show)

		Unity.Entities.World world = base.World

		ProjectM.UI.DisableUISettings.SetHideCharacterHUDs(show, world) //(Boolean newValue, World clientWorld)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugMenuMapper
	System.Void DisableHudElement_Minimap_OnValueChanged(System.Boolean show)

		Unity.Entities.World world = base.World

		ProjectM.UI.DisableUISettings.SetHideMinimap(show, world) //(Boolean newValue, World clientWorld)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugMenuMapper
	System.Void DisableHudElement_EdgeIcons_OnValueChanged(System.Boolean show)

		Unity.Entities.World world = base.World

		ProjectM.UI.DisableUISettings.SetHideEdgeIcons(show, world) //(Boolean newValue, World clientWorld)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugMenuMapper
	System.Void DisableHudElement_Achievements_OnValueChanged(System.Boolean show)

		Unity.Entities.World world = base.World

		ProjectM.UI.DisableUISettings.SetHideAchievements(show, world) //(Boolean newValue, World clientWorld)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugMenuMapper
	System.Void DisableHudElement_Clan_OnValueChanged(System.Boolean show)

		Unity.Entities.World world = base.World

		ProjectM.UI.DisableUISettings.SetHideClan(show, world) //(Boolean newValue, World clientWorld)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugMenuMapper
	System.Void DisableHudElement_Replay_OnValueChanged(System.Boolean show)

		Unity.Entities.World world = base.World

		ProjectM.UI.DisableUISettings.SetHideReplay(show, world) //(Boolean newValue, World clientWorld)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugMenuMapper
	System.Void DisableHudElement_SCT_OnValueChanged(System.Boolean show)

		Unity.Entities.World world = base.World

		ProjectM.UI.DisableUISettings.SetHideSCT(show, world) //(Boolean newValue, World clientWorld)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugMenuMapper
	System.Void DisableHudElement_Logs_OnValueChanged(System.Boolean show)

		Unity.Entities.World world = base.World

		ProjectM.UI.DisableUISettings.SetHideLogs(show, world) //(Boolean newValue, World clientWorld)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugMenuMapper
	System.Void DisableHudElement_MenuLinks_OnValueChanged(System.Boolean show)

		Unity.Entities.World world = base.World

		ProjectM.UI.DisableUISettings.SetHideMenuLinks(show, world) //(Boolean newValue, World clientWorld)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugMenuMapper
	System.Void DisableHudElement_SpecialWakeupMenu_OnValueChanged(System.Boolean show)

		Unity.Entities.World world = base.World

		ProjectM.UI.DisableUISettings.SetHideWakeupMenu(show, world) //(Boolean newValue, World clientWorld)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugMenuMapper
	System.Void DisableHudElement_VersionData_OnValueChanged(System.Boolean show)

		Unity.Entities.World world = base.World

		ProjectM.UI.DisableUISettings.SetHideVersionData(show, world) //(Boolean newValue, World clientWorld)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugMenuMapper
	System.Void DisableHudElement_HudMenus_OnValueChanged(System.Boolean show)

		Unity.Entities.World world = base.World

		ProjectM.UI.DisableUISettings.SetHideHUDMenus(show, world) //(Boolean newValue, World clientWorld)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugMenuMapper
	System.Void .ctor()

		this.OnCreateForCompiler()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugMenuMapper
	System.Void <InitTabButtons>b__20_0()
		ulong local2 = 0

		this.SetCurrentTab(local2) //(DebugTab tabValue)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugMenuMapper
	System.Void <InitTabButtons>b__20_1()
		System.Int32 1 = 1

		this.SetCurrentTab(1) //(DebugTab tabValue)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugMenuMapper
	System.Void <InitTabButtons>b__20_2()
		System.Int32 2 = 2

		this.SetCurrentTab(2) //(DebugTab tabValue)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugMenuMapper
	System.Void <InitTabButtons>b__20_3()
		System.Int32 3 = 3

		this.SetCurrentTab(3) //(DebugTab tabValue)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugMenuMapper
	System.Void <InitTabButtons>b__20_4()
		System.Int32 4 = 4

		this.SetCurrentTab(4) //(DebugTab tabValue)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugMenuMapper
	System.Void <InitTabButtons>b__20_5()
		System.Int32 5 = 5

		this.SetCurrentTab(5) //(DebugTab tabValue)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugMenuMapper
	System.Void <InitTabButtons>b__20_6()
		System.Int32 6 = 6

		this.SetCurrentTab(6) //(DebugTab tabValue)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugMenuMapper
	System.Void <InitTabButtons>b__20_7()
		System.Int32 7 = 7

		this.SetCurrentTab(7) //(DebugTab tabValue)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugMenuMapper
	System.Void <InitTabButtons>b__20_8()
		System.Int32 8 = 8

		this.SetCurrentTab(8) //(DebugTab tabValue)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugMenuMapper
	System.Void <InitTabButtons>b__20_9()
		System.Int32 9 = 9

		this.SetCurrentTab(9) //(DebugTab tabValue)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugMenuMapper
	System.Void OnCreateForCompiler()
		ulong local1 = 0

		this.HandleInput(local1) //(InputState inputState)
		return


