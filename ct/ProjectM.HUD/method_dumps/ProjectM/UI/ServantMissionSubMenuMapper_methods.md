Type: ServantMissionSubMenuMapper


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ServantMissionSubMenuMapper
	System.Void OnCreate()

		if (constant1 == 0)
		endif
        

		Unity.Entities.EntityManager entityManager = base.EntityManager

		SingletonAccessor`1<T> singletonAccessor = SingletonAccessor`1.Create()
		this._BalanceSettings = constant11

		Unity.Entities.World world = base.World

		ProjectM.GameDataSystem existingSystem = world.GetExistingSystem<ProjectM.GameDataSystem>()
		this._GameDataSystem = existingSystem

		Unity.Entities.World world2 = base.World

		ProjectM.PrefabCollectionSystem existingSystem2 = world2.GetExistingSystem<ProjectM.PrefabCollectionSystem>()
		this._PrefabCollectionSystem = existingSystem2
		ulong local10 = 0
		System.Int32 4 = 4

		..ctor(4) //(Allocator allocator)
		ulong local11 = 0
		this._ServantList = local10
		System.Int32 4 = 4

		..ctor(4) //(Allocator allocator)
		this._CachedTeamsChecked = local11

		Unity.Entities.EntityManager entityManager2 = base.EntityManager

		SingletonAccessor`1<T> singletonAccessor2 = SingletonAccessor`1.Create()
		this._ServantMissionSettingsAccessor = constant26

		Unity.Entities.EntityManager entityManager3 = base.EntityManager

		SingletonAccessor`1<T> singletonAccessor3 = SingletonAccessor`1.Create()
		ulong local18 = 0
		this._ServerTimeAccessor = constant29

		ProjectM.InputSystem inputSystem = ProjectM.InputHelper.GetInputSystem()
		this._InputSystem = inputSystem
		Unity.Entities.EntityQuery _Query = this._Query

		base.RequireForUpdate(_Query) //(EntityQuery query)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ServantMissionSubMenuMapper
	System.Void OnDestroy()

		.Dispose()

		.Dispose()

		.Dispose()

		.Dispose()

		.Dispose()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ServantMissionSubMenuMapper
	System.Void OnStopRunning()
		ProjectM.InputSystem _InputSystem = this._InputSystem

		_InputSystem.RemoveInputContext(this) //(IInputContext inputContext)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ServantMissionSubMenuMapper
	System.Void GetConsumedInputs(ProjectM.ControllerType controllerType, ProjectM.InputFlag& keyFlags, ProjectM.AnalogInput& analogFlags)



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ServantMissionSubMenuMapper
	System.Void HandleInput(ProjectM.InputState inputState)
		ProjectM.UI.ServantMissionSubMenu _ServantMissionSubMenu = this._ServantMissionSubMenu
		ulong local4 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(_ServantMissionSubMenu, local4) //(Object x, Object y)

		if (boolean != False)
		    ProjectM.UI.ServantMissionSubMenu _ServantMissionSubMenu2 = this._ServantMissionSubMenu
		    ProjectM.UI.GridSelectionGroup`2<MissionPerkEntry,MissionPerkEntry/Data> missionPerkGroup = _ServantMissionSubMenu2.MissionPerkGroup
		      = inputState.
		      = inputState.

		    missionPerkGroup.HandleInput(local4) //(InputState inputState)
		    ProjectM.UI.GridSelectionGroup`2<MissionServantEntry,MissionServantEntry/Data> missionAssignedServantGroup = _ServantMissionSubMenu2.MissionAssignedServantGroup
		      = inputState.
		      = inputState.

		    missionAssignedServantGroup.HandleInput(local4) //(InputState inputState)
		    ProjectM.UI.GridSelectionGroup`2<MissionLootResultEntry,MissionLootResultEntry/Data> missionLootResultGroup = _ServantMissionSubMenu2.MissionLootResultGroup
		      = inputState.
		      = inputState.

		    missionLootResultGroup.HandleInput(local4) //(InputState inputState)
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ServantMissionSubMenuMapper
	System.Boolean TryGetLocalPlayer(Unity.Entities.Entity& localPlayer, Unity.Entities.Entity& localUser)
		ulong local3 = 0

		System.Boolean boolean = base.HasSingleton<ProjectM.Network.LocalUser>()

		if (boolean != False)

		    Unity.Entities.Entity singletonEntity = .GetSingletonEntity()
		    localUser.Index = singletonEntity

		    Unity.Entities.EntityManager entityManager = base.EntityManager

		    ProjectM.Controller componentData = .GetComponentData<ProjectM.Controller>()
		    System.Int32 version = componentData.PreviouslyControlled.Version

		    System.Boolean boolean2 = .TryGetSyncedEntity(localPlayer) //(Entity& entity)

		    if (boolean2 == False)
                goto INSN_18237FB6B
            endif

		    Unity.Entities.EntityManager entityManager2 = base.EntityManager

		    System.Boolean boolean3 = .Exists()
		    return boolean3
		endif
        
		ulong local18 = 0

		[instruction error - managed method being called is null]
		ulong local19 = 0
		localUser.Index = boolean

		[instruction error - managed method being called is null]
		localPlayer.Index = boolean

		INSN_18237FB6B:
		ulong local20 = 0
		return local20



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ServantMissionSubMenuMapper
	System.Void OnStartRunning()
		. = 18446744073709551614
		ulong local1 = 0
		ulong local2 = 0
		ProjectM.InputSystem _InputSystem = this._InputSystem

		Unity.Entities.World world = base.World

		_InputSystem.AddInputContext(this, world, 513) //(IInputContext inputContext, World contextOwner, Int32 order)

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities
		ulong local8 = 0

		.ScheduleTimeInitialize(this) //(ServantMissionSubMenuMapper componentSystem)

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>OnStartRunning_LambdaJob0_entityQuery = this.<>OnStartRunning_LambdaJob0_entityQuery
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.UI.ServantMissionSubMenuMapper/ProjectM.UI.<>c__DisplayClass_OnStartRunning_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst
		Unity.Profiling.ProfilerMarker <>OnStartRunning_LambdaJob0_profilerMarker = this.<>OnStartRunning_LambdaJob0_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.UI.ServantMissionSubMenuMapper/ProjectM.UI.<>c__DisplayClass_OnStartRunning_LambdaJob0>(local8, <>OnStartRunning_LambdaJob0_entityQuery, s_RunWithoutJobSystemDelegateFieldNoBurst) //(T& jobData, EntityQuery query, JobChunkRunWithoutJobSystemDelegate functionPointer)

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local8) //(IntPtr markerPtr)

		if (constant21 == 0)
		    UnityEngine.Events.UnityAction unityAction = new UnityEngine.Events.UnityAction()

		    unityAction..ctor()

		    .AddListener(unityAction) //(UnityAction call)
		      = unityAction.
		      = unityAction.
		    UnityEngine.Events.UnityAction unityAction2 = new UnityEngine.Events.UnityAction()

		    unityAction2..ctor()

		    .AddListener(unityAction2) //(UnityAction call)
		      = unityAction2.
		    System.Action`1<System.Int32> action = new System.Action`1<System.Int32>()

		    action..ctor()
		    unityAction2.method_info = action
		    System.Action`1<System.Int32> action2 = new System.Action`1<System.Int32>()

		    action2..ctor()

		    System.Delegate delegate = System.Delegate.Combine(unityAction2, action2) //(Delegate a, Delegate b)

		    if (delegate != 0)

		        if (delegate == 0)
                    goto INSN_18237EE8B
                endif
		    endif
            
		    return
		    throw new System.NullReferenceException()
		endif
        

		INSN_18237EE8B:



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ServantMissionSubMenuMapper
	System.Void OnUpdate()
		. = 18446744073709551614
		ulong local1 = 0
		ulong local2 = 0
		ulong local3 = 0
		ulong local4 = 0

		System.Boolean boolean = base.HasSingleton<ProjectM.Network.LocalUser>()

		if (boolean != False)

		    Unity.Entities.Entity singletonEntity = .GetSingletonEntity()

		    Unity.Entities.EntityManager entityManager = base.EntityManager

		    ProjectM.Controller componentData = .GetComponentData<ProjectM.Controller>()
		    System.Int32 version = componentData.PreviouslyControlled.Version

		    System.Boolean boolean2 = .TryGetSyncedEntity(local1) //(Entity& entity)

		    if (boolean2 == False)
                goto INSN_18237F88D
            endif

		    Unity.Entities.EntityManager entityManager2 = base.EntityManager

		    System.Boolean boolean3 = .Exists(local1) //(Entity entity)

		    if (boolean3 == False)
                goto INSN_18237F88D
            endif

		    System.Boolean boolean4 = .HasSingleton()

		    if (boolean4 == False)
                goto INSN_18237F88D
            endif

		    System.Boolean boolean5 = .HasSingleton()

		    if (boolean5 == False)
                goto INSN_18237F88D
            endif

		    T singleton = .GetSingleton()
		      = .
		      = .
		      = .

		    Unity.Entities.Entity singletonEntity2 = .GetSingletonEntity()

		    T singleton2 = .GetSingleton()

		    T singleton3 = .GetSingleton()

		    Unity.Entities.EntityManager entityManager3 = base.EntityManager
		    ProjectM.UI.ServantMissionSubMenu _ServantMissionSubMenu = this._ServantMissionSubMenu
		    ProjectM.PrefabGuidComponent interactBuff = _ServantMissionSubMenu.InteractBuff

		    System.Int32 guidHash = interactBuff.GuidHash

		    System.Boolean boolean6 = ProjectM.BuffUtility.TryGetBuff()

		    if (boolean6 != False)

		        Unity.Entities.EntityManager entityManager4 = base.EntityManager

		        ProjectM.SpellTarget componentData2 = .GetComponentData<ProjectM.SpellTarget>()
		        System.Boolean isInteractableSpell = componentData2.IsInteractableSpell
		        this._ThroneTarget = 0
		    endif
            
		    ProjectM.PrefabCollectionSystem _PrefabCollectionSystem = this._PrefabCollectionSystem
		    Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> _PrefabGuidToEntityMap = _PrefabCollectionSystem._PrefabGuidToEntityMap
		    ProjectM.UI.ServantMissionSubMenu _ServantMissionSubMenu2 = this._ServantMissionSubMenu

		    System.Boolean boolean7 = this.Update_SelectedMission(_ServantMissionSubMenu2, local2) //(ServantMissionSubMenu menu, Boolean& newMission)

		    if (boolean7 == False)
                goto INSN_18237F88D
            endif
		    ulong local45 = 0
		    System.Int32 3 = 3

		    ..ctor(3) //(Allocator allocator)

		    Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities
		    ulong local48 = 0

		    [instruction error - managed method being called is null]

		    base.CompleteDependency()
		    Unity.Entities.EntityQuery <>OnUpdate_LambdaJob0_entityQuery = this.<>OnUpdate_LambdaJob0_entityQuery
		    ulong local52 = 0

		    System.Boolean jobCompilerEnabled = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		    if (jobCompilerEnabled == False)
                goto INSN_18237F433
            endif
		     += 8

		    INSN_18237F433:
		    Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.UI.ServantMissionSubMenuMapper/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst
		    Unity.Profiling.ProfilerMarker <>OnUpdate_LambdaJob0_profilerMarker = this.<>OnUpdate_LambdaJob0_profilerMarker

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		    Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.UI.ServantMissionSubMenuMapper/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0>(local48, <>OnUpdate_LambdaJob0_entityQuery, s_RunWithoutJobSystemDelegateFieldNoBurst) //(T& jobData, EntityQuery query, JobChunkRunWithoutJobSystemDelegate functionPointer)
		    ulong local57 = 0

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local48) //(IntPtr markerPtr)

		    if (local2 != 0)
                goto INSN_18237F8B3
            endif

		    [instruction error - managed method being called is null]

		    ProjectM.TeamCheckerMain teamCheckerMain = ProjectM.TeamCheckerMain.Create()
		    Unity.Collections.NativeList`1<Unity.Entities.Entity> _TeamsChecked = teamCheckerMain._TeamsChecked

		    ProjectM.SyncedServerDebugSettings syncedServerDebugSettings = ProjectM.SyncedServerDebugSettings.Get()
		    System.Boolean allWaypointsUnlocked = syncedServerDebugSettings.AllWaypointsUnlocked
		    System.Boolean everyoneIsAdmin = syncedServerDebugSettings.EveryoneIsAdmin
		    System.Boolean _Initialized = syncedServerDebugSettings._Initialized

		    Unity.Entities.EntityManager entityManager5 = .EntityManager

		    ProjectM.ServantHelper.GetAllServants()

		    Unity.Entities.EntityManager entityManager6 = .EntityManager

		    .Update_AllServants(entityManager6, local45) //(EntityManager entityManager, Double serverTime)
		      = s_RunWithoutJobSystemDelegateFieldNoBurst.

		    .Refresh()
		      = entityManager6.
		    System.Int32 0 = 0
		    ulong local78 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()

		    Unity.Entities.EntityManager entityManager7 = .EntityManager

		    System.Boolean boolean8 = .Exists()

		    if (boolean8 == False)
                goto INSN_18237F6E4
            endif

		    System.Boolean boolean9 = .HasComponent<ProjectM.Dead>()

		    if (boolean9 != False)
                goto INSN_18237F6E4
            endif
		    System.Int64 local85 = 1

		    INSN_18237F6E4:
		    ulong local86 = 0

		    [instruction error - managed method being called is null]

		    local86.set_Item()
		      = s_RunWithoutJobSystemDelegateFieldNoBurst.

		    local86.interactable = local85

		    Unity.Entities.EntityManager entityManager8 = .EntityManager

		    Unity.Entities.DynamicBuffer`1<ProjectM.ServantMissionSetting> buffer = .GetBuffer<ProjectM.ServantMissionSetting>()

		    .Update_MissionLengthSlider()

		    .Update_MissionSuccessChance()

		    .Update_LootResult()

		    .Update_Tooltips()

		    .Dispose()
		else
		    ulong local97 = 0

		    [instruction error - managed method being called is null]
		    ulong local98 = 0

		    [instruction error - managed method being called is null]
		endif
        
		return

		INSN_18237F8B3:



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ServantMissionSubMenuMapper
	System.Void Update_Tooltips()
		ProjectM.UI.ServantMissionSubMenu _ServantMissionSubMenu = this._ServantMissionSubMenu
		ulong local3 = 0
		ulong local5 = 0
		ProjectM.UI.GridSelectionGroup`2<MissionPerkEntry,MissionPerkEntry/Data> missionPerkGroup = _ServantMissionSubMenu.MissionPerkGroup

		System.Boolean boolean = missionPerkGroup.TryGetHoveredEntry()

		if (boolean != False)
		    ProjectM.UI.ServantMissionSubMenu _ServantMissionSubMenu2 = this._ServantMissionSubMenu
		    UnityEngine.Transform tooltipAnchor = _ServantMissionSubMenu2.TooltipAnchor
		    ProjectM.UI.FakeTooltip fakeTooltip = _ServantMissionSubMenu2.FakeTooltip

		    UnityEngine.Vector3 position = missionPerkGroup.position
		      = position.
		    ProjectM.UI.ServantMissionSubMenu _ServantMissionSubMenu3 = this._ServantMissionSubMenu

		    System.String string = StunLocalization.Localization.Get()

		    System.Boolean boolean2 = fakeTooltip.SetTooltip()
		endif
        
		ProjectM.UI.ServantMissionSubMenu _ServantMissionSubMenu4 = this._ServantMissionSubMenu
		ProjectM.UI.GridSelectionGroup`2<ServantSelectEntry,ServantSelectEntry/Data> listOfAllServantsGroup = _ServantMissionSubMenu4.ListOfAllServantsGroup
		  = listOfAllServantsGroup.

		if (local3 >= )
            goto INSN_1823836E0
        endif
		ProjectM.UI.GridSelectionGroup`2<ServantSelectEntry,ServantSelectEntry/Data> listOfAllServantsGroup2 = _ServantMissionSubMenu4.ListOfAllServantsGroup

		System.Boolean boolean3 = listOfAllServantsGroup2.TryGetEntry(local3, local3) //(Int32 index, T& entry)

		if (boolean3 == False)
            goto INSN_1823836C3
        endif
		  = boolean3.

		if (listOfAllServantsGroup2 == 0)
            goto INSN_1823836C3
        endif

		System.Boolean boolean4 = listOfAllServantsGroup2.TryGetHoveredEntry(local3) //(T& entry)

		if (boolean4 == False)
            goto INSN_1823836C3
        endif
		ProjectM.UI.ServantMissionSubMenu _ServantMissionSubMenu5 = this._ServantMissionSubMenu
		UnityEngine.Transform tooltipAnchor_Servants = _ServantMissionSubMenu5.TooltipAnchor_Servants
		ProjectM.UI.FakeTooltip fakeTooltip2 = _ServantMissionSubMenu5.FakeTooltip

		UnityEngine.Vector3 position2 = listOfAllServantsGroup2.position
		  = position2.
		ProjectM.UI.ServantMissionSubMenu _ServantMissionSubMenu6 = this._ServantMissionSubMenu

		System.String string2 = StunLocalization.Localization.Get()
		ulong local38 = 0
		ulong local39 = 0

		System.Boolean boolean5 = fakeTooltip2.SetTooltip()

		INSN_1823836C3:
		ProjectM.UI.ServantMissionSubMenu _ServantMissionSubMenu7 = this._ServantMissionSubMenu
		local3 += 1

		INSN_1823836E0:
		ProjectM.UI.GridSelectionGroup`2<MissionServantEntry,MissionServantEntry/Data> missionAssignedServantGroup = _ServantMissionSubMenu7.MissionAssignedServantGroup
		  = missionAssignedServantGroup.

		if (local3 >= )
            goto INSN_18238399C
        endif
		ProjectM.UI.GridSelectionGroup`2<MissionServantEntry,MissionServantEntry/Data> missionAssignedServantGroup2 = _ServantMissionSubMenu7.MissionAssignedServantGroup

		System.Boolean boolean6 = missionAssignedServantGroup2.TryGetEntry(local3, local3) //(Int32 index, T& entry)

		if (boolean6 == False)
            goto INSN_182383983
        endif

		if ( == local3)
            goto INSN_182383983
        endif
		ulong local46 = 0

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		if (boolean6 == False)
            goto INSN_182383983
        endif
		  = boolean6.

		System.Boolean boolean7 = local46.TryGetHoveredEntry()

		if (boolean7 == False)
            goto INSN_182383983
        endif
		ProjectM.UI.ServantMissionSubMenu _ServantMissionSubMenu8 = this._ServantMissionSubMenu
		UnityEngine.Transform tooltipAnchor2 = _ServantMissionSubMenu8.TooltipAnchor
		ProjectM.UI.FakeTooltip fakeTooltip3 = _ServantMissionSubMenu8.FakeTooltip

		UnityEngine.Vector3 position3 = local46.position
		  = position3.
		ProjectM.UI.ServantMissionSubMenu _ServantMissionSubMenu9 = this._ServantMissionSubMenu

		System.String string3 = StunLocalization.Localization.Get(local46, True) //(LocalizationKey key, Boolean logIfNotExists)
		ulong local60 = 0
		ulong local61 = 0

		System.Boolean boolean8 = fakeTooltip3.SetTooltip()

		INSN_182383983:
		ProjectM.UI.ServantMissionSubMenu _ServantMissionSubMenu10 = this._ServantMissionSubMenu
		local3 += 1

		if (_ServantMissionSubMenu10 != 0)
            goto INSN_182383700
        endif

		INSN_18238399C:

		if (boolean8 != False)
            goto INSN_1823839B9
        endif
		ProjectM.UI.FakeTooltip fakeTooltip4 = _ServantMissionSubMenu10.FakeTooltip

		fakeTooltip4.DisableTooltip()

		INSN_1823839B9:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ServantMissionSubMenuMapper
	System.Void Update_AllServants(Unity.Entities.EntityManager entityManager, System.Double serverTime)
		. = 18446744073709551614
		ulong local3 = 0
		System.Int32 120 = 120
		ulong local5 = 0
		ulong local6 = 0
		ulong local8 = 0
		System.Collections.Generic.List`1<ServantSelectEntry/Data> _AllServantEntryDatas = this._AllServantEntryDatas

		_AllServantEntryDatas.Clear()

		Unity.Collections.NativeArray`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean != False)

		    Unity.Entities.Entity current = .Current
		    ulong local14 = 0
		    System.Int32 120 = 120

		    Unity.Entities.EntityManager entityManager = base.EntityManager

		    System.Boolean boolean2 = EntityManagerExtensions.TryGetComponentData<ProjectM.ServantConnectedCoffin>(entityManager, current, local14) //(EntityManager entityManager, Entity entity, T& component)

		    if (boolean2 != False)

		        Unity.Entities.Entity syncedEntityOrNull = .GetSyncedEntityOrNull()
		        ulong local21 = 0

		        [instruction error - managed method being called is null]

		        [instruction error - managed method being called is null]

		        if (syncedEntityOrNull == 0)

		            Unity.Entities.EntityManager entityManager2 = base.EntityManager

		            System.Boolean boolean3 = EntityManagerExtensions.TryGetComponentData<ProjectM.ServantCoffinstation>()

		            if (boolean3 != False)

		                System.String string = .ToString()
		                System.Collections.Generic.List`1<MissionPerkEntry/Data> list = new System.Collections.Generic.List`1<MissionPerkEntry/Data>()

		                list..ctor()

		                ProjectM.ServantPower componentData = .GetComponentData<ProjectM.ServantPower>()
		                System.Single gearProfficiency = componentData.GearProfficiency

		                System.Single totalPower = .GetTotalPower()

		                ServantSelectEntry/State servantState = this.GetServantState()
		                ProjectM.UI.ServantMissionSubMenu _ServantMissionSubMenu = this._ServantMissionSubMenu
		                ProjectM.UI.GridSelectionGroup`2<ServantSelectEntry,ServantSelectEntry/Data> listOfAllServantsGroup = _ServantMissionSubMenu.ListOfAllServantsGroup

		                System.Boolean boolean4 = listOfAllServantsGroup.TryGetHoveredEntry(local5) //(T& entry)

		                Unity.Entities.DynamicBuffer`1<ProjectM.PerksBuffer> buffer = .GetBuffer<ProjectM.PerksBuffer>()

		                Unity.Collections.NativeArray`1/Enumerator<T> enumerator2 = .GetEnumerator()

		                System.Boolean boolean5 = .MoveNext()

		                if (boolean5 != False)
		                    ProjectM.UI.ServantMissionSubMenuMapper/<>c__DisplayClass25_0 enumeratorInstance = new ProjectM.UI.ServantMissionSubMenuMapper/<>c__DisplayClass25_0()

		                    enumeratorInstance..ctor()

		                    ProjectM.PerksBuffer current2 = .Current
		                    enumeratorInstance.perk = current2
		                    ProjectM.GameDataSystem _GameDataSystem = this._GameDataSystem

		                    ProjectM.ManagedDataRegistry managedDataRegistry = _GameDataSystem.ManagedDataRegistry

		                    System.Boolean boolean6 = .TryGet<ProjectM.ManagedPerkData>()

		                    if (boolean6 != False)
		                        ulong local61 = 0
		                        ProjectM.PerksBuffer perk = enumeratorInstance.perk
		                          = local5.
		                        System.Collections.Generic.List`1<MissionPerkEntry/Data> _MissionPerkEntryDatas = this._MissionPerkEntryDatas
		                        System.Predicate`1<MissionPerkEntry/Data> predicate = new System.Predicate`1<MissionPerkEntry/Data>()

		                        predicate..ctor(enumeratorInstance, {'<Update_AllServants>b__0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		                        System.Collections.Generic.List`1<MissionPerkEntry/Data> list2 = _MissionPerkEntryDatas.FindAll(predicate) //(Predicate`1 match)
		                        System.Boolean local66 =  > 0
		                        ulong local68 = 0

		                        System.Boolean boolean7 = UnityEngine.Object.op_Inequality(local5, local68) //(Object x, Object y)

		                        if (boolean7 == False)
                                    goto INSN_182380DE3
                                endif
		                          = local5.

		                        System.Boolean boolean8 = local5.TryGetHoveredEntry(local5) //(T& entry)

		                        if (boolean8 == False)
                                    goto INSN_182380DE3
                                endif
		                          = local5.

		                        [instruction error - managed method being called is null]

		                        INSN_182380DE3:
		                        ulong local73 = 0

		                        list.Add()
		                    endif
                            
		                    local8 += 1

		                    .Dispose()

		                    if (constant126 != 0)
                                goto INSN_18238100B
                            endif

		                    if (local8 == 0)
                                goto INSN_182380E99
                            endif
		                    System.Int32 -1 = 4294967295

		                    INSN_182380E99:

		                    .Add()
		                endif
                        
		                System.Int32 120 = 120
		            endif
                    

		            .Dispose()

		            if (constant139 != 0)
                        goto INSN_182381025
                    endif
		              = local8.

		            .Refresh()
		              = local8.
		              = local8.

		            System.Boolean anyEntrySelected = .AnyEntrySelected

		            .interactable = anyEntrySelected
		            return
		            throw new System.NullReferenceException()
		            throw new System.NullReferenceException()
		            throw new System.NullReferenceException()
		            throw new System.NullReferenceException()
		            throw new System.NullReferenceException()
		            throw new System.NullReferenceException()
		            throw new System.NullReferenceException()
		            throw new System.NullReferenceException()
		            throw new System.NullReferenceException()
		            throw new System.NullReferenceException()

		            INSN_18238100B:
		            throw new System.NullReferenceException()
		            throw new System.NullReferenceException()
		            throw new System.NullReferenceException()

		            INSN_182381025:



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ServantMissionSubMenuMapper
	System.Boolean TryGetConnectedStation(Unity.Entities.Entity servantEntity, ProjectM.ServantCoffinstation& result)
		ulong local3 = 0
		System.Int32 120 = 120

		Unity.Entities.EntityManager entityManager = base.EntityManager

		System.Boolean boolean = EntityManagerExtensions.TryGetComponentData<ProjectM.ServantConnectedCoffin>(entityManager, servantEntity, local3) //(EntityManager entityManager, Entity entity, T& component)

		if (boolean != False)

		    Unity.Entities.Entity syncedEntityOrNull = .GetSyncedEntityOrNull()
		    ulong local10 = 0

		    [instruction error - managed method being called is null]

		    [instruction error - managed method being called is null]

		    if (syncedEntityOrNull == 0)

		        Unity.Entities.EntityManager entityManager2 = base.EntityManager

		        System.Boolean boolean2 = EntityManagerExtensions.TryGetComponentData<ProjectM.ServantCoffinstation>()

		        if (boolean2 != False)
		            result.State = 0
		            result.ConvertionProgress = 0
		            result. = 0
		            result.ServantName.bytes.offset0016.byte0010 = 0
		            result.ServantName.bytes.offset0032.byte0010 = 0
		            result.ServantName.bytes.byte0058 = 0
		            result.RecuperateEndTime = 0
		        else
		            ulong local16 = 0
		        endif
                
		        return local16



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ServantMissionSubMenuMapper
	ServantSelectEntry/State GetServantState(Unity.Entities.Entity throne, Unity.Entities.Entity servantEntity, ProjectM.ServantCoffinstation& station, System.Double serverTime, System.Single& recuperateTimeLeft, ProjectM.ManagedMissionInjureDataAsset& injury)
		ulong local8 = 0
		ulong local9 = 0
		ulong local11 = 0

		if ( <= local11)

		    System.Boolean boolean = base.HasComponent<ProjectM.Dead>(servantEntity) //(Entity entity)

		    if (boolean == False)
		        System.Collections.Generic.List`1<MissionServantEntry/Data> _MissionServantEntryDatas = this._MissionServantEntryDatas

		        System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()
		        T current = enumerator.current
		          = enumerator.

		        System.Boolean boolean2 = .MoveNext()

		        if (boolean2 != False)

		            [instruction error - managed method being called is null]

		            if (boolean2 != False)
		                local9 += 1
		            else
		                local9 += 1
		            endif
                    

		            .Dispose()

		            if (constant30 != 0)
                        goto INSN_18237DFBC
                    endif

		            if (local9 == 0)
                        goto INSN_18237DC90
                    endif
		            System.Int32 -1 = 4294967295

		            if (constant32 == 345)
                        goto INSN_18237DED4
                    endif

		            INSN_18237DC90:

		            Unity.Entities.EntityManager entityManager = .EntityManager

		            Unity.Entities.DynamicBuffer`1<ProjectM.ActiveServantMission> buffer = .GetBuffer<ProjectM.ActiveServantMission>()

		            Unity.Collections.NativeArray`1/Enumerator<T> enumerator2 = .GetEnumerator()

		            System.Boolean boolean3 = .MoveNext()

		            if (boolean3 == False)
                        goto INSN_18237DE73
                    endif

		            T current2 = .Current
		              = .
		              = .
		              = .
		            ulong local34 = 0

		            [instruction error - managed method being called is null]

		            [instruction error - managed method being called is null]

		            if (current2 == 0)
                        goto INSN_18237DDB0
                    endif

		            Unity.Entities.Entity syncedEntityOrNull = .GetSyncedEntityOrNull()

		            [instruction error - managed method being called is null]

		            if (syncedEntityOrNull == 0)
                        goto INSN_18237DDB0
                    endif
		            local23 += 1

		            INSN_18237DDB0:
		            ulong local41 = 0

		            [instruction error - managed method being called is null]

		            [instruction error - managed method being called is null]

		            if (-1 == 0)
                        goto INSN_18237DE0F
                    endif

		            Unity.Entities.Entity syncedEntityOrNull2 = .GetSyncedEntityOrNull()

		            [instruction error - managed method being called is null]

		            if (syncedEntityOrNull2 == 0)
                        goto INSN_18237DE0F
                    endif
		            local23 += 1

		            INSN_18237DE0F:
		            ulong local48 = 0

		            [instruction error - managed method being called is null]

		            [instruction error - managed method being called is null]

		            if (-1 == 0)
                        goto INSN_18237DCF0
                    endif

		            Unity.Entities.Entity syncedEntityOrNull3 = .GetSyncedEntityOrNull()

		            [instruction error - managed method being called is null]

		            if (syncedEntityOrNull3 == 0)
                        goto INSN_18237DCF0
                    endif
		            local23 += 1

		            INSN_18237DE73:
		            local23 += 1

		            .Dispose()

		            if (constant64 != 0)
                        goto INSN_18237DFC7
                    endif

		            if (local23 == 0)
                        goto INSN_18237DEEC
                    endif
		            System.Int32 local56 = local23 - 1

		            if ( != 345)
                        goto INSN_18237DEEC
                    endif

		            INSN_18237DED4:
		            return local53

		            INSN_18237DEEC:

		            Unity.Entities.EntityManager entityManager2 = .EntityManager

		            System.Boolean boolean4 = ProjectM.InventoryUtilities.TryGetInventory()

		            if (boolean4 == False)
                        goto INSN_18237DF4A
                    endif

		            System.Boolean isInventoryEmpty = ProjectM.InventoryUtilities.IsInventoryEmpty(local8) //(NativeArray`1 inventory)

		            if (isInventoryEmpty != False)
                        goto INSN_18237DF4A
                    endif
		            return 3

		            INSN_18237DF4A:
		            ulong local63 = 0
		            return local63
		        endif
                
		        return 2
		    endif
            
		    ProjectM.GameDataSystem _GameDataSystem = this._GameDataSystem

		    ProjectM.ManagedDataRegistry managedDataRegistry = _GameDataSystem.ManagedDataRegistry

		    System.Boolean boolean5 = .TryGet<ProjectM.ManagedMissionInjureDataAsset>()
		    return 1
		    throw new System.NullReferenceException()

		    INSN_18237DFBC:

		    INSN_18237DFC7:



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ServantMissionSubMenuMapper
	System.Boolean GetSendServants(System.Collections.Generic.List`1<MissionServantEntry/Data> missionServantEntryDatas, Unity.Entities.Entity& servant1, Unity.Entities.Entity& servant2, Unity.Entities.Entity& servant3)
		System.Int32 _size = missionServantEntryDatas._size

		if (_size > 0)

		    if (_size == 0)
		        ulong local6 = 0

		        System.ThrowHelper.ThrowArgumentOutOfRangeException()
		    endif
            
		    T[] _items = missionServantEntryDatas._items
		    T local8 = _items[0]
		else
		    ulong local9 = 0

		    [instruction error - managed method being called is null]
		endif
        
		servant1.Index = _size

		if ( <= 1)
            goto INSN_18237D8D0
        endif

		if ( > 1)
            goto INSN_18237D8BC
        endif
		ulong local10 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()

		INSN_18237D8BC:
		T[] _items2 = missionServantEntryDatas._items
		T local12 = _items2[5]

		INSN_18237D8D0:
		ulong local13 = 0

		[instruction error - managed method being called is null]
		servant2.Index = 0

		if ( <= 2)
            goto INSN_18237D8FD
        endif

		if ( > 2)
            goto INSN_18237D8E9
        endif
		ulong local14 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()

		INSN_18237D8E9:
		T[] _items3 = missionServantEntryDatas._items
		T local16 = _items3[10]

		INSN_18237D8FD:
		ulong local17 = 0

		[instruction error - managed method being called is null]
		ulong local18 = 0

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		if (constant11 != 0)
            goto INSN_18237D975
        endif
		ulong local20 = 0

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		if (constant11 != 0)
            goto INSN_18237D975
        endif
		ulong local22 = 0

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]
		return constant11

		INSN_18237D975:
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ServantMissionSubMenuMapper
	System.Void Update_MissionSuccessChance(ProjectM.ServantMissionSettingsSingleton& servantMissionSettings, ProjectM.ServantMissionSetting& servantMissionSetting, System.Single& perkLootBonus)
		. = 18446744073709551614
		ulong local4 = 0
		ulong local5 = 0
		ulong local6 = 0
		ProjectM.UI.ServantMissionSubMenu _ServantMissionSubMenu = this._ServantMissionSubMenu
		ProjectM.UI.GridSelectionGroup`2<MissionServantEntry,MissionServantEntry/Data> missionAssignedServantGroup = _ServantMissionSubMenu.MissionAssignedServantGroup
		  = missionAssignedServantGroup.

		if (local4 < )

		    System.Boolean boolean = missionAssignedServantGroup.TryGetEntry(local4, local4) //(Int32 index, T& entry)

		    if (boolean != False)
		          = local4.
		        ulong local10 = 0

		        [instruction error - managed method being called is null]

		        [instruction error - managed method being called is null]

		        if (boolean == False)

		            Unity.Entities.EntityManager entityManager = base.EntityManager
		              = local4.

		            System.Boolean boolean2 = .Exists(local4) //(Entity entity)

		            if (boolean2 != False)

		                ..ctor(2) //(Allocator allocator)
		                ProjectM.UI.ServantMissionSubMenu _ServantMissionSubMenu2 = this._ServantMissionSubMenu
		                ProjectM.UI.GridSelectionGroup`2<MissionServantEntry,MissionServantEntry/Data> missionAssignedServantGroup2 = _ServantMissionSubMenu2.MissionAssignedServantGroup
		                  = missionAssignedServantGroup2.

		                System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()
		                T current = enumerator.current
		                  = enumerator.

		                System.Boolean boolean3 = .MoveNext()

		                if (boolean3 != False)
		                    ulong local23 = 0

		                    [instruction error - managed method being called is null]

		                    [instruction error - managed method being called is null]

		                    if (boolean3 == False)

		                        Unity.Entities.EntityManager entityManager2 = base.EntityManager

		                        System.Boolean boolean4 = .Exists()

		                        if (boolean4 != False)

		                            .Add()
		                        endif
                                
		                        local4 += 1
		                        ulong local30 = 0

		                        .Dispose()

		                        if (constant52 != 0)
                                    goto INSN_182382639
                                endif

		                        if (local4 == 0)
                                    goto INSN_182382362
                                endif
		                        System.Int32 -1 = 4294967295

		                        INSN_182382362:

		                        Unity.Entities.EntityManager entityManager3 = .EntityManager
		                          = entityManager3.

		                        T value = .Value
		                          = local4.

		                        Unity.Entities.Entity[] entityArray = .ToArray()

		                        System.Single missionSuccessChanceForServant = ProjectM.ServantHelper.GetMissionSuccessChanceForServant()
		                        System.Boolean local41 =  > 0
		                          = local4.

		                        StunShared.UI.UIHelper.SetActive(local4, local41) //(GameObject gameObject, Boolean isActive)
		                          = local4.

		                        System.String string = .ToString("N0") //(String format)

		                        System.String string2 = System.String.Concat("+", string) //(String str0, String str1)

		                        StunLocalization.LocalizedKeyValue localizedKeyValue = StunLocalization.LocalizedKeyValue.Create()
		                        System.String format = localizedKeyValue.IntValue.Format
		                        System.String format2 = localizedKeyValue.FloatValue.Format
		                        System.Type _ValueType = localizedKeyValue._ValueType

		                        local4.SetKeyValue()
		                          = local4.
		                        System.Single local54 = missionSuccessChanceForServant * 100

		                        System.String string3 = .ToString("N0") //(String format)

		                        StunLocalization.LocalizedKeyValue localizedKeyValue2 = StunLocalization.LocalizedKeyValue.Create()
		                        System.String format3 = localizedKeyValue2.IntValue.Format
		                        System.String format4 = localizedKeyValue2.FloatValue.Format
		                        System.Type _ValueType2 = localizedKeyValue2._ValueType

		                        local4.SetKeyValue()
		                          = local4.
		                        ulong local64 = 0

		                        ..ctor(1, missionSuccessChanceForServant, missionSuccessChanceForServant) //(Single r, Single g, Single b)

		                        local4.SetColor(local64) //(Color color)

		                        .Dispose()
		                    endif
                            
		                    local4 += 1
		                endif
                        
		                return

		                INSN_182382639:



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ServantMissionSubMenuMapper
	System.Void Update_LootResult(ProjectM.UI.ServantMissionSubMenu menu, Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabMapping, ProjectM.ServantMissionSettingsSingleton& servantMissionSettings, ProjectM.ServantMissionSetting servantMissionSetting, System.Single perkDropBonus, ProjectM.ServerGameBalanceSettings gameBalanceSetting)
		. = 18446744073709551614
		ulong local7 = 0
		ulong local8 = 0

		T value = .Value

		Unity.Entities.Entity item = prefabMapping.Item

		Unity.Entities.EntityManager entityManager = base.EntityManager

		Unity.Entities.DynamicBuffer`1<ProjectM.DropTableBuffer> buffer = .GetBuffer<ProjectM.DropTableBuffer>()
		System.Collections.Generic.List`1<MissionServantEntry/Data> _MissionServantEntryDatas = this._MissionServantEntryDatas

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()
		T current = enumerator.current
		  = enumerator.

		System.Boolean boolean = .MoveNext()

		if (boolean != False)

		    if ( != 0)
		        local7 += 1
		    endif
            
		    local7 += 1

		    .Dispose()

		    if (local10 != 0)
                goto INSN_182381A01
            endif

		    if (local7 == 0)
                goto INSN_182381424
            endif
		    System.Int32 -1 = 4294967295

		    INSN_182381424:

		    .Clear()

		    System.Int32 length = .Length

		    if (length <= 0)
                goto INSN_182381971
            endif

		    T item2 = .Item
		      = .

		    System.Boolean boolean2 = .TryGetValue(local23, local7) //(TKey key, TValue& item)

		    if (boolean2 == False)
                goto INSN_182381971
            endif

		    Unity.Entities.EntityManager entityManager2 = .EntityManager

		    System.Boolean boolean3 = EntityManagerExtensions.TryGetComponentData<ProjectM.DropTableData>(entityManager2, local7, local8) //(EntityManager entityManager, Entity entity, T& component)

		    if (boolean3 == False)
                goto INSN_182381971
            endif

		    Unity.Entities.EntityManager entityManager3 = .EntityManager

		    System.Boolean boolean4 = .HasComponent<ProjectM.DropTableDataBuffer>()

		    if (boolean4 == False)
                goto INSN_182381971
            endif

		    Unity.Entities.EntityManager entityManager4 = .EntityManager

		    Unity.Entities.DynamicBuffer`1<ProjectM.DropTableDataBuffer> buffer2 = .GetBuffer<ProjectM.DropTableDataBuffer>()

		    Unity.Collections.NativeArray`1/Enumerator<T> enumerator2 = .GetEnumerator()

		    System.Boolean boolean5 = .MoveNext()

		    if (boolean5 == False)
                goto INSN_182381932
            endif

		    T current2 = .Current

		    ProjectM.ManagedDataRegistry managedDataRegistry = .ManagedDataRegistry

		    System.Boolean boolean6 = .TryGet<ProjectM.ManagedItemData>()

		    if (boolean6 != False)
                goto INSN_182381701
            endif

		    if (local42 != 1)
                goto INSN_182381590
            endif

		    ProjectM.ManagedDataRegistry managedDataRegistry2 = .ManagedDataRegistry

		    System.Boolean boolean7 = .TryGet<ProjectM.ManagedDataDropGroup>()

		    if (boolean7 == False)
                goto INSN_182381590
            endif
		    ulong local49 = 0
		      = local7.
		      = local7.

		    local42.Add(local7) //(T item)

		    INSN_182381701:
		    ulong local52 = 0
		      = local7.
		      = local7.
		    System.Int64 local55 = 0x38000000
		    local55 += constant110
		      =  * .
		    System.Int64 local61 = 0x38000000
		    local61 += constant115
		      =  * .

		    local42.Add(local7) //(T item)

		    INSN_182381932:

		    .Dispose()

		    if (local10 != 0)
                goto INSN_182381A2C
            endif

		    INSN_182381971:

		    UnityEngine.GameObject gameObject = .gameObject
		    ulong local69 = 0

		    StunShared.UI.UIHelper.SetActive(gameObject, local69) //(GameObject gameObject, Boolean isActive)
		    ulong local70 = 0

		    gameObject.Refresh(local69, local70) //(List`1 entries, Boolean selectOnMouseDown)
		    return
		    throw new System.NullReferenceException()

		    INSN_182381A01:
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()

		    INSN_182381A2C:



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ServantMissionSubMenuMapper
	System.Void Update_MissionLengthSlider(ProjectM.UI.ServantMissionSubMenu menu, Unity.Entities.DynamicBuffer`1<ProjectM.ServantMissionSetting> servantMissionSettingsBuffer, ProjectM.ServantMissionSetting& servantMissionSetting)
		. = 18446744073709551614
		ulong local4 = 0
		ulong local5 = 0
		ulong local6 = 0
		UnityEngine.UI.Slider sider_MissionLength = menu.Sider_MissionLength

		System.Int32 length = servantMissionSettingsBuffer.Length

		sider_MissionLength.set_maxValue()

		Unity.Collections.NativeArray`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean != False)

		    T current = .Current

		    if ( != 1)

		        if (constant24 == 0)
		            local6 += 1
		        endif
                
		        local6 += 1
		    endif
            

		    .Dispose()

		    if (local14 != 0)
                goto INSN_182381EE4
            endif

		    System.Int32 length2 = .Length

		    local14.set_fillAmount()

		    System.Int32 length3 = .Length

		    local6.set_fillAmount()

		    [instruction error - managed method being called is null]

		    System.Boolean boolean2 = ProjectM.ServantHelper.TryGetMissionSetting()

		    if (boolean2 == False)
                goto INSN_182381EC6
            endif

		    if (boolean2 == False)
                goto INSN_182381CFC
            endif

		    if (boolean2 == True)
                goto INSN_182381CF3
            endif

		    INSN_182381CF3:

		    INSN_182381CFC:

		    .Set()
		    System.Single local23 =  * 100

		    System.String string = .ToString("N0") //(String format)

		    StunLocalization.LocalizedKeyValue localizedKeyValue = StunLocalization.LocalizedKeyValue.Create()
		    System.String format = localizedKeyValue.IntValue.Format
		    System.String format2 = localizedKeyValue.FloatValue.Format
		    System.Type _ValueType = localizedKeyValue._ValueType

		    local6.SetKeyValue()

		    System.String timeString = StunShared.UI.UIHelper.GetTimeString()

		    StunLocalization.LocalizedKeyValue localizedKeyValue2 = StunLocalization.LocalizedKeyValue.Create()
		    System.String format3 = localizedKeyValue2.IntValue.Format
		    System.String format4 = localizedKeyValue2.FloatValue.Format
		    System.Type _ValueType2 = localizedKeyValue2._ValueType

		    local6.SetKeyValue()
		    System.Single local42 = format4 * 100

		    System.String string2 = .ToString("N0") //(String format)

		    System.String string3 = System.String.Concat(string2, "%") //(String str0, String str1)

		    StunLocalization.LocalizedKeyValue localizedKeyValue3 = StunLocalization.LocalizedKeyValue.Create()
		    System.String format5 = localizedKeyValue3.IntValue.Format
		    System.String format6 = localizedKeyValue3.FloatValue.Format
		    System.Type _ValueType3 = localizedKeyValue3._ValueType

		    local6.SetKeyValue()

		    INSN_182381EC6:
		    return
		    throw new System.NullReferenceException()

		    INSN_182381EE4:



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ServantMissionSubMenuMapper
	System.Boolean Update_SelectedMission(ProjectM.UI.ServantMissionSubMenu menu, System.Boolean& newMission)
		System.Int32 84 = 84
		ulong local5 = 0
		ulong local6 = 0
		ProjectM.PrefabCollectionSystem _PrefabCollectionSystem = this._PrefabCollectionSystem

		if ( != local6)

		    T value = .Value
		else
		    ulong local11 = 0

		    [instruction error - managed method being called is null]
		endif
        
		ulong local12 = 0
		this._SelectedMissionData = local12
		this._SelectedMissionData.has_value = local12
		this. = local12

		Unity.Entities.EntityManager entityManager = base.EntityManager
		Unity.Entities.Entity CurrentMapZoneDataEntity = menu.<CurrentMapZoneDataEntity>k__BackingField

		System.Boolean boolean = EntityManagerExtensions.TryGetComponentData<ProjectM.Terrain.MapZoneData>()

		if (boolean == False)
            goto INSN_1823829DB
        endif
		ProjectM.PrefabCollectionSystem _PrefabCollectionSystem2 = this._PrefabCollectionSystem

		System.Boolean boolean2 = entityManager.TryGetValue(CurrentMapZoneDataEntity, local6) //(TKey key, TValue& item)

		if (boolean2 == False)
            goto INSN_1823829DB
        endif

		Unity.Entities.EntityManager entityManager2 = base.EntityManager

		ProjectM.MissionData componentData = .GetComponentData<ProjectM.MissionData>()
		ulong local23 = 0

		..ctor()
		this._SelectedMissionData = constant47
		this. = local23

		INSN_1823829DB:
		  = this.
		menu.ShowPanel = local23
		  = this.

		if (local23 != 0)
            goto INSN_182382A23
        endif
		UnityEngine.GameObject parent_SelectServant = menu.Parent_SelectServant

		UnityEngine.GameObject gameObject = parent_SelectServant.gameObject
		ulong local29 = 0

		StunShared.UI.UIHelper.SetActive(gameObject, local29) //(GameObject gameObject, Boolean isActive)
		  = this.

		if (gameObject != 0)
            goto INSN_182382A23
        endif
		newMission.m_value = local6

		INSN_182382A23:

		T value2 = .Value

		Unity.Entities.Entity item = .Item

		Unity.Entities.EntityManager entityManager3 = base.EntityManager

		Unity.Entities.DynamicBuffer`1<ProjectM.PerksBuffer> buffer = .GetBuffer<ProjectM.PerksBuffer>()

		T value3 = .Value

		[instruction error - managed method being called is null]

		if (value3 == 0)
            goto INSN_182382BBB
        endif
		System.Collections.Generic.List`1<MissionServantEntry/Data> _MissionServantEntryDatas = this._MissionServantEntryDatas

		_MissionServantEntryDatas.Clear()

		T value4 = .Value

		if (value4 <= 0)
            goto INSN_182382BBB
        endif
		System.Collections.Generic.List`1<MissionServantEntry/Data> _MissionServantEntryDatas2 = this._MissionServantEntryDatas
		System.Collections.Generic.List`1<MissionPerkEntry/Data> list = new System.Collections.Generic.List`1<MissionPerkEntry/Data>()

		list..ctor()

		_MissionServantEntryDatas2.Add()
		local6 += 1

		T value5 = .Value

		INSN_182382BBB:
		System.Collections.Generic.List`1<MissionPerkEntry/Data> _MissionPerkEntryDatas = this._MissionPerkEntryDatas

		_MissionPerkEntryDatas.Clear()

		_MissionPerkEntryDatas..ctor()

		System.Int32 length = .Length

		if (length <= 0)
            goto INSN_182382DA7
        endif

		ProjectM.PerksBuffer item2 = .Item
		ProjectM.GameDataSystem _GameDataSystem = this._GameDataSystem
		ulong local51 = 0

		ProjectM.ManagedDataRegistry managedDataRegistry = _GameDataSystem.ManagedDataRegistry

		System.Boolean boolean3 = .TryGet<ProjectM.ManagedPerkData>(local51, local6) //(PrefabGUID prefabGUID, T& component)

		if (boolean3 == False)
            goto INSN_182382D8C
        endif
		ulong local54 = 0
		  = local6.

		System.Boolean boolean4 = this.HasAssignedServantWithPerk(local6) //(PrefabGUID perkId)
		ProjectM.UI.GridSelectionGroup`2<MissionPerkEntry,MissionPerkEntry/Data> missionPerkGroup = menu.MissionPerkGroup

		System.Boolean boolean5 = missionPerkGroup.TryGetHoveredEntry(local6) //(T& entry)

		if (boolean5 == False)
            goto INSN_182382D00
        endif
		  = local6.

		[instruction error - managed method being called is null]

		INSN_182382D00:
		ulong local60 = 0
		System.Collections.Generic.List`1<MissionPerkEntry/Data> _MissionPerkEntryDatas2 = this._MissionPerkEntryDatas

		_MissionPerkEntryDatas2.Add(local6) //(T item)

		if ( == 0)
            goto INSN_182382D8C
        endif

		System.Boolean boolean6 = Unity.Collections.NativeArrayExtensions.Contains<ProjectM.PrefabGUID, ProjectM.PrefabGUID>(local54, local6) //(NativeList`1 list, U value)

		if (boolean6 != False)
            goto INSN_182382D8C
        endif

		.Add(local6) //(T& value)

		INSN_182382D8C:
		local6 += 1

		System.Int32 length2 = .Length

		INSN_182382DA7:

		.Dispose()
		ProjectM.GameDataSystem _GameDataSystem2 = this._GameDataSystem

		ProjectM.ManagedDataRegistry managedDataRegistry2 = _GameDataSystem2.ManagedDataRegistry

		T value6 = .Value

		System.Boolean boolean7 = .TryGet<ProjectM.ManagedMissionData>()

		if (boolean7 == False)
            goto INSN_182382F51
        endif
		LocalizedText text_MissionName = menu.Text_MissionName
		  = local6.

		text_MissionName.Set()
		LocalizedText text_MissionDesc = menu.Text_MissionDesc
		  = local6.

		text_MissionDesc.Set()
		UnityEngine.UI.Image image_MissionImage = menu.Image_MissionImage
		  = local6.

		image_MissionImage.sprite = local6
		LocalizedText text_MissionDifficulty = menu.Text_MissionDifficulty

		T value7 = .Value
		 -= local6

		StunLocalization.LocalizedKeyValue localizedKeyValue = StunLocalization.LocalizedKeyValue.Create()

		text_MissionDifficulty.SetKeyValue()
		LocalizedText text_MissionDifficulty2 = menu.Text_MissionDifficulty

		if (local6 <= 0)
            goto INSN_182382F2E
        endif

		UnityEngine.Color green = UnityEngine.Color.green

		INSN_182382F2E:

		UnityEngine.Color white = UnityEngine.Color.white

		text_MissionDifficulty2.SetColor()

		INSN_182382F51:
		ProjectM.UI.GridSelectionGroup`2<MissionPerkEntry,MissionPerkEntry/Data> missionPerkGroup2 = menu.MissionPerkGroup
		ulong local93 = 0
		System.Collections.Generic.List`1<MissionPerkEntry/Data> _MissionPerkEntryDatas3 = this._MissionPerkEntryDatas

		missionPerkGroup2.Refresh(_MissionPerkEntryDatas3, local93) //(List`1 entries, Boolean selectOnMouseDown)
		  = this.
		return white
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ServantMissionSubMenuMapper
	System.Boolean HasAssignedServantWithPerk(ProjectM.PrefabGUID perkId)
		System.Int32 local2 = perkId.GuidHash
		ulong local3 = 0
		ulong local4 = 0
		ulong local5 = 0
		System.Collections.Generic.List`1<MissionServantEntry/Data> _MissionServantEntryDatas = this._MissionServantEntryDatas
		ulong local8 = 0

		while (local5 < )
		    ulong local9 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		    T[] _items = _MissionServantEntryDatas._items
		    T t = _items[local8]

		    Unity.Entities.EntityManager entityManager = base.EntityManager

		    System.Boolean boolean = .Exists()

		    if (boolean != False)

		        System.Boolean boolean2 = base.HasComponent<ProjectM.Dead>()

		        if (boolean2 == False)

		            Unity.Entities.EntityManager entityManager2 = base.EntityManager

		            Unity.Entities.DynamicBuffer`1<ProjectM.PerksBuffer> buffer = .GetBuffer<ProjectM.PerksBuffer>()
		            ulong local20 = 0

		            System.Int32 length = .Length

		            if (length > 0)

		                ProjectM.PerksBuffer item = .Item
		                ProjectM.PrefabGUID local25 = item.Perk

		                [instruction error - managed method being called is null]

		                if (item != 0)
                            goto INSN_18237E3C3
                        endif
		                local20 += 1

		                System.Int32 length2 = .Length
		            endif
                    
		            System.Collections.Generic.List`1<MissionServantEntry/Data> _MissionServantEntryDatas2 = this._MissionServantEntryDatas
		            local4 += 1
		            local8 += 40
		            local5 = local4
		        endwhile
                
		        goto INSN_18237E3DD
                
		        System.Int64 local28 = 1
		        return local28

		        INSN_18237E3DD:
		        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ServantMissionSubMenuMapper
	System.Void Update_Servants(ProjectM.UI.ServantMissionSubMenu menu)
		ProjectM.UI.GridSelectionGroup`2<MissionServantEntry,MissionServantEntry/Data> missionAssignedServantGroup = menu.MissionAssignedServantGroup
		ulong local4 = 0
		System.Collections.Generic.List`1<MissionServantEntry/Data> _MissionServantEntryDatas = this._MissionServantEntryDatas

		missionAssignedServantGroup.Refresh(_MissionServantEntryDatas, local4) //(List`1 entries, Boolean selectOnMouseDown)
		System.Collections.Generic.List`1<MissionServantEntry/Data> _MissionServantEntryDatas2 = this._MissionServantEntryDatas
		ulong local7 = 0
		System.Int32 _size = _MissionServantEntryDatas2._size
		System.Collections.Generic.List`1<MissionServantEntry/Data> _MissionServantEntryDatas3 = this._MissionServantEntryDatas
		ulong local10 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()
		T[] _items = _MissionServantEntryDatas3._items
		T t = _items[]

		Unity.Entities.EntityManager entityManager = base.EntityManager

		System.Boolean boolean = .Exists()

		if (boolean != False)

		    System.Boolean boolean2 = base.HasComponent<ProjectM.Dead>()

		    if (boolean2 == False)
		    else
		        ulong local19 = 0

		        [instruction error - managed method being called is null]
		        System.Collections.Generic.List`1<MissionServantEntry/Data> _MissionServantEntryDatas4 = this._MissionServantEntryDatas

		        _MissionServantEntryDatas4.set_Item()
		    endif
            
		    ProjectM.UI.SimpleStunButton sendButton = menu.SendButton

		    sendButton.interactable = local7
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ServantMissionSubMenuMapper
	System.Void .ctor()
		System.Collections.Generic.List`1<MissionPerkEntry/Data> list = new System.Collections.Generic.List`1<MissionPerkEntry/Data>()

		list..ctor()
		this._MissionPerkEntryDatas = list
		System.Collections.Generic.List`1<MissionServantEntry/Data> list2 = new System.Collections.Generic.List`1<MissionServantEntry/Data>()

		list2..ctor()
		this._MissionServantEntryDatas = list2
		System.Collections.Generic.List`1<ServantSelectEntry/Data> list3 = new System.Collections.Generic.List`1<ServantSelectEntry/Data>()

		list3..ctor()
		this._AllServantEntryDatas = list3
		System.Collections.Generic.List`1<MissionLootResultEntry/Data> list4 = new System.Collections.Generic.List`1<MissionLootResultEntry/Data>()

		list4..ctor()
		this._MissionLootResultEntryDatas = list4

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ServantMissionSubMenuMapper
	System.Void <OnStartRunning>b__22_0(Unity.Entities.Entity entity, ProjectM.UI.ServantMissionSubMenu menu)
		this._ServantMissionSubMenu = menu
		ProjectM.UI.ServantMissionSubMenu _ServantMissionSubMenu = this._ServantMissionSubMenu
		ProjectM.GameDataSystem _GameDataSystem = this._GameDataSystem
		_ServantMissionSubMenu.GameDataSystem = _GameDataSystem
		ProjectM.UI.ServantMissionSubMenu _ServantMissionSubMenu2 = this._ServantMissionSubMenu
		ProjectM.UI.FakeTooltip fakeTooltip = _ServantMissionSubMenu2.FakeTooltip

		Unity.Entities.EntityManager entityManager = base.EntityManager

		fakeTooltip.InitializeTooltip()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ServantMissionSubMenuMapper
	System.Void <OnStartRunning>b__22_1()
		ulong local1 = 0
		ProjectM.UI.ServantMissionSubMenu _ServantMissionSubMenu = this._ServantMissionSubMenu
		ProjectM.UI.GridSelectionGroup`2<ServantSelectEntry,ServantSelectEntry/Data> listOfAllServantsGroup = _ServantMissionSubMenu.ListOfAllServantsGroup

		System.Boolean boolean = listOfAllServantsGroup.TryGetSelectedEntry()

		if (boolean != False)
		      = local2.
		      = local2.
		      = local2.
		      = local2.
		    ProjectM.UI.ServantMissionSubMenu _ServantMissionSubMenu2 = this._ServantMissionSubMenu
		    System.Collections.Generic.List`1<MissionServantEntry/Data> _MissionServantEntryDatas = this._MissionServantEntryDatas

		    _MissionServantEntryDatas.set_Item()
		    ProjectM.UI.ServantMissionSubMenu _ServantMissionSubMenu3 = this._ServantMissionSubMenu
		    UnityEngine.GameObject parent_SelectServant = _ServantMissionSubMenu3.Parent_SelectServant

		    UnityEngine.GameObject gameObject = parent_SelectServant.gameObject
		    ulong local15 = 0

		    StunShared.UI.UIHelper.SetActive(gameObject, local15) //(GameObject gameObject, Boolean isActive)
		    ProjectM.UI.ServantMissionSubMenu _ServantMissionSubMenu4 = this._ServantMissionSubMenu
		    ProjectM.UI.GridSelectionGroup`2<MissionServantEntry,MissionServantEntry/Data> missionAssignedServantGroup = _ServantMissionSubMenu4.MissionAssignedServantGroup

		    missionAssignedServantGroup.DeselectEntry()
		    ProjectM.UI.ServantMissionSubMenu _ServantMissionSubMenu5 = this._ServantMissionSubMenu
		    ProjectM.UI.GridSelectionGroup`2<ServantSelectEntry,ServantSelectEntry/Data> listOfAllServantsGroup2 = _ServantMissionSubMenu5.ListOfAllServantsGroup

		    listOfAllServantsGroup2.DeselectEntry()
		    ProjectM.UI.ServantMissionSubMenu _ServantMissionSubMenu6 = this._ServantMissionSubMenu
		    ProjectM.UISoundMapping uiSoundMapping = _ServantMissionSubMenu6.UiSoundMapping

		    ProjectM.Audio.UIAudio.Play(uiSoundMapping, 701) //(UISoundMapping soundMapping, UISoundType soundType)
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ServantMissionSubMenuMapper
	System.Void <OnStartRunning>b__22_2()
		System.Int32 84 = 84

		if ( != 0)
		    System.Collections.Generic.List`1<MissionServantEntry/Data> _MissionServantEntryDatas = this._MissionServantEntryDatas
		    System.Predicate`1<MissionServantEntry/Data> <>9__22_4 = ProjectM.UI.ServantMissionSubMenuMapper/<>c.<>9__22_4

		    if (<>9__22_4 == 0)
		        ProjectM.UI.ServantMissionSubMenuMapper/<>c <>c = ProjectM.UI.ServantMissionSubMenuMapper/<>c.<>9
		        System.Predicate`1<MissionServantEntry/Data> predicate = new System.Predicate`1<MissionServantEntry/Data>()

		        predicate..ctor(<>c, {'<OnStartRunning>b__22_4' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		         += 8
		        ProjectM.UI.ServantMissionSubMenuMapper/<>c.<>9 = predicate
		    endif
            

		    System.Collections.Generic.List`1<MissionServantEntry/Data> list = _MissionServantEntryDatas.FindAll(<>9__22_4) //(Predicate`1 match)

		    if ( <= 0)
                goto INSN_182380215
            endif
		    System.Collections.Generic.List`1<MissionServantEntry/Data> _MissionServantEntryDatas2 = this._MissionServantEntryDatas
		    System.Int32 _size = _MissionServantEntryDatas2._size

		    if (_size <= 0)
                goto INSN_182380041
            endif

		    if (_size != 0)
                goto INSN_18238002D
            endif
		    ulong local9 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()

		    INSN_18238002D:
		    T[] _items = _MissionServantEntryDatas2._items
		    T local11 = _items[0]

		    INSN_182380041:
		    ulong local12 = 0

		    [instruction error - managed method being called is null]

		    if ( <= 1)
                goto INSN_18238006E
            endif

		    if ( > 1)
                goto INSN_18238005A
            endif
		    ulong local13 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()

		    INSN_18238005A:
		    T[] _items2 = _MissionServantEntryDatas2._items
		    T local15 = _items2[5]

		    INSN_18238006E:
		    ulong local16 = 0

		    [instruction error - managed method being called is null]

		    if ( <= 2)
                goto INSN_18238009B
            endif

		    if ( > 2)
                goto INSN_182380087
            endif
		    ulong local17 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()

		    INSN_182380087:
		    T[] _items3 = _MissionServantEntryDatas2._items
		    T local19 = _items3[10]

		    INSN_18238009B:
		    ulong local20 = 0

		    [instruction error - managed method being called is null]
		    ulong local21 = 0

		    [instruction error - managed method being called is null]

		    [instruction error - managed method being called is null]

		    if (_items3 != 0)
                goto INSN_1823800F4
            endif
		    ulong local23 = 0

		    [instruction error - managed method being called is null]

		    [instruction error - managed method being called is null]

		    if (_items3 != 0)
                goto INSN_1823800F4
            endif
		    ulong local25 = 0

		    [instruction error - managed method being called is null]

		    [instruction error - managed method being called is null]

		    if (_items3 == 0)
                goto INSN_182380215
            endif

		    INSN_1823800F4:
		    ProjectM.UI.ServantMissionSubMenu _ServantMissionSubMenu = this._ServantMissionSubMenu

		    ProjectM.Terrain.MapZoneData component = _items3.GetComponent<ProjectM.Terrain.MapZoneData>()
		      = component.
		      = component.
		      = component.

		    Unity.Entities.EntityManager entityManager = base.EntityManager

		    ProjectM.Terrain.MapZoneId zoneId = .ZoneId
		    ProjectM.UI.ServantMissionSubMenu _ServantMissionSubMenu2 = this._ServantMissionSubMenu
		    System.Byte zoneIndex = zoneId.ZoneIndex
		    UnityEngine.UI.Slider sider_MissionLength = _ServantMissionSubMenu2.Sider_MissionLength

		    System.Single value = sider_MissionLength.value

		    ProjectM.EventHelper.TrySendOnMission()
		    ProjectM.UI.ServantMissionSubMenu _ServantMissionSubMenu3 = this._ServantMissionSubMenu
		    ulong local45 = 0

		    [instruction error - managed method being called is null]
		    _ServantMissionSubMenu3.<CurrentMapZoneDataEntity>k__BackingField = 0
		    ProjectM.UI.ServantMissionSubMenu _ServantMissionSubMenu4 = this._ServantMissionSubMenu
		    ProjectM.UISoundMapping uiSoundMapping = _ServantMissionSubMenu4.UiSoundMapping

		    ProjectM.Audio.UIAudio.Play()

		    INSN_182380215:
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ServantMissionSubMenuMapper
	System.Void <OnStartRunning>b__22_3(System.Int32 itemIndex)
		ProjectM.UI.ServantMissionSubMenu _ServantMissionSubMenu = this._ServantMissionSubMenu
		UnityEngine.GameObject parent_SelectServant = _ServantMissionSubMenu.Parent_SelectServant

		UnityEngine.GameObject gameObject = parent_SelectServant.gameObject

		StunShared.UI.UIHelper.SetActive(gameObject, True) //(GameObject gameObject, Boolean isActive)
		ProjectM.UI.ServantMissionSubMenu _ServantMissionSubMenu2 = this._ServantMissionSubMenu
		_ServantMissionSubMenu2.SelectedMissionServantIndex = itemIndex
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ServantMissionSubMenuMapper
	System.Void <OnStartRunning>b__22_5(System.Int32 entryIndex)
		System.Collections.Generic.List`1<MissionServantEntry/Data> _MissionServantEntryDatas = this._MissionServantEntryDatas
		ulong local3 = 0

		_MissionServantEntryDatas.set_Item(entryIndex, local3) //(Int32 index, T value)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ServantMissionSubMenuMapper
	System.Void OnCreateForCompiler()

		base..ctor()
		System.Int64 local2 = 1
		Unity.Entities.EntityQueryDesc[] local3 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local3[0] = entityQueryDesc
		System.Int64 local6 = 1
		Unity.Entities.ComponentType[] local7 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.UI.ServantMissionSubMenu>()
		local7[0] = componentType
		entityQueryDesc.All = local7

		[instruction error - managed method being called is null]
		this.<>OnStartRunning_LambdaJob0_entityQuery = constant31
		this._Query = constant32
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local12 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local12, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.UI.ServantMissionSubMenuMapper/ProjectM.UI.<>c__DisplayClass_OnStartRunning_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		ulong local13 = 0
		ulong local14 = 0
		System.Int32 constant38 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnStartRunning_LambdaJob0", {'constant38' (constant value of type System.UInt16)}, local13, local14) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnStartRunning_LambdaJob0_profilerMarker = intPtr
		System.Int64 local16 = 1
		Unity.Entities.EntityQueryDesc[] local17 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc2 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc2..ctor()
		local17[0] = entityQueryDesc2
		System.Int64 local20 = 1
		Unity.Entities.ComponentType[] local21 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.ServantCoffinstation>()
		local21[0] = componentType2
		entityQueryDesc2.All = local21

		[instruction error - managed method being called is null]
		this.<>OnUpdate_LambdaJob0_entityQuery = constant57
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate2 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local26 = 0

		jobChunkRunWithoutJobSystemDelegate2..ctor(local26, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.UI.ServantMissionSubMenuMapper/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate2
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.UI.ServantMissionSubMenuMapper/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate3 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.UI.ServantMissionSubMenuMapper/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate3
		ulong local30 = 0
		ulong local31 = 0
		System.Int32 constant67 = 1

		System.IntPtr intPtr2 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob0", {'constant67' (constant value of type System.UInt16)}, local30, local31) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob0_profilerMarker = intPtr2
		System.Int64 local33 = 1
		Unity.Entities.ComponentType[] local34 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.LocalUser>()
		local34[0] = componentType3

		[instruction error - managed method being called is null]
		this._SingletonEntityQuery_LocalUser_22 = constant76
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ServantMissionSubMenuMapper
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnStartRunning_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.UI.ServantMissionSubMenu>()
		local4[0] = componentType
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant25
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ServantMissionSubMenuMapper
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.ServantCoffinstation>()
		local4[0] = componentType
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant25
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ServantMissionSubMenuMapper
	static System.Void Initialize$<>c__DisplayClass_OnUpdate_LambdaJob0_RunWithoutJobSystem_00000B10$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return


