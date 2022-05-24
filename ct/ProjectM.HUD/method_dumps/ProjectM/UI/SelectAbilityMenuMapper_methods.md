Type: SelectAbilityMenuMapper


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SelectAbilityMenuMapper
	System.Void OnCreate()
		ulong local1 = 0

		ProjectM.InputSystem inputSystem = ProjectM.InputHelper.GetInputSystem()
		this._InputSystem = inputSystem

		Unity.Entities.World world = base.World

		ProjectM.UI.UIDataSystem existingSystem = world.GetExistingSystem<ProjectM.UI.UIDataSystem>()
		this._UIDataSystem = existingSystem
		Unity.Entities.ComponentType[] local6 = new Unity.Entities.ComponentType[1]

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'SelectAbilityMenu' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.op_Implicit(typeFromHandle) //(Type type)
		local6[0] = componentType

		[instruction error - managed method being called is null]
		this._Query = constant24

		base.RequireForUpdate()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SelectAbilityMenuMapper
	System.Void OnStartRunning()
		. = 18446744073709551614
		ulong local1 = 0
		ulong local2 = 0
		ProjectM.InputSystem _InputSystem = this._InputSystem

		Unity.Entities.World world = base.World

		_InputSystem.AddInputContext(this, world, 501) //(IInputContext inputContext, World contextOwner, Int32 order)
		ProjectM.UI.SelectAbilityMenu _Menu = this._Menu
		ulong local8 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(_Menu, local8) //(Object x, Object y)

		if (boolean != False)

		    Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities
		    ulong local12 = 0

		    .ScheduleTimeInitialize(this) //(SelectAbilityMenuMapper componentSystem)

		    base.CompleteDependency()
		    Unity.Entities.EntityQuery <>OnStartRunning_LambdaJob0_entityQuery = this.<>OnStartRunning_LambdaJob0_entityQuery
		    Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.UI.SelectAbilityMenuMapper/ProjectM.UI.<>c__DisplayClass_OnStartRunning_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst
		    Unity.Profiling.ProfilerMarker <>OnStartRunning_LambdaJob0_profilerMarker = this.<>OnStartRunning_LambdaJob0_profilerMarker

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		    Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.UI.SelectAbilityMenuMapper/ProjectM.UI.<>c__DisplayClass_OnStartRunning_LambdaJob0>(local12, <>OnStartRunning_LambdaJob0_entityQuery, s_RunWithoutJobSystemDelegateFieldNoBurst) //(T& jobData, EntityQuery query, JobChunkRunWithoutJobSystemDelegate functionPointer)

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local12) //(IntPtr markerPtr)

		    if (constant20 != 0)
                goto INSN_1830A9F7C
            endif
		endif
        
		return

		INSN_1830A9F7C:



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SelectAbilityMenuMapper
	System.Void InitializeMenu(ProjectM.UI.SelectAbilityMenu menu)
		this._Menu = menu
		ProjectM.UI.SelectAbilityTab selectAbilityTab = menu.SelectAbilityTab
		this._SelectAbilityTab = selectAbilityTab
		ProjectM.UI.SelectAbilityTab _SelectAbilityTab = this._SelectAbilityTab
		System.Action`2<System.Int32,ProjectM.PrefabGUID> action = new System.Action`2<System.Int32,ProjectM.PrefabGUID>()

		action..ctor(this, {'<InitializeMenu>b__20_0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		_SelectAbilityTab.OnEntrySelection = action
		ProjectM.UI.SelectShapeshiftTab selectShapeshiftTab = menu.SelectShapeshiftTab
		this._SelectShapeshiftTab = selectShapeshiftTab
		ProjectM.UI.SelectEmoteTab selectEmoteTab = menu.SelectEmoteTab
		this._SelectEmoteTab = selectEmoteTab
		ProjectM.UI.SelectAbilityTab _SelectAbilityTab2 = this._SelectAbilityTab
		ulong local8 = 0
		System.Int64 local9 = 32
		System.Collections.Generic.List`1<ProjectM.UI.VBloodAbilityEntry> selectedVBloodAbilityEntries = _SelectAbilityTab2.SelectedVBloodAbilityEntries

		if (local8 < )
		    ProjectM.UI.SelectAbilityMenuMapper/<>c__DisplayClass20_0 enumeratorInstance = new ProjectM.UI.SelectAbilityMenuMapper/<>c__DisplayClass20_0()

		    enumeratorInstance..ctor()
		    enumeratorInstance.<>4__this = this
		    ProjectM.UI.SelectAbilityTab _SelectAbilityTab3 = this._SelectAbilityTab
		    System.Collections.Generic.List`1<ProjectM.UI.VBloodAbilityEntry> selectedVBloodAbilityEntries2 = _SelectAbilityTab3.SelectedVBloodAbilityEntries
		    ulong local15 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		    T[] _items = selectedVBloodAbilityEntries2._items
		     local17 = _items[local9]
		    enumeratorInstance.entry = local17
		    ProjectM.UI.VBloodAbilityEntry entry = enumeratorInstance.entry
		    enumeratorInstance.index = local8
		    System.Action action2 = new System.Action()

		    action2..ctor(enumeratorInstance, {'<InitializeMenu>b__1' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		    entry.OnDropAction = action2
		    ProjectM.UI.SelectAbilityTab _SelectAbilityTab4 = this._SelectAbilityTab
		    local8 += 1
		    local9 += 8

		    if (_SelectAbilityTab4 == 0)
		    else
		        ProjectM.UI.SelectShapeshiftTab _SelectShapeshiftTab = this._SelectShapeshiftTab
		        System.Collections.Generic.List`1<ProjectM.UI.VBloodShapeshiftEntry> selectedVBloodPowerEntries = _SelectShapeshiftTab.SelectedVBloodPowerEntries

		        if (local8 < )
		            ProjectM.UI.SelectAbilityMenuMapper/<>c__DisplayClass20_1 enumeratorInstance2 = new ProjectM.UI.SelectAbilityMenuMapper/<>c__DisplayClass20_1()

		            enumeratorInstance2..ctor()
		            enumeratorInstance2.<>4__this = this
		            ulong local26 = 0

		            System.ThrowHelper.ThrowArgumentOutOfRangeException()
		            enumeratorInstance2.index = local8
		            System.Action action3 = new System.Action()

		            action3..ctor(enumeratorInstance2, {'<InitializeMenu>b__2' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		            action3. = action3
		            ProjectM.UI.SelectShapeshiftTab _SelectShapeshiftTab2 = this._SelectShapeshiftTab
		            local8 += 1
		            local9 += 8

		            if (_SelectShapeshiftTab2 == 0)
		            else
		                ProjectM.UI.SelectEmoteTab _SelectEmoteTab = this._SelectEmoteTab
		                System.Collections.Generic.List`1<ProjectM.UI.VBloodEmoteEntry> selectedVBloodEmoteEntries = _SelectEmoteTab.SelectedVBloodEmoteEntries

		                if (local8 < )
		                    ProjectM.UI.SelectAbilityMenuMapper/<>c__DisplayClass20_2 enumeratorInstance3 = new ProjectM.UI.SelectAbilityMenuMapper/<>c__DisplayClass20_2()

		                    enumeratorInstance3..ctor()
		                    enumeratorInstance3.<>4__this = this
		                    ProjectM.UI.SelectEmoteTab _SelectEmoteTab2 = this._SelectEmoteTab
		                    System.Collections.Generic.List`1<ProjectM.UI.VBloodEmoteEntry> selectedVBloodEmoteEntries2 = _SelectEmoteTab2.SelectedVBloodEmoteEntries
		                    ulong local36 = 0

		                    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		                    enumeratorInstance3.index = local8
		                    System.Action action4 = new System.Action()

		                    action4..ctor(enumeratorInstance3, {'<InitializeMenu>b__3' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		                    action4. = action4
		                    ProjectM.UI.SelectEmoteTab _SelectEmoteTab3 = this._SelectEmoteTab
		                    local8 += 1
		                    local9 += 8
		                endif
                        
		                return
		            endif
                    
		            throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SelectAbilityMenuMapper
	System.Void OnStopRunning()
		ProjectM.InputSystem _InputSystem = this._InputSystem

		_InputSystem.RemoveInputContext(this) //(IInputContext inputContext)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SelectAbilityMenuMapper
	System.Void GetConsumedInputs(ProjectM.ControllerType controllerType, ProjectM.InputFlag& keyFlags, ProjectM.AnalogInput& analogFlags)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SelectAbilityMenuMapper
	System.Void HandleInput(ProjectM.InputState inputState)

		System.Boolean isInputUpInThisContext = inputState.IsInputUpInThisContext(0x10000000000000) //(InputFlag flag)

		if (isInputUpInThisContext == False)

		    System.Boolean isInputUpInThisContext2 = inputState.IsInputUpInThisContext(0x40000000) //(InputFlag flag)

		    if (isInputUpInThisContext2 == False)
                goto INSN_1830A8DC1
            endif
		endif
        

		Unity.Entities.World world = base.World

		ProjectM.UI.HUDMenuManager.CloseMenu(world) //(World clientWorld)

		INSN_1830A8DC1:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SelectAbilityMenuMapper
	System.Void OnUpdate()
		ProjectM.UI.SelectAbilityMenu _Menu = this._Menu
		ulong local3 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(_Menu, local3) //(Object x, Object y)

		if (boolean == False)
		    ProjectM.UI.SelectAbilityMenu _Menu2 = this._Menu
		    ulong local6 = 0
		    ulong local7 = 0
		    ProjectM.UI.SelectAbilityMenu/StateToView[] views = _Menu2.Views

		    if (local7 < views.Length)
		        ProjectM.UI.SelectAbilityMenu/StateToView[] views2 = _Menu2.Views
		        local7 += 1
		        System.Boolean local10 = local7 == _Menu2.CurrentTab

		        local7.ForceHilight = local10

		        if (local10 != False)

		            StunShared.UI.UIHelper.SetActive(local7, True) //(GameObject gameObject, Boolean isActive)
		        endif
                
		        ProjectM.UI.SelectAbilityMenu _Menu3 = this._Menu
		        local7 += 1
		    endif
            
		    ProjectM.UI.SelectAbilityMenu/StateToView[] views3 = _Menu2.Views

		    if (local7 >= views3.Length)
                goto INSN_1830AA1CB
            endif
		    ProjectM.UI.SelectAbilityMenu/StateToView[] views4 = _Menu2.Views
		    local7 += 1

		    if (local7 == _Menu2.CurrentTab)
                goto INSN_1830AA1B1
            endif

		    System.Boolean boolean2 = UnityEngine.Object.op_Inequality()

		    if (boolean2 == False)
                goto INSN_1830AA1B1
            endif

		    StunShared.UI.UIHelper.SetActive()

		    INSN_1830AA1B1:
		    ProjectM.UI.SelectAbilityMenu _Menu4 = this._Menu
		    local7 += 1

		    if (_Menu4 != 0)
                goto INSN_1830AA110
            endif

		    INSN_1830AA1CB:
		    ProjectM.UI.SelectAbilityMenuTab currentTab = _Menu4.CurrentTab

		    if (currentTab == 5)
                goto INSN_1830AA20E
            endif

		    if (currentTab == 6)
                goto INSN_1830AA1F7
            endif

		    this.UpdateAbilities()
		    ProjectM.UI.SelectAbilityTab _SelectAbilityTab = this._SelectAbilityTab
		    UnityEngine.UI.Image backgroundImage = _SelectAbilityTab.BackgroundImage

		    INSN_1830AA1F7:

		    backgroundImage.UpdateEmotes()
		    ProjectM.UI.SelectEmoteTab _SelectEmoteTab = this._SelectEmoteTab
		    UnityEngine.UI.Image backgroundImage2 = _SelectEmoteTab.BackgroundImage

		    INSN_1830AA20E:

		    backgroundImage2.UpdateVampirePowers()
		    ProjectM.UI.SelectShapeshiftTab _SelectShapeshiftTab = this._SelectShapeshiftTab
		    UnityEngine.UI.Image backgroundImage3 = _SelectShapeshiftTab.BackgroundImage

		    backgroundImage3.sprite = local6
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SelectAbilityMenuMapper
	System.Void UpdateVampirePowers()
		. = 18446744073709551614
		ulong local1 = 0
		ulong local6 = 0
		ulong local11 = 0
		ulong local14 = 0
		ProjectM.UI.SelectAbilityMenuMapper/<>c__DisplayClass25_0 enumeratorInstance = new ProjectM.UI.SelectAbilityMenuMapper/<>c__DisplayClass25_0()

		enumeratorInstance..ctor()
		enumeratorInstance.<>4__this = this

		Unity.Entities.World world = base.World

		ProjectM.GameDataSystem orCreateSystem = world.GetOrCreateSystem<ProjectM.GameDataSystem>()
		enumeratorInstance.gameDataSystem = orCreateSystem
		ProjectM.UI.UIDataSystem _UIDataSystem = this._UIDataSystem
		ProjectM.UI.UIDataSystem/LocalUserData localUser = _UIDataSystem.LocalUser
		enumeratorInstance.userEntity = localUser
		System.Collections.Generic.List`1<ProjectM.UI.VBloodShapeshiftEntry/Data> _BasicVampirePowersCache = this._BasicVampirePowersCache

		_BasicVampirePowersCache.Clear()
		System.Collections.Generic.List`1<ProjectM.UI.VBloodShapeshiftEntry/Data> _OtherVampirePowersCache = this._OtherVampirePowersCache

		_OtherVampirePowersCache.Clear()
		System.Collections.Generic.List`1<ProjectM.UI.VBloodShapeshiftEntry/Data> _SelectedVampirePowersCache = this._SelectedVampirePowersCache

		_SelectedVampirePowersCache.Clear()

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities
		ulong local27 = 0

		.ScheduleTimeInitialize(this, enumeratorInstance) //(SelectAbilityMenuMapper componentSystem, <>c__DisplayClass25_0 displayClass)

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>UpdateVampirePowers_LambdaJob0_entityQuery = this.<>UpdateVampirePowers_LambdaJob0_entityQuery
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.UI.SelectAbilityMenuMapper/ProjectM.UI.<>c__DisplayClass_UpdateVampirePowers_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst
		Unity.Profiling.ProfilerMarker <>UpdateVampirePowers_LambdaJob0_profilerMarker = this.<>UpdateVampirePowers_LambdaJob0_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.UI.SelectAbilityMenuMapper/ProjectM.UI.<>c__DisplayClass_UpdateVampirePowers_LambdaJob0>(local27, <>UpdateVampirePowers_LambdaJob0_entityQuery, s_RunWithoutJobSystemDelegateFieldNoBurst) //(T& jobData, EntityQuery query, JobChunkRunWithoutJobSystemDelegate functionPointer)
		ulong local34 = 0

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local27) //(IntPtr markerPtr)

		if (<>UpdateVampirePowers_LambdaJob0_entityQuery == 0)

		    .WriteToDisplayClass(enumeratorInstance) //(<>c__DisplayClass25_0 displayClass)
		    System.Comparison`1<ProjectM.UI.VBloodShapeshiftEntry/Data> comparison = new System.Comparison`1<ProjectM.UI.VBloodShapeshiftEntry/Data>()

		    comparison..ctor()

		    <>UpdateVampirePowers_LambdaJob0_entityQuery.Sort(comparison) //(Comparison`1 comparison)
		    System.Comparison`1<ProjectM.UI.VBloodShapeshiftEntry/Data> comparison2 = new System.Comparison`1<ProjectM.UI.VBloodShapeshiftEntry/Data>()

		    comparison2..ctor()

		    <>UpdateVampirePowers_LambdaJob0_entityQuery.Sort(comparison2) //(Comparison`1 comparison)
		    ulong local39 = 0
		      = comparison2.

		    [instruction error - managed method being called is null]

		    if (comparison2 != 0)

		        if ( > 0)
		              = comparison2.
		              = comparison2.
		              = comparison2.
		              = comparison2.
		              = comparison2.
		              = comparison2.
		              = comparison2.
		              = comparison2.
		              = comparison2.
		              = comparison2.
		              = comparison2.
		              = comparison2.
		              = comparison2.
		              = comparison2.
		            <>UpdateVampirePowers_LambdaJob0_entityQuery. = 0
		        endif
                
		        ulong local50 = 0

		        ProjectM.InputSystem inputSystem = ProjectM.InputHelper.GetInputSystem()
		        System.Int64 local52 = 32
		          = local34.

		        if (local34 >= )
                    goto INSN_1830AEEEC
                endif
		          = local34.
		        ulong local53 = 0

		        System.ThrowHelper.ThrowArgumentOutOfRangeException()
		          = comparison2.
		        ulong local54 = 0
		        Unity.Entities.SystemState* m_StatePtr = inputSystem.m_StatePtr
		        ProjectM.InputSettings inputSettings = inputSystem.InputSettings
		        System.Collections.Generic.List`1<ProjectM.InputSystem/InputContextState> _InputContexts = inputSystem._InputContexts
		        System.Single[] _AnalogValues = inputSystem._AnalogValues
		        Unity.Mathematics.float3 mouseWorldPosition = inputSystem.MouseWorldPosition
		        System.Single single = inputSystem.MouseWorldPositionPerspectivePlane.y
		        System.Single single2 = inputSystem.MouseWorldPositionPlayerPlane.z

		        comparison2.SetData()
		        System.Int64 local64 = 1

		        StunShared.UI.UIHelper.SetActive<ProjectM.UI.VBloodShapeshiftEntry>()
		        local34 += 1
		        local52 += 8

		        INSN_1830AEEEC:
		          = local64.

		        if (local34 >= inputSystem.DefaultInputSettings)
                    goto INSN_1830AF02B
                endif
		          = local64.
		        ulong local65 = 0

		        System.ThrowHelper.ThrowArgumentOutOfRangeException()
		          = local64.
		        ulong local66 = 0
		        Unity.Entities.SystemState* m_StatePtr2 = inputSystem.m_StatePtr
		        ProjectM.InputSettings inputSettings2 = inputSystem.InputSettings
		        System.Collections.Generic.List`1<ProjectM.InputSystem/InputContextState> _InputContexts2 = inputSystem._InputContexts
		        System.Single[] _AnalogValues2 = inputSystem._AnalogValues
		        Unity.Mathematics.float3 mouseWorldPosition2 = inputSystem.MouseWorldPosition
		        System.Single single3 = inputSystem.MouseWorldPositionPerspectivePlane.y
		        System.Single single4 = inputSystem.MouseWorldPositionPlayerPlane.z

		        local64.SetData()

		        StunShared.UI.UIHelper.SetActive<ProjectM.UI.VBloodShapeshiftEntry>()
		        local34 += 1
		        local52 += 8

		        INSN_1830AF02B:

		        Unity.Entities.World world2 = .World

		        ProjectM.PrefabCollectionSystem existingSystem = world2.GetExistingSystem<ProjectM.PrefabCollectionSystem>()
		        Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> _PrefabGuidToEntityMap = existingSystem._PrefabGuidToEntityMap
		          = existingSystem.

		        System.Boolean boolean = .TryGetValue()

		        if (boolean == False)
                    goto INSN_1830AF4BA
                endif

		        Unity.Entities.EntityManager entityManager = .EntityManager

		        System.Boolean boolean2 = .HasComponent<ProjectM.AbilityTooltipData>(local1) //(Entity entity)

		        if (boolean2 == False)
                    goto INSN_1830AF4BA
                endif

		        Unity.Entities.EntityManager entityManager2 = .EntityManager

		        ProjectM.AbilityTooltipData componentData = Unity.Entities.EntityManagerManagedComponentExtensions.GetComponentData<ProjectM.AbilityTooltipData>(entityManager2, local1) //(EntityManager manager, Entity entity)

		        Unity.Entities.EntityManager entityManager3 = .EntityManager
		          = entityManager3.

		        System.Boolean boolean3 = ProjectM.ProgressionUtility.HasUnlockedShapeshift()
		        UnityEngine.Sprite icon = componentData.Icon

		        if (boolean3 == False)
                    goto INSN_1830AF213
                endif
		          = boolean3.
		        StunLocalization.LocalizationKey name = componentData.Name

		        entityManager3.Set(name) //(LocalizationKey localizationKey)
		          = boolean3.

		        Unity.Entities.EntityManager entityManager4 = .EntityManager
		        ulong local100 = 0

		        StunLocalization.LocalizedString localizedString = .Build()
		        ProjectM.AssetGuid _LocalizationGUID = localizedString._LocalizationGUID

		        entityManager3.Set()

		        INSN_1830AF213:
		          = localizedString.
		          = localizedString.
		          = localizedString.

		        entityManager3.Set()
		          = localizedString.
		          = localizedString.

		        entityManager3.Set()
		        ulong local109 = 0
		          = localizedString.
		          = localizedString.

		        entityManager3.Set()
		        StunLocalization.LocalizationKey name2 = componentData.Name
		        ulong local117 = 0
		        ulong local118 = 0
		          = localizedString.

		        .SetData(local109, inputSystem) //(Data& data, InputSystem inputSystem)

		        StunShared.UI.UIHelper.SetActive<LocalizedText>()

		        StunShared.UI.UIHelper.SetActive<LocalizedText>()

		        StunShared.UI.UIHelper.SetActive<LocalizedText>()

		        INSN_1830AF4BA:

		        StunShared.UI.UIHelper.SetActive<LocalizedText>()

		        StunShared.UI.UIHelper.SetActive<LocalizedText>()

		        StunShared.UI.UIHelper.SetActive<LocalizedText>()

		        StunShared.UI.UIHelper.SetActive<ProjectM.UI.VBloodShapeshiftEntry>()

		        Unity.Entities.EntityManager entityManager5 = .EntityManager
		        Unity.Entities.Entity userEntity = enumeratorInstance.userEntity

		        System.Boolean boolean4 = .HasComponent<ProjectM.ShapeshiftAbility>(userEntity) //(Entity entity)

		        if (boolean4 == False)
                    goto INSN_1830AF88D
                endif
		        System.Int64 local136 = 4
		        ProjectM.InputFlag[] local137 = new ProjectM.InputFlag[4]

		        local137 = new ProjectM.InputFlag[] {288230376151711744, 576460752303423488, 1152921504606846976, 2305843009213693952}

		        ..ctor()

		        Unity.Entities.EntityManager entityManager6 = .EntityManager
		        Unity.Entities.Entity userEntity2 = enumeratorInstance.userEntity
		        ProjectM.GameDataSystem gameDataSystem = enumeratorInstance.gameDataSystem

		        ProjectM.ProgressionUtility.GetMappedShapeshiftAbilities(local11, entityManager6, userEntity2, gameDataSystem) //(NativeList`1& output, EntityManager entityManager, Entity userEntity, GameDataSystem gameDataSystem)

		        System.Int32 length = .Length

		        if (length <= 0)
                    goto INSN_1830AF88D
                endif
		        System.Int64 local145 = 0x200000000000000
		        ulong local146 = 0

		        if (local109 >= local137.Length)
                    goto INSN_1830AF67E
                endif
		        ProjectM.InputFlag inputFlag = local137[local109]

		        INSN_1830AF67E:

		        ProjectM.PrefabGUID item = .Item
		        System.Int32 local149 = item.GuidHash
		        ulong local150 = 0

		        [instruction error - managed method being called is null]
		        System.Int32 local152 = item.GuidHash

		        [instruction error - managed method being called is null]

		        if (item == 0)
                    goto INSN_1830AF719
                endif
		        ProjectM.GameDataSystem gameDataSystem2 = enumeratorInstance.gameDataSystem

		        ProjectM.ManagedDataRegistry managedDataRegistry = gameDataSystem2.ManagedDataRegistry

		        System.Boolean boolean5 = .TryGet<ProjectM.ManagedAbilityGroupData>()

		        if (boolean5 == False)
                    goto INSN_1830AF719
                endif
		          = local1.

		        INSN_1830AF719:
		        ulong local157 = 0

		        local149.Add(local146) //(T item)
		        local109 += 1

		        System.Int32 length2 = .Length

		        INSN_1830AF88D:
		        local149 = length2
		          = length2.
		          = local149.
		        ulong local163 = 0

		        System.ThrowHelper.ThrowArgumentOutOfRangeException()
		          = local149.
		        ulong local164 = 0
		          = length2.
		          = length2.
		          = length2.
		          = length2.
		          = length2.
		          = length2.
		          = length2.
		        ulong local169 = 0

		        System.Boolean boolean6 = ProjectM.UI.StunDragData.TryGetData<ProjectM.UI.VampirePowerDragData>(local1, local169) //(T& data, String type)

		        if (boolean6 == False)
                    goto INSN_1830AFAB1
                endif

		        if ( == 0)
                    goto INSN_1830AFAB1
                endif

		        [instruction error - managed method being called is null]

		        if (boolean6 == False)
                    goto INSN_1830AFAB1
                endif
		        ulong local173 = 0

		        ProjectM.UI.StunDragData.ConsumeIcon()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SelectAbilityMenuMapper
	System.Void UpdateEmotes()
		. = 18446744073709551614
		ulong local1 = 0
		ulong local4 = 0
		ulong local9 = 0
		ulong local12 = 0
		ProjectM.UI.SelectAbilityMenuMapper/<>c__DisplayClass26_0 enumeratorInstance = new ProjectM.UI.SelectAbilityMenuMapper/<>c__DisplayClass26_0()

		enumeratorInstance..ctor()
		enumeratorInstance.<>4__this = this

		Unity.Entities.World world = base.World

		ProjectM.GameDataSystem orCreateSystem = world.GetOrCreateSystem<ProjectM.GameDataSystem>()
		enumeratorInstance.gameDataSystem = orCreateSystem
		ProjectM.UI.UIDataSystem _UIDataSystem = this._UIDataSystem
		ProjectM.UI.UIDataSystem/LocalUserData localUser = _UIDataSystem.LocalUser
		System.Collections.Generic.List`1<ProjectM.UI.VBloodEmoteEntry/Data> _BasicEmotesCache = this._BasicEmotesCache

		_BasicEmotesCache.Clear()
		System.Collections.Generic.List`1<ProjectM.UI.VBloodEmoteEntry/Data> _SelectedEmotesCache = this._SelectedEmotesCache

		_SelectedEmotesCache.Clear()

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities
		ulong local24 = 0

		.ScheduleTimeInitialize(this, enumeratorInstance) //(SelectAbilityMenuMapper componentSystem, <>c__DisplayClass26_0 displayClass)

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>UpdateEmotes_LambdaJob0_entityQuery = this.<>UpdateEmotes_LambdaJob0_entityQuery
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.UI.SelectAbilityMenuMapper/ProjectM.UI.<>c__DisplayClass_UpdateEmotes_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst
		Unity.Profiling.ProfilerMarker <>UpdateEmotes_LambdaJob0_profilerMarker = this.<>UpdateEmotes_LambdaJob0_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.UI.SelectAbilityMenuMapper/ProjectM.UI.<>c__DisplayClass_UpdateEmotes_LambdaJob0>(local24, <>UpdateEmotes_LambdaJob0_entityQuery, s_RunWithoutJobSystemDelegateFieldNoBurst) //(T& jobData, EntityQuery query, JobChunkRunWithoutJobSystemDelegate functionPointer)
		ulong local31 = 0

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local24) //(IntPtr markerPtr)

		if (<>UpdateEmotes_LambdaJob0_entityQuery == 0)

		    [instruction error - managed method being called is null]
		    System.Comparison`1<ProjectM.UI.VBloodEmoteEntry/Data> comparison = new System.Comparison`1<ProjectM.UI.VBloodEmoteEntry/Data>()

		    comparison..ctor()

		    <>UpdateEmotes_LambdaJob0_entityQuery.Sort(comparison) //(Comparison`1 comparison)
		      = comparison.

		    [instruction error - managed method being called is null]

		    if (comparison != 0)

		        if ( > 0)
		              = comparison.
		              = comparison.
		              = comparison.
		              = comparison.
		              = comparison.
		              = comparison.
		              = comparison.
		            <>UpdateEmotes_LambdaJob0_entityQuery. = 0
		        endif
                
		        ulong local41 = 0

		        ProjectM.InputSystem inputSystem = ProjectM.InputHelper.GetInputSystem()
		        System.Int64 local43 = 32
		          = local41.

		        if (local31 >= )
                    goto INSN_1830AD8DD
                endif
		          = local41.
		        ulong local44 = 0

		        System.ThrowHelper.ThrowArgumentOutOfRangeException()
		          = local41.
		        ulong local45 = 0
		        Unity.Entities.SystemState* m_StatePtr = inputSystem.m_StatePtr
		        ProjectM.InputSettings inputSettings = inputSystem.InputSettings
		        System.Collections.Generic.List`1<ProjectM.InputSystem/InputContextState> _InputContexts = inputSystem._InputContexts
		        System.Single[] _AnalogValues = inputSystem._AnalogValues
		        Unity.Mathematics.float3 mouseWorldPosition = inputSystem.MouseWorldPosition
		        System.Single single = inputSystem.MouseWorldPositionPerspectivePlane.y
		        System.Single single2 = inputSystem.MouseWorldPositionPlayerPlane.z

		        local41.SetData()
		        System.Int64 local55 = 1

		        StunShared.UI.UIHelper.SetActive<ProjectM.UI.VBloodEmoteEntry>(local41, local55) //(T behaviour, Boolean isActive)
		        local31 += 1
		        local43 += 8

		        INSN_1830AD8DD:

		        Unity.Entities.World world2 = .World

		        ProjectM.PrefabCollectionSystem existingSystem = world2.GetExistingSystem<ProjectM.PrefabCollectionSystem>()
		        Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> _PrefabGuidToEntityMap = existingSystem._PrefabGuidToEntityMap
		        Unity.Collections.NativeHashMap`2<Unity.Collections.FixedString128,ProjectM.PrefabGUID> _SpawnablePrefabNameToGuidMap = existingSystem._SpawnablePrefabNameToGuidMap

		        System.Boolean boolean = .TryGetValue(_SpawnablePrefabNameToGuidMap, local1) //(TKey key, TValue& item)

		        if (boolean == False)
                    goto INSN_1830ADC7C
                endif

		        Unity.Entities.EntityManager entityManager = .EntityManager

		        System.Boolean boolean2 = .HasComponent<ProjectM.AbilityTooltipData>(local1) //(Entity entity)

		        if (boolean2 == False)
                    goto INSN_1830ADC7C
                endif

		        Unity.Entities.EntityManager entityManager2 = .EntityManager

		        ProjectM.AbilityTooltipData componentData = Unity.Entities.EntityManagerManagedComponentExtensions.GetComponentData<ProjectM.AbilityTooltipData>(entityManager2, local1) //(EntityManager manager, Entity entity)
		        UnityEngine.Sprite icon = componentData.Icon
		        UnityEngine.Sprite icon2 = componentData.Icon
		        StunLocalization.LocalizationKey name = componentData.Name

		        icon2.Set(name) //(LocalizationKey localizationKey)
		          = componentData.

		        Unity.Entities.EntityManager entityManager3 = .EntityManager

		        StunLocalization.LocalizedString localizedString = .Build()
		        ProjectM.AssetGuid _LocalizationGUID = localizedString._LocalizationGUID

		        local41.Set()
		          = localizedString.
		          = localizedString.

		        local41.Set()
		        StunLocalization.LocalizationKey name2 = componentData.Name
		        ulong local85 = 0
		        ulong local86 = 0
		          = localizedString.

		        .SetData(local31, inputSystem) //(Data& data, InputSystem inputSystem)

		        StunShared.UI.UIHelper.SetActive<LocalizedText>()

		        StunShared.UI.UIHelper.SetActive<LocalizedText>()

		        StunShared.UI.UIHelper.SetActive<LocalizedText>()

		        INSN_1830ADC7C:

		        StunShared.UI.UIHelper.SetActive<LocalizedText>()

		        StunShared.UI.UIHelper.SetActive<LocalizedText>()

		        StunShared.UI.UIHelper.SetActive<LocalizedText>()

		        StunShared.UI.UIHelper.SetActive<ProjectM.UI.VBloodEmoteEntry>()

		        Unity.Entities.EntityManager entityManager4 = .EntityManager

		        System.Boolean boolean3 = .HasComponent<ProjectM.EmoteAbility>()

		        if (boolean3 == False)
                    goto INSN_1830AE03E
                endif
		        ulong local103 = 0
		        ProjectM.InputFlag[] local104 = new ProjectM.InputFlag[local103]

		        ..ctor()

		        Unity.Entities.EntityManager entityManager5 = .EntityManager

		        ProjectM.ProgressionUtility.GetMappedEmoteAbilities()

		        System.Int32 length = .Length

		        if (length <= 0)
                    goto INSN_1830AE03E
                endif
		        System.Int64 local110 = 0x200000000000000
		        ulong local111 = 0

		        if (local31 >= local104.Length)
                    goto INSN_1830ADE2F
                endif
		        ProjectM.InputFlag inputFlag = local104[local31]

		        INSN_1830ADE2F:

		        ProjectM.PrefabGUID item = .Item
		        System.Int32 local114 = item.GuidHash
		        ulong local115 = 0

		        [instruction error - managed method being called is null]
		        System.Int32 local117 = item.GuidHash

		        [instruction error - managed method being called is null]

		        if (item == 0)
                    goto INSN_1830ADECA
                endif
		        ProjectM.GameDataSystem gameDataSystem = enumeratorInstance.gameDataSystem

		        ProjectM.ManagedDataRegistry managedDataRegistry = gameDataSystem.ManagedDataRegistry

		        System.Boolean boolean4 = .TryGet<ProjectM.ManagedAbilityGroupData>()

		        if (boolean4 == False)
                    goto INSN_1830ADECA
                endif
		          = local1.

		        INSN_1830ADECA:
		        ulong local122 = 0

		        local114.Add(local111) //(T item)
		        local31 += 1

		        System.Int32 length2 = .Length

		        INSN_1830AE03E:
		        local114 = length2
		        System.Int64 local127 = 32
		          = length2.
		          = local114.
		        ulong local128 = 0

		        System.ThrowHelper.ThrowArgumentOutOfRangeException()
		          = local114.
		        ulong local129 = 0
		          = length2.
		          = length2.
		          = length2.
		          = length2.
		          = length2.
		          = length2.
		          = length2.
		        ulong local134 = 0

		        System.Boolean boolean5 = ProjectM.UI.StunDragData.TryGetData<ProjectM.UI.VampirePowerDragData>(local1, local134) //(T& data, String type)

		        if (boolean5 == False)
                    goto INSN_1830AE261
                endif

		        if ( == 0)
                    goto INSN_1830AE261
                endif

		        [instruction error - managed method being called is null]

		        if (boolean5 == False)
                    goto INSN_1830AE261
                endif
		        ulong local138 = 0

		        ProjectM.UI.StunDragData.ConsumeIcon()
		        ulong local140 = 0

		        [instruction error - managed method being called is null]
		        ulong local142 = 0

		        ..ctor(local140) //(T value)

		        INSN_1830AE261:

		        local114.SetData()

		        StunShared.UI.UIHelper.SetActive<ProjectM.UI.VBloodEmoteEntry>()
		        local31 += 1
		        local127 += 8

		        inputSystem.GetKeyInputMap()
		        System.Single single3 = inputSystem.MouseWorldPosition.z

		        UnityEngine.GameObject gameObject = single3.gameObject
		        ulong local151 = 0

		        System.Boolean boolean6 = UnityEngine.Object.op_Inequality(local1, local151) //(Object x, Object y)

		        StunShared.UI.UIHelper.SetActive(gameObject, boolean6) //(GameObject gameObject, Boolean isActive)
		          = gameObject.

		        UnityEngine.GameObject gameObject2 = gameObject.gameObject
		        ulong local157 = 0

		        System.Boolean boolean7 = UnityEngine.Object.op_Equality(local1, local157) //(Object x, Object y)

		        StunShared.UI.UIHelper.SetActive(gameObject2, boolean7) //(GameObject gameObject, Boolean isActive)
		        ulong local161 = 0

		        System.Boolean boolean8 = UnityEngine.Object.op_Inequality(local1, local161) //(Object x, Object y)

		        if (boolean8 != False)
                    goto INSN_1830AE41B
                endif
		          = boolean8.

		        StunLocalization.LocalizedKeyValue localizedKeyValue = StunLocalization.LocalizedKeyValue.Create(local142, "hotkey") //(String key, String value)
		        System.String format = localizedKeyValue.IntValue.Format
		        System.String format2 = localizedKeyValue.FloatValue.Format
		        System.Type _ValueType = localizedKeyValue._ValueType

		        gameObject2.SetKeyValue()

		        INSN_1830AE41B:
		          = localizedKeyValue.

		        gameObject2.sprite = local1
		          = localizedKeyValue.

		        StunLocalization.LocalizedKeyValue localizedKeyValue2 = StunLocalization.LocalizedKeyValue.Create(local142, "hotkey") //(String key, String value)
		        System.String format3 = localizedKeyValue2.IntValue.Format
		        System.String format4 = localizedKeyValue2.FloatValue.Format
		        System.Type _ValueType2 = localizedKeyValue2._ValueType

		        gameObject2.SetKeyValue()
		        return
		        throw new System.NullReferenceException()
		    endif
            



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SelectAbilityMenuMapper
	System.Void UpdateAbilities()
		. = 18446744073709551614
		ulong local1 = 0
		ulong local2 = 0
		System.Int32 120 = 120
		System.Int32 120 = 120
		ulong local5 = 0
		System.Int32 120 = 120
		System.Int32 120 = 120
		System.Int32 80 = 80
		ulong local9 = 0
		ProjectM.UI.SelectAbilityMenuMapper/<>c__DisplayClass27_0 enumeratorInstance = new ProjectM.UI.SelectAbilityMenuMapper/<>c__DisplayClass27_0()

		enumeratorInstance..ctor()
		enumeratorInstance.<>4__this = this

		Unity.Entities.World world = base.World

		ProjectM.GameDataSystem orCreateSystem = world.GetOrCreateSystem<ProjectM.GameDataSystem>()
		enumeratorInstance.gameDataSystem = orCreateSystem
		ProjectM.UI.UIDataSystem _UIDataSystem = this._UIDataSystem
		ProjectM.UI.UIDataSystem/LocalUserData localUser = _UIDataSystem.LocalUser
		enumeratorInstance.userEntity = localUser
		ProjectM.UI.UIDataSystem _UIDataSystem2 = this._UIDataSystem
		Unity.Entities.Entity characterEntity = _UIDataSystem2.LocalUser.CharacterEntity
		enumeratorInstance.characterEntity = characterEntity
		enumeratorInstance.expectedSchool = local1
		System.Collections.Generic.List`1<ProjectM.UI.VBloodAbilityEntry/Data> _BasicVBloodAbilityEntriesCache = this._BasicVBloodAbilityEntriesCache

		_BasicVBloodAbilityEntriesCache.Clear()
		System.Collections.Generic.List`1<ProjectM.UI.VBloodAbilityEntry/Data> _TravelVBloodAbilityEntriesCache = this._TravelVBloodAbilityEntriesCache

		_TravelVBloodAbilityEntriesCache.Clear()
		System.Collections.Generic.List`1<ProjectM.UI.VBloodAbilityEntry/Data> _UltimateVBloodAbilityEntriesCache = this._UltimateVBloodAbilityEntriesCache

		_UltimateVBloodAbilityEntriesCache.Clear()
		System.Collections.Generic.List`1<ProjectM.UI.VBloodAbilityEntry/Data> _SelectedVBloodAbilitiesCache = this._SelectedVBloodAbilitiesCache

		_SelectedVBloodAbilitiesCache.Clear()
		ProjectM.UI.SelectAbilityMenu _Menu = this._Menu
		ProjectM.UI.SelectAbilityMenuTab currentTab = _Menu.CurrentTab

		if (currentTab <= 6)
		    _SelectedVBloodAbilitiesCache += constant67
		    enumeratorInstance.expectedSchool = local1
		    enumeratorInstance.expectedSchool = 1
		    enumeratorInstance.expectedSchool = 2
		    enumeratorInstance.expectedSchool = 4
		    enumeratorInstance.expectedSchool = 3
		endif
        

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities
		System.Int32 80 = 80

		.ScheduleTimeInitialize(this, enumeratorInstance) //(SelectAbilityMenuMapper componentSystem, <>c__DisplayClass27_0 displayClass)

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>UpdateAbilities_LambdaJob0_entityQuery = this.<>UpdateAbilities_LambdaJob0_entityQuery
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.UI.SelectAbilityMenuMapper/ProjectM.UI.<>c__DisplayClass_UpdateAbilities_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst
		Unity.Profiling.ProfilerMarker <>UpdateAbilities_LambdaJob0_profilerMarker = this.<>UpdateAbilities_LambdaJob0_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.UI.SelectAbilityMenuMapper/ProjectM.UI.<>c__DisplayClass_UpdateAbilities_LambdaJob0>()
		System.Int64 local35 = 1
		ulong local36 = 0

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		if (local35 != 0)
            goto INSN_1830ACDB3
        endif

		if (local35 == 0)
            goto INSN_1830AB3BB
        endif
		System.UInt32 local38 = local35 - 1

		INSN_1830AB3BB:

		.WriteToDisplayClass(enumeratorInstance) //(<>c__DisplayClass27_0 displayClass)
		System.Comparison`1<ProjectM.UI.VBloodAbilityEntry/Data> comparison = new System.Comparison`1<ProjectM.UI.VBloodAbilityEntry/Data>()

		comparison..ctor()

		s_RunWithoutJobSystemDelegateFieldNoBurst.Sort(comparison) //(Comparison`1 comparison)
		System.Comparison`1<ProjectM.UI.VBloodAbilityEntry/Data> comparison2 = new System.Comparison`1<ProjectM.UI.VBloodAbilityEntry/Data>()

		comparison2..ctor()

		s_RunWithoutJobSystemDelegateFieldNoBurst.Sort(comparison2) //(Comparison`1 comparison)
		System.Comparison`1<ProjectM.UI.VBloodAbilityEntry/Data> comparison3 = new System.Comparison`1<ProjectM.UI.VBloodAbilityEntry/Data>()

		comparison3..ctor()

		s_RunWithoutJobSystemDelegateFieldNoBurst.Sort(comparison3) //(Comparison`1 comparison)
		  = comparison3.

		[instruction error - managed method being called is null]

		if (comparison3 == 0)
            goto INSN_1830AB6DC
        endif

		if ( != 0xFFFFFFFFFFFFFFFF)
            goto INSN_1830AB6DC
        endif

		if ( <= 0)
            goto INSN_1830AB6DC
        endif
		  = comparison3.
		  = comparison3.
		  = comparison3.
		  = comparison3.
		  = comparison3.
		  = comparison3.
		  = comparison3.
		  = comparison3.
		  = comparison3.
		  = comparison3.
		  = comparison3.
		  = comparison3.
		  = comparison3.
		  = comparison3.
		  = comparison3.
		  = comparison3.
		  = comparison3.
		  = comparison3.
		s_RunWithoutJobSystemDelegateFieldNoBurst. = 0

		INSN_1830AB6DC:
		ulong local59 = 0

		ProjectM.InputSystem inputSystem = ProjectM.InputHelper.GetInputSystem()

		Unity.Entities.World world2 = .World

		ProjectM.PrefabCollectionSystem existingSystem = world2.GetExistingSystem<ProjectM.PrefabCollectionSystem>()
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> _PrefabGuidToEntityMap = existingSystem._PrefabGuidToEntityMap
		ProjectM.PrefabGUID playerTeamPrefabGUID = existingSystem.PlayerTeamPrefabGUID

		System.Boolean boolean = .TryGetValue(playerTeamPrefabGUID, local1) //(TKey key, TValue& item)

		if (boolean != False)
            goto INSN_1830AB82A
        endif
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> _PrefabGuidToEntityMap2 = existingSystem._PrefabGuidToEntityMap
		  = boolean.

		System.Boolean boolean2 = .TryGetValue(playerTeamPrefabGUID, local1) //(TKey key, TValue& item)

		if (boolean2 != False)
            goto INSN_1830AB82A
        endif
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> _PrefabGuidToEntityMap3 = existingSystem._PrefabGuidToEntityMap
		  = boolean2.
		  = boolean2.
		  = boolean2.
		  = boolean2.

		System.Boolean boolean3 = .TryGetValue(playerTeamPrefabGUID, local1) //(TKey key, TValue& item)

		if (boolean3 == False)
            goto INSN_1830ABF78
        endif

		INSN_1830AB82A:

		Unity.Entities.EntityManager entityManager = .EntityManager

		System.Boolean boolean4 = EntityManagerExtensions.TryGetComponentData<ProjectM.VBloodAbilityData>(entityManager, local1, local1) //(EntityManager entityManager, Entity entity, T& component)

		if (boolean4 == False)
            goto INSN_1830ABF78
        endif

		Unity.Entities.EntityManager entityManager2 = .EntityManager

		System.Boolean boolean5 = .HasComponent<ProjectM.AbilityTooltipData>(local1) //(Entity entity)

		if (boolean5 == False)
            goto INSN_1830ABF78
        endif

		Unity.Entities.EntityManager entityManager3 = .EntityManager

		ProjectM.AbilityTooltipData componentData = Unity.Entities.EntityManagerManagedComponentExtensions.GetComponentData<ProjectM.AbilityTooltipData>(entityManager3, local1) //(EntityManager manager, Entity entity)
		  = entityManager3.

		StunShared.UI.UIHelper.SetActive<LocalizedText>()
		  = entityManager3.

		StunShared.UI.UIHelper.SetActive<LocalizedText>()
		  = entityManager3.

		StunShared.UI.UIHelper.SetActive<LocalizedText>()

		Unity.Entities.EntityManager entityManager4 = .EntityManager
		Unity.Entities.Entity userEntity = enumeratorInstance.userEntity

		System.Boolean boolean6 = ProjectM.ProgressionUtility.TryGetProgressionEntity(entityManager4, userEntity, local1) //(EntityManager entityManager, Entity user, Entity& progressionEntity)

		if (boolean6 == False)
            goto INSN_1830ACD8A
        endif

		Unity.Entities.EntityManager entityManager5 = .EntityManager

		ProjectM.PrefabGUID componentData2 = .GetComponentData<ProjectM.PrefabGUID>(local1) //(Entity entity)
		System.Int32 local91 = componentData2.GuidHash

		Unity.Entities.EntityManager entityManager6 = .EntityManager

		Unity.Entities.DynamicBuffer`1<ProjectM.UnlockedAbilityElement> buffer = .GetBuffer<ProjectM.UnlockedAbilityElement>()

		System.Int32 length = .Length

		if (length <= 0)
            goto INSN_1830ABA26
        endif

		ProjectM.UnlockedAbilityElement item = .Item
		ProjectM.PrefabGUID local100 = item.UnlockedAbility

		[instruction error - managed method being called is null]

		if (item != 0)
            goto INSN_1830ABA23
        endif
		local36 += 1

		System.Int32 length2 = .Length

		INSN_1830ABA23:
		System.Int64 local102 = 1

		INSN_1830ABA26:
		UnityEngine.Sprite icon = componentData.Icon

		if (local102 == 0)
            goto INSN_1830ABAFC
        endif
		  = icon.
		StunLocalization.LocalizationKey name = componentData.Name

		.Set(name) //(LocalizationKey localizationKey)
		  = icon.

		Unity.Entities.EntityManager entityManager7 = .EntityManager

		StunLocalization.LocalizedString localizedString = .Build()
		ProjectM.AssetGuid _LocalizationGUID = localizedString._LocalizationGUID

		local102.Set()

		INSN_1830ABAFC:
		  = localizedString.
		  = localizedString.
		  = localizedString.

		local102.Set()
		  = localizedString.
		  = localizedString.

		local102.Set()
		System.Int32 120 = 120
		StunLocalization.LocalizationKey name2 = componentData.Name
		ulong local120 = 0
		ulong local121 = 0

		if (local1 == 7)
            goto INSN_1830ABE97
        endif

		if (local1 == 2)
            goto INSN_1830ABDB6
        endif

		StunShared.UI.UIHelper.SetActive<ProjectM.UI.VBloodAbilityEntry>()

		StunShared.UI.UIHelper.SetActive<ProjectM.UI.VBloodAbilityEntry>()

		StunShared.UI.UIHelper.SetActive<ProjectM.UI.VBloodAbilityEntry>()

		.SetData()
		  = local1.
		  = local1.

		.Set()

		INSN_1830ABDB6:

		StunShared.UI.UIHelper.SetActive<ProjectM.UI.VBloodAbilityEntry>()

		StunShared.UI.UIHelper.SetActive<ProjectM.UI.VBloodAbilityEntry>()

		StunShared.UI.UIHelper.SetActive<ProjectM.UI.VBloodAbilityEntry>()

		.SetData()
		  = local1.
		  = local1.

		.Set()

		INSN_1830ABE97:

		StunShared.UI.UIHelper.SetActive<ProjectM.UI.VBloodAbilityEntry>()

		StunShared.UI.UIHelper.SetActive<ProjectM.UI.VBloodAbilityEntry>()

		StunShared.UI.UIHelper.SetActive<ProjectM.UI.VBloodAbilityEntry>()

		.SetData()
		  = local1.
		  = local1.

		.Set()

		INSN_1830ABF78:

		StunShared.UI.UIHelper.SetActive<LocalizedText>()

		StunShared.UI.UIHelper.SetActive<LocalizedText>()

		StunShared.UI.UIHelper.SetActive<LocalizedText>()

		StunShared.UI.UIHelper.SetActive<ProjectM.UI.VBloodAbilityEntry>()

		StunShared.UI.UIHelper.SetActive<ProjectM.UI.VBloodAbilityEntry>()

		StunShared.UI.UIHelper.SetActive<ProjectM.UI.VBloodAbilityEntry>()

		StunShared.UI.UIHelper.SetActive<LocalizedText>()

		StunShared.UI.UIHelper.SetActive<LocalizedText>()
		  = local1.
		  = local1.

		.Set()

		if (local1 <= 1)
            goto INSN_1830AC1F6
        endif

		if (local1 == 2)
            goto INSN_1830AC181
        endif

		if (local1 != 3)
            goto INSN_1830AC287
        endif

		StunShared.UI.UIHelper.SetActive<ProjectM.UI.VBloodAbilityEntry>()

		StunShared.UI.UIHelper.SetActive<ProjectM.UI.VBloodAbilityEntry>()

		StunShared.UI.UIHelper.SetActive<ProjectM.UI.VBloodAbilityEntry>()

		INSN_1830AC181:

		StunShared.UI.UIHelper.SetActive<ProjectM.UI.VBloodAbilityEntry>()

		StunShared.UI.UIHelper.SetActive<ProjectM.UI.VBloodAbilityEntry>()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SelectAbilityMenuMapper
	System.Int32 SortUnlockedVBloodAbilities(ProjectM.UI.VBloodAbilityEntry/Data x, ProjectM.UI.VBloodAbilityEntry/Data y)
		  = x.

		if ( != 0)
		      = y.

		    if ( == 0)
		        return -1
		    endif
            
		      = y.

		    if ( == 0)
                goto INSN_1830AA477
            endif
		      = x.

		    if ( != 0)
                goto INSN_1830AA477
            endif
		    return 1

		    INSN_1830AA477:
		      = x.

		    System.String string = StunLocalization.Localization.Get()

		    System.String string2 = StunLocalization.Localization.Get()
		    System.Int32 4 = 4

		    System.Int32 int32 = System.String.Compare(string, string2, 4) //(String strA, String strB, StringComparison comparisonType)
		    return int32



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SelectAbilityMenuMapper
	System.Int32 SortUnlockedVampirePowers(ProjectM.UI.VBloodShapeshiftEntry/Data x, ProjectM.UI.VBloodShapeshiftEntry/Data y)
		  = x.

		if ( != 0)
		      = y.

		    if ( == 0)
		        return -1
		    endif
            
		      = y.

		    if ( == 0)
                goto INSN_1830AA329
            endif
		      = x.

		    if ( != 0)
                goto INSN_1830AA329
            endif
		    return 1

		    INSN_1830AA329:
		      = x.

		    System.String string = StunLocalization.Localization.Get()

		    System.String string2 = StunLocalization.Localization.Get()
		    System.Int32 4 = 4

		    System.Int32 int32 = System.String.Compare(string, string2, 4) //(String strA, String strB, StringComparison comparisonType)
		    return int32



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SelectAbilityMenuMapper
	System.Int32 SortEmotes(ProjectM.UI.VBloodEmoteEntry/Data x, ProjectM.UI.VBloodEmoteEntry/Data y)
		  = x.

		if ( != 0)
		      = y.

		    if ( == 0)
		        return -1
		    endif
            
		      = y.

		    if ( == 0)
                goto INSN_1830AA329
            endif
		      = x.

		    if ( != 0)
                goto INSN_1830AA329
            endif
		    return 1

		    INSN_1830AA329:
		      = x.

		    System.String string = StunLocalization.Localization.Get()

		    System.String string2 = StunLocalization.Localization.Get()
		    System.Int32 4 = 4

		    System.Int32 int32 = System.String.Compare(string, string2, 4) //(String strA, String strB, StringComparison comparisonType)
		    return int32



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SelectAbilityMenuMapper
	System.Void .ctor()
		System.Collections.Generic.List`1<ProjectM.UI.VBloodAbilityEntry/Data> list = new System.Collections.Generic.List`1<ProjectM.UI.VBloodAbilityEntry/Data>()

		list..ctor()
		this._BasicVBloodAbilityEntriesCache = list
		System.Collections.Generic.List`1<ProjectM.UI.VBloodAbilityEntry/Data> list2 = new System.Collections.Generic.List`1<ProjectM.UI.VBloodAbilityEntry/Data>()

		list2..ctor()
		this._UpperBasicVBloodAbilityEntriesCache = list2
		System.Collections.Generic.List`1<ProjectM.UI.VBloodAbilityEntry/Data> list3 = new System.Collections.Generic.List`1<ProjectM.UI.VBloodAbilityEntry/Data>()

		list3..ctor()
		this._LowerBasicVBloodAbilityEntriesCache = list3
		System.Collections.Generic.List`1<ProjectM.UI.VBloodAbilityEntry/Data> list4 = new System.Collections.Generic.List`1<ProjectM.UI.VBloodAbilityEntry/Data>()

		list4..ctor()
		this._TravelVBloodAbilityEntriesCache = list4
		System.Collections.Generic.List`1<ProjectM.UI.VBloodAbilityEntry/Data> list5 = new System.Collections.Generic.List`1<ProjectM.UI.VBloodAbilityEntry/Data>()

		list5..ctor()
		this._UltimateVBloodAbilityEntriesCache = list5
		System.Collections.Generic.List`1<ProjectM.UI.VBloodAbilityEntry/Data> list6 = new System.Collections.Generic.List`1<ProjectM.UI.VBloodAbilityEntry/Data>()

		list6..ctor()
		this._SelectedVBloodAbilitiesCache = list6
		System.Collections.Generic.List`1<ProjectM.UI.VBloodShapeshiftEntry/Data> list7 = new System.Collections.Generic.List`1<ProjectM.UI.VBloodShapeshiftEntry/Data>()

		list7..ctor()
		this._BasicVampirePowersCache = list7
		System.Collections.Generic.List`1<ProjectM.UI.VBloodShapeshiftEntry/Data> list8 = new System.Collections.Generic.List`1<ProjectM.UI.VBloodShapeshiftEntry/Data>()

		list8..ctor()
		this._OtherVampirePowersCache = list8
		System.Collections.Generic.List`1<ProjectM.UI.VBloodShapeshiftEntry/Data> list9 = new System.Collections.Generic.List`1<ProjectM.UI.VBloodShapeshiftEntry/Data>()

		list9..ctor()
		this._SelectedVampirePowersCache = list9
		System.Collections.Generic.List`1<ProjectM.UI.VBloodEmoteEntry/Data> list10 = new System.Collections.Generic.List`1<ProjectM.UI.VBloodEmoteEntry/Data>()

		list10..ctor()
		this._BasicEmotesCache = list10
		System.Collections.Generic.List`1<ProjectM.UI.VBloodEmoteEntry/Data> list11 = new System.Collections.Generic.List`1<ProjectM.UI.VBloodEmoteEntry/Data>()

		list11..ctor()
		this._SelectedEmotesCache = list11

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SelectAbilityMenuMapper
	System.Void <OnStartRunning>b__19_0(Unity.Entities.Entity entity, ProjectM.UI.SelectAbilityMenu menu)
		ProjectM.UI.SelectAbilityMenu _Menu = this._Menu
		ulong local5 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(_Menu, local5) //(Object x, Object y)

		if (boolean == False)

		    this.InitializeMenu(menu) //(SelectAbilityMenu menu)
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SelectAbilityMenuMapper
	System.Void <InitializeMenu>b__20_0(System.Int32 abilityIndex, ProjectM.PrefabGUID abilityId)
		System.Int32 local3 = abilityId.GuidHash

		Unity.Entities.EntityManager entityManager = base.EntityManager
		System.Boolean local6 = abilityIndex != 1

		ProjectM.EventHelper.TryActivateVBloodAbility()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SelectAbilityMenuMapper
	System.Void OnCreateForCompiler()

		base..ctor()
		Unity.Entities.EntityQueryDesc[] local2 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local2[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local5 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.UI.SelectAbilityMenu>()
		local5[0] = componentType
		entityQueryDesc.All = local5

		[instruction error - managed method being called is null]
		this.<>OnStartRunning_LambdaJob0_entityQuery = constant40
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local10 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local10, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.UI.SelectAbilityMenuMapper/ProjectM.UI.<>c__DisplayClass_OnStartRunning_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		ulong local11 = 0
		ulong local12 = 0
		ulong local13 = 0
		System.Int32 constant46 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnStartRunning_LambdaJob0", {'constant46' (constant value of type System.UInt16)}, local11, local13) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnStartRunning_LambdaJob0_profilerMarker = intPtr
		Unity.Entities.EntityQueryDesc[] local15 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc2 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc2..ctor()
		local15[0] = entityQueryDesc2
		Unity.Entities.ComponentType[] local18 = new Unity.Entities.ComponentType[3]

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<Unity.Entities.Prefab>()
		local18[0] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.VBloodShapeshiftData>()
		local18[1] = componentType3

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadOnly<ProjectM.PrefabGUID>()
		local18[2] = componentType4
		entityQueryDesc2.All = local18

		[instruction error - managed method being called is null]
		this.<>UpdateVampirePowers_LambdaJob0_entityQuery = constant70
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate2 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local25 = 0

		jobChunkRunWithoutJobSystemDelegate2..ctor(local25, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.UI.SelectAbilityMenuMapper/ProjectM.UI.<>c__DisplayClass_UpdateVampirePowers_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate2
		ulong local26 = 0
		ulong local27 = 0
		System.Int32 constant76 = 1

		System.IntPtr intPtr2 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("UpdateVampirePowers_LambdaJob0", {'constant76' (constant value of type System.UInt16)}, local26, local27) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>UpdateVampirePowers_LambdaJob0_profilerMarker = intPtr2
		Unity.Entities.EntityQueryDesc[] local29 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc3 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc3..ctor()
		local29[0] = entityQueryDesc3
		Unity.Entities.ComponentType[] local32 = new Unity.Entities.ComponentType[3]

		Unity.Entities.ComponentType componentType5 = Unity.Entities.ComponentType.ReadOnly<Unity.Entities.Prefab>()
		local32[0] = componentType5

		Unity.Entities.ComponentType componentType6 = Unity.Entities.ComponentType.ReadOnly<ProjectM.VBloodEmoteData>()
		local32[1] = componentType6

		Unity.Entities.ComponentType componentType7 = Unity.Entities.ComponentType.ReadOnly<ProjectM.PrefabGUID>()
		local32[2] = componentType7
		entityQueryDesc3.All = local32

		[instruction error - managed method being called is null]
		this.<>UpdateEmotes_LambdaJob0_entityQuery = constant100
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate3 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local39 = 0

		jobChunkRunWithoutJobSystemDelegate3..ctor(local39, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.UI.SelectAbilityMenuMapper/ProjectM.UI.<>c__DisplayClass_UpdateEmotes_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate3
		ulong local40 = 0
		ulong local41 = 0
		System.Int32 constant106 = 1

		System.IntPtr intPtr3 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("UpdateEmotes_LambdaJob0", {'constant106' (constant value of type System.UInt16)}, local40, local41) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>UpdateEmotes_LambdaJob0_profilerMarker = intPtr3
		Unity.Entities.EntityQueryDesc[] local43 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc4 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc4..ctor()
		local43[0] = entityQueryDesc4
		Unity.Entities.ComponentType[] local46 = new Unity.Entities.ComponentType[3]

		Unity.Entities.ComponentType componentType8 = Unity.Entities.ComponentType.ReadOnly<Unity.Entities.Prefab>()
		local46[0] = componentType8

		Unity.Entities.ComponentType componentType9 = Unity.Entities.ComponentType.ReadOnly<ProjectM.VBloodAbilityData>()
		local46[1] = componentType9

		Unity.Entities.ComponentType componentType10 = Unity.Entities.ComponentType.ReadOnly<ProjectM.PrefabGUID>()
		local46[2] = componentType10
		entityQueryDesc4.All = local46

		[instruction error - managed method being called is null]
		this.<>UpdateAbilities_LambdaJob0_entityQuery = constant130
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate4 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local53 = 0

		jobChunkRunWithoutJobSystemDelegate4..ctor(local53, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.UI.SelectAbilityMenuMapper/ProjectM.UI.<>c__DisplayClass_UpdateAbilities_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate4
		ulong local54 = 0
		ulong local55 = 0
		System.Int32 constant136 = 1

		System.IntPtr intPtr4 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("UpdateAbilities_LambdaJob0", {'constant136' (constant value of type System.UInt16)}, local54, local55) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>UpdateAbilities_LambdaJob0_profilerMarker = intPtr4
		Unity.Entities.EntityQueryDesc[] local57 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc5 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc5..ctor()
		local57[0] = entityQueryDesc5
		Unity.Entities.ComponentType[] local60 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType11 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Buff>()
		local60[0] = componentType11

		Unity.Entities.ComponentType componentType12 = Unity.Entities.ComponentType.ReadOnly<ProjectM.VBloodAbilityReplaceBuff>()
		local60[1] = componentType12
		entityQueryDesc5.All = local60

		[instruction error - managed method being called is null]
		this.<>UpdateAbilities_LambdaJob1_entityQuery = constant157
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate5 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local66 = 0

		jobChunkRunWithoutJobSystemDelegate5..ctor(local66, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.UI.SelectAbilityMenuMapper/ProjectM.UI.<>c__DisplayClass_UpdateAbilities_LambdaJob1.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate5
		ulong local67 = 0
		ulong local68 = 0
		System.Int32 constant163 = 1

		System.IntPtr intPtr5 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("UpdateAbilities_LambdaJob1", {'constant163' (constant value of type System.UInt16)}, local67, local68) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>UpdateAbilities_LambdaJob1_profilerMarker = intPtr5
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SelectAbilityMenuMapper
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnStartRunning_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.UI.SelectAbilityMenu>()
		local4[0] = componentType
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant25
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SelectAbilityMenuMapper
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForUpdateVampirePowers_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[3]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<Unity.Entities.Prefab>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.VBloodShapeshiftData>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.PrefabGUID>()
		local4[2] = componentType3
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant31
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SelectAbilityMenuMapper
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForUpdateEmotes_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[3]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<Unity.Entities.Prefab>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.VBloodEmoteData>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.PrefabGUID>()
		local4[2] = componentType3
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant31
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SelectAbilityMenuMapper
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForUpdateAbilities_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[3]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<Unity.Entities.Prefab>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.VBloodAbilityData>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.PrefabGUID>()
		local4[2] = componentType3
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant31
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SelectAbilityMenuMapper
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForUpdateAbilities_LambdaJob1_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Buff>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.VBloodAbilityReplaceBuff>()
		local4[1] = componentType2
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant28
		return componentSystem
		throw new System.NullReferenceException()


