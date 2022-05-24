Type: PylonstationSubMenuMapper


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PylonstationSubMenuMapper
	System.Void OnCreate()

		Unity.Entities.World world = base.World

		ProjectM.GameDataSystem existingSystem = world.GetExistingSystem<ProjectM.GameDataSystem>()
		this._GameDataSystem = existingSystem

		Unity.Entities.EntityManager entityManager = base.EntityManager

		SingletonAccessor`1<T> singletonAccessor = SingletonAccessor`1.Create()
		this._ServerBalanceSettings = constant16

		Unity.Entities.World world2 = base.World

		ProjectM.PrefabCollectionSystem existingSystem2 = world2.GetExistingSystem<ProjectM.PrefabCollectionSystem>()
		this._PrefabCollectionSystem = existingSystem2
		Unity.Entities.ComponentType[] local10 = new Unity.Entities.ComponentType[1]

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'PylonstationSubMenu' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.op_Implicit(typeFromHandle) //(Type type)
		local10[0] = componentType

		[instruction error - managed method being called is null]
		this._Query = constant32
		Unity.Entities.ComponentType[] local16 = new Unity.Entities.ComponentType[2]

		System.Type typeFromHandle2 = System.Type.GetTypeFromHandle({'Controller' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle2) //(Type type)
		local16[0] = componentType2

		System.Type typeFromHandle3 = System.Type.GetTypeFromHandle({'LocalUser' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle3) //(Type type)
		local16[1] = componentType3

		[instruction error - managed method being called is null]
		Unity.Entities.EntityQuery _Query = this._Query
		this._LocalPlayerQuery = constant41

		base.RequireForUpdate(_Query) //(EntityQuery query)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PylonstationSubMenuMapper
	System.Void OnDestroy()

		.Dispose()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PylonstationSubMenuMapper
	System.Void OnStartRunning()
		. = 18446744073709551614
		ulong local1 = 0

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities
		ulong local5 = 0

		.ScheduleTimeInitialize(this) //(PylonstationSubMenuMapper componentSystem)

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>OnStartRunning_LambdaJob0_entityQuery = this.<>OnStartRunning_LambdaJob0_entityQuery
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.UI.PylonstationSubMenuMapper/ProjectM.UI.<>c__DisplayClass_OnStartRunning_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst
		Unity.Profiling.ProfilerMarker <>OnStartRunning_LambdaJob0_profilerMarker = this.<>OnStartRunning_LambdaJob0_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.UI.PylonstationSubMenuMapper/ProjectM.UI.<>c__DisplayClass_OnStartRunning_LambdaJob0>(local5, <>OnStartRunning_LambdaJob0_entityQuery, s_RunWithoutJobSystemDelegateFieldNoBurst) //(T& jobData, EntityQuery query, JobChunkRunWithoutJobSystemDelegate functionPointer)

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local5) //(IntPtr markerPtr)

		if (constant12 == 0)
		    return
		endif
        



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PylonstationSubMenuMapper
	System.Void HandleUpgradeButtonClicked()
		System.Int32 96 = 96
		ulong local2 = 0
		ulong local3 = 0

		Unity.Entities.EntityManager entityManager = base.EntityManager
		Unity.Entities.Entity _MenuEntity = this._MenuEntity

		ProjectM.UI.PylonstationSubMenuMapper/PylonstationTarget componentData = this.GetComponentData<ProjectM.UI.PylonstationSubMenuMapper/PylonstationTarget>(_MenuEntity) //(Entity entity)

		Unity.Entities.EntityManager entityManager2 = base.EntityManager

		System.Boolean boolean = EntityManagerExtensions.TryGetComponentData<ProjectM.Pylonstation>()

		if (boolean != False)

		    System.Boolean boolean2 = this.TryGetLocalPlayer(local3, local3) //(Entity& localPlayer, Entity& localUser)
		    ulong local13 = 0

		    Unity.Entities.EntityManager entityManager3 = base.EntityManager

		    Unity.Entities.DynamicBuffer`1<ProjectM.PylonstationUpgradesBuffer> buffer = .GetBuffer<ProjectM.PylonstationUpgradesBuffer>(local13) //(Entity entity)

		    System.Int32 length = .Length

		    if (length > 0)

		        ProjectM.PylonstationUpgradesBuffer item = .Item
		        ProjectM.GameDataSystem _GameDataSystem = this._GameDataSystem
		        ProjectM.PrefabGUID local21 = item.UpgradeGuid

		        System.Boolean boolean3 = _GameDataSystem.TryGetValue(local21, local2) //(TKey key, TValue& item)

		        if (boolean3 != False)
		            boolean3 += 1

		            if (local2 == boolean3)
		                ulong local23 = 0

		                Unity.Entities.EntityManager entityManager4 = base.EntityManager

		                Unity.Entities.DynamicBuffer`1<ProjectM.UpgradeRequirementBuffer> buffer2 = .GetBuffer<ProjectM.UpgradeRequirementBuffer>(local23) //(Entity entity)

		                System.Int32 length2 = .Length

		                if (length2 > 0)

		                    ProjectM.UpgradeRequirementBuffer item2 = .Item
		                    ProjectM.GameDataSystem _GameDataSystem2 = this._GameDataSystem

		                    ProjectM.ManagedDataRegistry managedDataRegistry = _GameDataSystem2.ManagedDataRegistry
		                    ProjectM.PrefabGUID local32 = item2.Guid

		                    System.Boolean boolean4 = _GameDataSystem2.TryGet<ProjectM.ManagedItemData>(local32, local3) //(PrefabGUID prefabGUID, T& component)

		                    if (boolean4 != False)
		                        ulong local34 = 0

		                        Unity.Entities.EntityManager entityManager5 = base.EntityManager
		                        ProjectM.PrefabGUID local36 = item2.Guid

		                        System.Boolean boolean5 = ProjectM.InventoryUtilities.HasItemInInventory()

		                        if (boolean5 == False)
                                    goto INSN_18278CB02
                                endif
		                    endif
                            
		                    local3 += 1

		                    System.Int32 length3 = .Length

		                    INSN_18278CB02:
		                endif
                        
		                local3 += 1

		                System.Int32 length4 = .Length

		                if (1 != 0)
                            goto INSN_18278CB41
                        endif

		                ProjectM.SyncedServerDebugSettings syncedServerDebugSettings = ProjectM.SyncedServerDebugSettings.Get()

		                if (constant51 == 0)
                            goto INSN_18278CB59
                        endif
		            endif
                    

		            Unity.Entities.EntityManager entityManager6 = base.EntityManager

		            ProjectM.EventHelper.TrySendUpgradeEvent()

		            INSN_18278CB59:
		        endif
                
		        return
		        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PylonstationSubMenuMapper
	System.Void HandleClaimButtonClicked()
		System.Int32 96 = 96
		ulong local3 = 0
		ulong local4 = 0

		Unity.Entities.EntityManager entityManager = base.EntityManager
		Unity.Entities.Entity _MenuEntity = this._MenuEntity

		ProjectM.UI.PylonstationSubMenuMapper/PylonstationTarget componentData = this.GetComponentData<ProjectM.UI.PylonstationSubMenuMapper/PylonstationTarget>(_MenuEntity) //(Entity entity)

		Unity.Entities.EntityManager entityManager2 = base.EntityManager

		System.Boolean boolean = EntityManagerExtensions.TryGetComponentData<ProjectM.Pylonstation>()

		if (boolean != False)

		    System.Boolean boolean2 = this.TryGetLocalPlayer(local4, local4) //(Entity& localPlayer, Entity& localUser)

		    Unity.Entities.EntityManager entityManager3 = base.EntityManager

		    System.Boolean boolean3 = EntityManagerExtensions.TryGetComponentData<ProjectM.Network.UserHeartCount>(entityManager3, local4, local4) //(EntityManager entityManager, Entity entity, T& component)

		    if (boolean3 != False)

		        System.Boolean boolean4 = .HasSingleton()

		        if (boolean4 != False)

		            T singleton = .GetSingleton()
		            ulong local19 = 0

		            Unity.Entities.EntityManager entityManager4 = base.EntityManager

		            Unity.Entities.DynamicBuffer`1<ProjectM.PylonstationCastleClaimBuffer> buffer = .GetBuffer<ProjectM.PylonstationCastleClaimBuffer>(local19) //(Entity entity)
		            ulong local22 = 0

		            ProjectM.UserCastleLimit/StructData item = .Item
		            item += 1

		            System.Int32 length = item.Length

		            if (length > 0)

		                ProjectM.PylonstationCastleClaimBuffer item2 = item.Item
		                ProjectM.GameDataSystem _GameDataSystem = this._GameDataSystem
		                Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.CastleClaimData> CastleClaimHashLookupMap = _GameDataSystem.<CastleClaimHashLookupMap>k__BackingField
		                ProjectM.PrefabGUID local28 = item2.CastleClaimGuid

		                System.Boolean boolean5 = .TryGetValue(local28, local3) //(TKey key, TValue& item)

		                if (boolean5 != False)
		                    ulong local30 = 0

		                    Unity.Entities.EntityManager entityManager5 = base.EntityManager

		                    Unity.Entities.DynamicBuffer`1<ProjectM.CastleClaimRequirementBuffer> buffer2 = .GetBuffer<ProjectM.CastleClaimRequirementBuffer>(local30) //(Entity entity)

		                    System.Int32 length2 = .Length

		                    if (length2 > 0)

		                        ProjectM.CastleClaimRequirementBuffer item3 = .Item
		                        ProjectM.GameDataSystem _GameDataSystem2 = this._GameDataSystem

		                        ProjectM.ManagedDataRegistry managedDataRegistry = _GameDataSystem2.ManagedDataRegistry
		                        ProjectM.PrefabGUID local39 = item3.Guid

		                        System.Boolean boolean6 = .TryGet<ProjectM.ManagedItemData>(local39, local4) //(PrefabGUID prefabGUID, T& component)

		                        if (boolean6 != False)
		                            ulong local41 = 0

		                            Unity.Entities.EntityManager entityManager6 = base.EntityManager
		                            ProjectM.PrefabGUID local43 = item3.Guid

		                            System.Boolean boolean7 = ProjectM.InventoryUtilities.HasItemInInventory()

		                            if (boolean7 == False)
                                        goto INSN_18278C2BE
                                    endif
		                        endif
                                
		                        local4 += 1

		                        System.Int32 length3 = .Length

		                        INSN_18278C2BE:
		                    endif
                            
		                    local4 += 1

		                    System.Int32 length4 = .Length

		                    if (1 != 0)
                                goto INSN_18278C305
                            endif

		                    ProjectM.SyncedServerDebugSettings syncedServerDebugSettings = ProjectM.SyncedServerDebugSettings.Get()

		                    if (constant65 != 0)
                                goto INSN_18278C305
                            endif
		                endif
                        

		                Unity.Entities.EntityManager entityManager7 = base.EntityManager

		                ProjectM.EventHelper.TrySendClaimEvent()
		            endif
                    
		        endif
                
		        return
		        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PylonstationSubMenuMapper
	System.Void HandleDestroyButtonClicked()
		System.Int32 96 = 96
		ulong local2 = 0

		Unity.Entities.EntityManager entityManager = base.EntityManager
		Unity.Entities.Entity _MenuEntity = this._MenuEntity

		ProjectM.UI.PylonstationSubMenuMapper/PylonstationTarget componentData = this.GetComponentData<ProjectM.UI.PylonstationSubMenuMapper/PylonstationTarget>(_MenuEntity) //(Entity entity)

		Unity.Entities.EntityManager entityManager2 = base.EntityManager

		System.Boolean boolean = EntityManagerExtensions.TryGetComponentData<ProjectM.Pylonstation>()

		if (boolean != False)

		    System.Boolean boolean2 = this.TryGetLocalPlayer()

		    System.Boolean boolean3 = .HasSingleton()

		    if (boolean3 != False)

		        T singleton = .GetSingleton()
		        ulong local15 = 0

		        [instruction error - managed method being called is null]

		        [instruction error - managed method being called is null]
		        ulong local17 = 0

		        Unity.Entities.EntityManager entityManager3 = base.EntityManager

		        Unity.Entities.DynamicBuffer`1<ProjectM.PylonstationCastleDestroyBuffer> buffer = .GetBuffer<ProjectM.PylonstationCastleDestroyBuffer>(local17) //(Entity entity)
		        ulong local20 = 0

		        System.Int32 length = .Length

		        if (length > 0)

		            ProjectM.PylonstationCastleDestroyBuffer item = .Item
		            ProjectM.GameDataSystem _GameDataSystem = this._GameDataSystem
		            ProjectM.PrefabGUID local26 = item.CastleDestroyGuid

		            System.Boolean boolean4 = _GameDataSystem.TryGetValue(local26, local2) //(TKey key, TValue& item)

		            if (boolean4 != False)
		                ulong local28 = 0

		                Unity.Entities.EntityManager entityManager4 = base.EntityManager

		                Unity.Entities.DynamicBuffer`1<ProjectM.CastleDestroyRequirementBuffer> buffer2 = .GetBuffer<ProjectM.CastleDestroyRequirementBuffer>(local28) //(Entity entity)
		                ulong local31 = 0

		                System.Int32 length2 = .Length

		                if (length2 > 0)

		                    ProjectM.CastleDestroyRequirementBuffer item2 = .Item
		                    ProjectM.GameDataSystem _GameDataSystem2 = this._GameDataSystem

		                    ProjectM.ManagedDataRegistry managedDataRegistry = _GameDataSystem2.ManagedDataRegistry
		                    ProjectM.PrefabGUID local38 = item2.Guid

		                    System.Boolean boolean5 = _GameDataSystem2.TryGet<ProjectM.ManagedItemData>(local38, local2) //(PrefabGUID prefabGUID, T& component)

		                    if (boolean5 != False)
		                        ulong local40 = 0

		                        Unity.Entities.EntityManager entityManager5 = base.EntityManager
		                        ProjectM.PrefabGUID local43 = item2.Guid

		                        System.Boolean boolean6 = ProjectM.InventoryUtilities.HasItemInInventory()

		                        if (boolean6 == False)
                                    goto INSN_18278C716
                                endif
		                    endif
                            
		                    local31 += 1

		                    System.Int32 length3 = .Length

		                    INSN_18278C716:
		                endif
                        
		                local20 += 1

		                System.Int32 length4 = .Length

		                if (1 != 0)
                            goto INSN_18278C75E
                        endif

		                ProjectM.SyncedServerDebugSettings syncedServerDebugSettings = ProjectM.SyncedServerDebugSettings.Get()

		                if (constant60 != 0)
                            goto INSN_18278C75E
                        endif
		            else
		            endif
                    

		            if (constant60 == 0)
                        goto INSN_18278C783
                    endif

		            Unity.Entities.EntityManager entityManager6 = base.EntityManager

		            ProjectM.EventHelper.TrySendDestroyPylonEvent()

		            INSN_18278C783:
		        endif
                
		    endif
            
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PylonstationSubMenuMapper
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
                goto INSN_18278D94B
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

		INSN_18278D94B:
		ulong local20 = 0
		return local20



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PylonstationSubMenuMapper
	System.Void OnUpdate()
		ulong local2 = 0
		ulong local3 = 0
		ulong local4 = 0

		Unity.Entities.BufferFromEntity`1<ProjectM.RecipeRequirementBuffer> local5 = .GetBufferFromEntity<ProjectM.RecipeRequirementBuffer>()
		  = local5.

		Unity.Entities.BufferFromEntity`1<ProjectM.UpgradeRequirementBuffer> local7 = .GetBufferFromEntity<ProjectM.UpgradeRequirementBuffer>()
		  = local7.

		Unity.Entities.BufferFromEntity`1<ProjectM.CastleClaimRequirementBuffer> local9 = .GetBufferFromEntity<ProjectM.CastleClaimRequirementBuffer>()
		  = local9.

		Unity.Entities.BufferFromEntity`1<ProjectM.CastleDestroyRequirementBuffer> local11 = .GetBufferFromEntity<ProjectM.CastleDestroyRequirementBuffer>()
		  = local11.

		Unity.Entities.BufferFromEntity`1<ProjectM.RecipeOutputBuffer> local13 = .GetBufferFromEntity<ProjectM.RecipeOutputBuffer>()
		  = local13.
		ulong local15 = 0

		System.Boolean local16 = .HasSingleton()

		if (local16 != False)

		    T local17 = .GetSingleton()
		    this.pylonPenalties = 0



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PylonstationSubMenuMapper
	System.Void .ctor()
		System.Collections.Generic.List`1<RefinementstationRecipeEntry/Data> list = new System.Collections.Generic.List`1<RefinementstationRecipeEntry/Data>()

		list..ctor()
		this._RecipesDatas = list
		System.Collections.Generic.List`1<ProjectM.UI.TooltipPenaltyEntry/Data> list2 = new System.Collections.Generic.List`1<ProjectM.UI.TooltipPenaltyEntry/Data>()

		list2..ctor()
		this._FloorPenaltiesData = list2
		System.Collections.Generic.List`1<ProjectM.UI.TooltipPenaltyEntry/Data> list3 = new System.Collections.Generic.List`1<ProjectM.UI.TooltipPenaltyEntry/Data>()

		list3..ctor()
		this._FountainPenaltiesData = list3
		System.Collections.Generic.List`1<ItemGridSelectionEntry/Data> list4 = new System.Collections.Generic.List`1<ItemGridSelectionEntry/Data>()

		list4..ctor()
		this._InventoryDatas = list4

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PylonstationSubMenuMapper
	System.Void <OnStartRunning>b__18_0(Unity.Entities.Entity menuEntity, ProjectM.UI.PylonstationSubMenu menu)
		ProjectM.UI.StunHovereableButton penaltyInfo = menu.PenaltyInfo
		ulong local5 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(penaltyInfo, local5) //(Object x, Object y)

		if (boolean != False)
		    ulong local7 = 0
		    ProjectM.UI.BloodFountainPenaltiesTooltip penaltiesTooltip = menu.PenaltiesTooltip

		    StunShared.UI.UIHelper.SetActive<ProjectM.UI.BloodFountainPenaltiesTooltip>(penaltiesTooltip, local7) //(T behaviour, Boolean isActive)
		endif
        
		this._Menu = menu
		this._MenuEntity = menuEntity
		  = boolean.
		  = boolean.

		.RemoveAllListeners()
		  = boolean.
		UnityEngine.Events.UnityAction unityAction = new UnityEngine.Events.UnityAction()

		unityAction..ctor(this, {'HandleUpgradeButtonClicked' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		menuEntity.AddListener(unityAction) //(UnityAction call)
		  = unityAction.
		  = unityAction.

		menuEntity.RemoveAllListeners()
		  = unityAction.
		  = menuEntity.
		UnityEngine.Events.UnityAction unityAction2 = new UnityEngine.Events.UnityAction()

		unityAction2..ctor(this, {'HandleClaimButtonClicked' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		menuEntity.AddListener(unityAction2) //(UnityAction call)
		  = unityAction2.
		  = unityAction2.

		menuEntity.RemoveAllListeners()
		  = unityAction2.
		  = menuEntity.
		UnityEngine.Events.UnityAction unityAction3 = new UnityEngine.Events.UnityAction()

		unityAction3..ctor(this, {'HandleDestroyButtonClicked' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		menuEntity.AddListener(unityAction3) //(UnityAction call)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PylonstationSubMenuMapper
	System.Void OnCreateForCompiler()

		base..ctor()
		Unity.Entities.EntityQueryDesc[] local2 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local2[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local5 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.UI.PylonstationSubMenu>()
		local5[0] = componentType
		entityQueryDesc.All = local5

		[instruction error - managed method being called is null]
		this.<>OnStartRunning_LambdaJob0_entityQuery = constant33
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local10 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local10, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.UI.PylonstationSubMenuMapper/ProjectM.UI.<>c__DisplayClass_OnStartRunning_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		ulong local11 = 0
		ulong local12 = 0
		System.Int32 constant39 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnStartRunning_LambdaJob0", {'constant39' (constant value of type System.UInt16)}, local11, local12) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnStartRunning_LambdaJob0_profilerMarker = intPtr
		Unity.Entities.EntityQueryDesc[] local14 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc2 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc2..ctor()
		local14[0] = entityQueryDesc2
		Unity.Entities.ComponentType[] local17 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadWrite<ProjectM.UI.PylonstationSubMenu>()
		local17[0] = componentType2
		entityQueryDesc2.All = local17

		[instruction error - managed method being called is null]
		this.<>OnUpdate_LambdaJob0_entityQuery = constant60
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate2 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local22 = 0

		jobChunkRunWithoutJobSystemDelegate2..ctor(local22, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.UI.PylonstationSubMenuMapper/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate2
		ulong local23 = 0
		ulong local24 = 0
		System.Int32 constant66 = 1

		System.IntPtr intPtr2 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob0", {'constant66' (constant value of type System.UInt16)}, local23, local24) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob0_profilerMarker = intPtr2
		Unity.Entities.ComponentType[] local26 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.LocalUser>()
		local26[0] = componentType3

		[instruction error - managed method being called is null]
		this._SingletonEntityQuery_LocalUser_17 = constant76
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PylonstationSubMenuMapper
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnStartRunning_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.UI.PylonstationSubMenu>()
		local4[0] = componentType
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant25
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PylonstationSubMenuMapper
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.UI.PylonstationSubMenu>()
		local4[0] = componentType
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant25
		return componentSystem
		throw new System.NullReferenceException()


