Type: PylonstationSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.PylonstationSystem
	System.Void OnCreate()

		Unity.Entities.World world = base.World

		ProjectM.GameDataSystem existingSystem = world.GetExistingSystem<ProjectM.GameDataSystem>()
		this._GameDataSystem = existingSystem

		Unity.Entities.EntityManager entityManager = base.EntityManager

		SingletonAccessor`1<T> singletonAccessor = SingletonAccessor`1.Create()
		this._ServerBalanceSettings = constant15

		Unity.Entities.World world2 = base.World

		ProjectM.Network.NetworkIdSystem existingSystem2 = world2.GetExistingSystem<ProjectM.Network.NetworkIdSystem>()
		this._NetworkIdSystem = existingSystem2
		Unity.Entities.ComponentType[] local10 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.ClaimPylonEvent>()
		local10[0] = componentType

		[instruction error - managed method being called is null]
		this._ClaimPylonQuery = constant26
		Unity.Entities.ComponentType[] local13 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.DestroyPylonEvent>()
		local13[0] = componentType2

		[instruction error - managed method being called is null]
		this._DestroyPylonQuery = constant32

		Unity.Entities.World world3 = base.World

		ProjectM.PrefabCollectionSystem existingSystem3 = world3.GetExistingSystem<ProjectM.PrefabCollectionSystem>()
		this._PrefabCollectionSystem = existingSystem3
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.PylonstationSystem
	System.Void OnUpdate()
		ulong local3 = 0
		ulong local6 = 0
		ulong local7 = 0

		base.CompleteDependency()
		ProjectM.Network.NetworkIdSystem _NetworkIdSystem = this._NetworkIdSystem

		Unity.Collections.NativeHashMap`2<ProjectM.Network.NetworkId,Unity.Entities.Entity> networkIdMapAsync = .GetNetworkIdMapAsync()

		.Complete()
		ProjectM.GameDataSystem _GameDataSystem = this._GameDataSystem
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.RecipeData> RecipeHashLookupMap = _GameDataSystem.<RecipeHashLookupMap>k__BackingField

		ProjectM.SyncedServerDebugSettings syncedServerDebugSettings = ProjectM.SyncedServerDebugSettings.Get()
		System.Boolean allWaypointsUnlocked = syncedServerDebugSettings.AllWaypointsUnlocked
		System.Boolean everyoneIsAdmin = syncedServerDebugSettings.EveryoneIsAdmin
		System.Boolean _Initialized = syncedServerDebugSettings._Initialized

		System.Boolean boolean = base.HasSingleton<ProjectM.ServerTime>()

		if (boolean != False)

		    ProjectM.ServerTime singleton = .GetSingleton<ProjectM.ServerTime>()
		endif
        

		System.Boolean boolean2 = .HasSingleton()

		if (boolean2 == False)
            goto INSN_180CE5B9B
        endif

		T singleton2 = .GetSingleton()

		INSN_180CE5B9B:

		System.Boolean isEmptyIgnoreFilter = .IsEmptyIgnoreFilter

		if (isEmptyIgnoreFilter != False)
            goto INSN_180CE67D9
        endif
		System.Int64 local36 = 4
		System.UInt32 local37 = local36 - 1

		..ctor()

		ProjectM.TeamCheckerMain teamCheckerMain = ProjectM.TeamCheckerMain.Create()
		Unity.Collections.NativeList`1<Unity.Entities.Entity> _TeamsChecked = teamCheckerMain._TeamsChecked
		System.Int32 3 = 3

		..ctor(3) //(Allocator label)
		System.Int32 2 = 2

		Unity.Collections.NativeArray`1<Unity.Entities.Entity> nativeArray = .ToEntityArray()

		if (local7 >= )
            goto INSN_180CE675C
        endif
		ulong local47 = 0

		Unity.Entities.EntityManager entityManager = base.EntityManager

		System.Boolean boolean3 = EntityManagerExtensions.TryGetComponentData<ProjectM.Network.ClaimPylonEvent>()

		if (boolean3 == False)
            goto INSN_180CE6431
        endif

		Unity.Entities.EntityManager entityManager2 = base.EntityManager

		System.Boolean boolean4 = EntityManagerExtensions.TryGetComponentData<ProjectM.Network.FromCharacter>()

		if (boolean4 == False)
            goto INSN_180CE6431
        endif

		System.Boolean boolean5 = .TryGetValue(local7, local47) //(TKey key, TValue& item)

		if (boolean5 == False)
            goto INSN_180CE6431
        endif

		Unity.Entities.EntityManager entityManager3 = base.EntityManager

		System.Boolean boolean6 = .HasComponent<ProjectM.Pylonstation>(local47) //(Entity entity)

		if (boolean6 == False)
            goto INSN_180CE6431
        endif

		Unity.Entities.EntityManager entityManager4 = base.EntityManager

		System.Boolean boolean7 = .HasComponent<ProjectM.PylonstationCastleClaimBuffer>(local47) //(Entity entity)

		if (boolean7 == False)
            goto INSN_180CE6431
        endif

		Unity.Entities.EntityManager entityManager5 = base.EntityManager

		System.Boolean boolean8 = EntityManagerExtensions.TryGetComponentData<ProjectM.UserOwner>(entityManager5, local47, local6) //(EntityManager entityManager, Entity entity, T& component)

		if (boolean8 == False)
            goto INSN_180CE6431
        endif

		Unity.Entities.EntityManager entityManager6 = base.EntityManager

		System.Boolean boolean9 = EntityManagerExtensions.TryGetComponentData<ProjectM.ControlledBy>(entityManager6, local6, local47) //(EntityManager entityManager, Entity entity, T& component)

		if (boolean9 == False)
            goto INSN_180CE6431
        endif

		Unity.Entities.EntityManager entityManager7 = base.EntityManager

		System.Boolean isInteractingWithInventory = ProjectM.ClientEventValidation.IsInteractingWithInventory(local6, local47, entityManager7) //(Entity interactor, Entity inventory, EntityManager entityManager)

		if (isInteractingWithInventory == False)
            goto INSN_180CE6431
        endif

		Unity.Entities.EntityManager entityManager8 = base.EntityManager

		System.Boolean boolean10 = EntityManagerExtensions.TryGetComponentData<ProjectM.Team>(entityManager8, local47, local6) //(EntityManager entityManager, Entity entity, T& component)

		if (boolean10 == False)
            goto INSN_180CE6431
        endif

		Unity.Entities.EntityManager entityManager9 = base.EntityManager

		System.Boolean boolean11 = EntityManagerExtensions.TryGetComponentData<ProjectM.Team>(entityManager9, local6, local6) //(EntityManager entityManager, Entity entity, T& component)

		if (boolean11 == False)
            goto INSN_180CE6431
        endif

		Unity.Entities.EntityManager entityManager10 = base.EntityManager

		System.Boolean boolean12 = EntityManagerExtensions.TryGetBuffer<ProjectM.TeamAllies>(entityManager10, local6, local6) //(EntityManager entityManager, Entity entity, DynamicBuffer`1& buffer)

		if (boolean12 == False)
            goto INSN_180CE6431
        endif

		Unity.Entities.EntityManager entityManager11 = base.EntityManager

		ProjectM.Pylonstation componentData = .GetComponentData<ProjectM.Pylonstation>()
		System.Int32 pylonCount = componentData.PylonCount
		System.Int32 minutesRemaining = componentData.MinutesRemaining
		System.Int32 slotsPerLevel = componentData.SlotsPerLevel
		  = componentData.
		ProjectM.SequenceGUID levelUpGuid = componentData.LevelUpGuid
		System.Int32 pylonCount2 = componentData.PylonCount
		System.Int32 minutesRemaining2 = componentData.MinutesRemaining
		System.Int32 slotsPerLevel2 = componentData.SlotsPerLevel
		  = componentData.
		ProjectM.SequenceGUID levelUpGuid2 = componentData.LevelUpGuid
		ulong local92 = 0

		[instruction error - managed method being called is null]
		ProjectM.PrefabGUID local94 = componentData.CurrentRecipeGuid

		[instruction error - managed method being called is null]

		ProjectM.CastleClaimAndDestroyHelper.GetClaimAndDestroyInfo()

		if ( == 0)
            goto INSN_180CE6431
        endif

		Unity.Entities.EntityManager entityManager12 = base.EntityManager

		Unity.Entities.DynamicBuffer`1<ProjectM.PylonstationCastleClaimBuffer> buffer = .GetBuffer<ProjectM.PylonstationCastleClaimBuffer>()

		System.Int32 length = .Length

		if (length <= 0)
            goto INSN_180CE6431
        endif

		ProjectM.PylonstationCastleClaimBuffer item = .Item
		ProjectM.GameDataSystem _GameDataSystem2 = this._GameDataSystem
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.CastleClaimData> CastleClaimHashLookupMap = _GameDataSystem2.<CastleClaimHashLookupMap>k__BackingField
		ProjectM.PrefabGUID local104 = item.CastleClaimGuid

		System.Boolean boolean13 = .TryGetValue(local104, local6) //(TKey key, TValue& item)

		if (boolean13 == False)
            goto INSN_180CE6730
        endif

		if (local6 != constant138)
            goto INSN_180CE6730
        endif

		Unity.Entities.EntityManager entityManager13 = base.EntityManager

		Unity.Entities.DynamicBuffer`1<ProjectM.CastleClaimRequirementBuffer> buffer2 = .GetBuffer<ProjectM.CastleClaimRequirementBuffer>()

		Unity.Collections.NativeArray`1<T> nativeArray2 = .ToNativeArray()

		if (constant138 <= 0)
            goto INSN_180CE6178
        endif
		ProjectM.GameDataSystem _GameDataSystem3 = this._GameDataSystem

		ProjectM.ManagedDataRegistry managedDataRegistry = _GameDataSystem3.ManagedDataRegistry

		System.Boolean boolean14 = .TryGet<ProjectM.ManagedItemData>()

		if (boolean14 == False)
            goto INSN_180CE6160
        endif

		Unity.Entities.EntityManager entityManager14 = base.EntityManager

		System.Boolean boolean15 = ProjectM.InventoryUtilities.HasItemInInventory()

		if (boolean15 == False)
            goto INSN_180CE640D
        endif

		INSN_180CE6160:
		local7 += 1

		INSN_180CE6178:

		System.Int32 length2 = .Length

		if (length2 <= 0)
            goto INSN_180CE6258
        endif

		Unity.Entities.EntityManager entityManager15 = base.EntityManager

		T item2 = .Item
		  = .

		.RemoveAllies()
		local7 += 1

		System.Int32 length3 = .Length

		INSN_180CE6258:

		.AddAllies(local6, local6, local6) //(EntityCommandBufferSafe commandBuffer, Team teamA, Team teamB)

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities
		ulong local128 = 0

		.ScheduleTimeInitialize(this, local47) //(PylonstationSystem componentSystem, <>c__DisplayClass8_1& displayClass)

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>ClaimPylonJob_entityQuery = this.<>ClaimPylonJob_entityQuery
		ulong local132 = 0

		System.Boolean jobCompilerEnabled = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		if (jobCompilerEnabled == False)
            goto INSN_180CE6380
        endif
		 += 8

		INSN_180CE6380:
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.PylonstationSystem/ProjectM.<>c__DisplayClass_ClaimPylonJob.s_RunWithoutJobSystemDelegateFieldNoBurst
		Unity.Profiling.ProfilerMarker <>ClaimPylonJob_profilerMarker = this.<>ClaimPylonJob_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.PylonstationSystem/ProjectM.<>c__DisplayClass_ClaimPylonJob>(local128, <>ClaimPylonJob_entityQuery, s_RunWithoutJobSystemDelegateFieldNoBurst) //(T& jobData, EntityQuery query, JobChunkRunWithoutJobSystemDelegate functionPointer)
		local7 += 1
		ulong local138 = 0

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local128) //(IntPtr markerPtr)

		if (constant188 != 0)
            goto INSN_180CE768F
        endif

		INSN_180CE640D:

		if ( != 0)
            goto INSN_180CE6178
        endif

		if ( != 0)
            goto INSN_180CE6178
        endif

		INSN_180CE6431:
		local7 += 1

		if (local7 == 0)
            goto INSN_180CE645C
        endif
		System.Int32 -1 = 4294967295

		INSN_180CE645C:

		[instruction error - managed method being called is null]

		if ( != 0)
            goto INSN_180CE64FE
        endif

		if ( != 0)
            goto INSN_180CE64FE
        endif

		if (constant187 <= 0)
            goto INSN_180CE64FE
        endif

		Unity.Entities.EntityManager entityManager16 = .EntityManager

		ProjectM.InventoryUtilitiesServer.RemoveItemGetRemainder()

		if (constant187 != 0)
            goto INSN_180CE64A0
        endif

		INSN_180CE64FE:

		Unity.Entities.Entity networkedSequencePrefab = entityManager16.NetworkedSequencePrefab

		Unity.Entities.Entity entity = .Instantiate(networkedSequencePrefab) //(Entity e)
		ulong local153 = 0

		[instruction error - managed method being called is null]
		  = local153.

		.AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		[instruction error - managed method being called is null]

		Unity.Entities.EntityManager entityManager17 = .EntityManager

		Unity.Transforms.Translation componentData2 = .GetComponentData<Unity.Transforms.Translation>()
		  = componentData2.

		.AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		[instruction error - managed method being called is null]

		Unity.Entities.EntityManager entityManager18 = .EntityManager

		Unity.Transforms.Rotation componentData3 = .GetComponentData<Unity.Transforms.Rotation>()

		.AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		[instruction error - managed method being called is null]
		local7 += 1

		INSN_180CE6730:
		entity += 1

		System.Int32 length4 = .Length
		local7 += 1

		INSN_180CE675C:

		System.Int32 length5 = .get_Length()



	Generated Pseudocode:

	Declaring Type: ProjectM.PylonstationSystem
	System.Single GetPercentageFromRange(Unity.Collections.FixedList64`1<ProjectM.CastlePenaltyRange/StructData> penalties, System.Int32 currentAmount)
		ulong local3 = 0

		if (local3 < constant5)

		    ProjectM.CastlePenaltyRange/StructData item = penalties.Item

		    ProjectM.CastlePenaltyRange/StructData item2 = penalties.Item

		    ProjectM.CastlePenaltyRange/StructData item3 = penalties.Item

		    if (currentAmount > item3)
		        local3 += 1
		    endif
            
		    return item
		endif
        
		ulong local7 = 0
		return local7



	Generated Pseudocode:

	Declaring Type: ProjectM.PylonstationSystem
	System.Void HandleEvent(ProjectM.Network.UpgradePylonEvent upgradeEvent, ProjectM.Network.FromCharacter fromCharacter, Unity.Collections.NativeHashMap`2<ProjectM.Network.NetworkId,Unity.Entities.Entity> networkIdToEntityMap, EntityCommandBufferSafe commandBuffer)
		ulong local5 = 0

		System.Boolean boolean = networkIdToEntityMap.TryGetValue()

		if (boolean != False)

		    Unity.Entities.EntityManager entityManager = base.EntityManager

		    System.Boolean boolean2 = .HasComponent<ProjectM.Pylonstation>(local5) //(Entity entity)
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.PylonstationSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.PylonstationSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		System.Int64 local2 = 1
		Unity.Entities.EntityQueryDesc[] local3 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local3[0] = entityQueryDesc
		System.Int64 local6 = 2
		Unity.Entities.ComponentType[] local7 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.UserOwner>()
		local7[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.CastleBuilding.CastleHeartConnection>()
		local7[1] = componentType2
		entityQueryDesc.All = local7

		[instruction error - managed method being called is null]
		this.<>ClaimPylonJob_entityQuery = constant39
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local13 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local13, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.PylonstationSystem/ProjectM.<>c__DisplayClass_ClaimPylonJob.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.PylonstationSystem/ProjectM.<>c__DisplayClass_ClaimPylonJob.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate2 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.PylonstationSystem/ProjectM.<>c__DisplayClass_ClaimPylonJob.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate2
		ulong local17 = 0
		ulong local18 = 0
		ulong local19 = 0
		System.Int32 constant49 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("ClaimPylonJob", {'constant49' (constant value of type System.UInt16)}, local17, local19) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>ClaimPylonJob_profilerMarker = intPtr
		System.Int64 local21 = 1
		Unity.Entities.EntityQueryDesc[] local22 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc2 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc2..ctor()
		local22[0] = entityQueryDesc2
		System.Int64 local25 = 2
		Unity.Entities.ComponentType[] local26 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.UpgradePylonEvent>()
		local26[0] = componentType3

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.FromCharacter>()
		local26[1] = componentType4
		entityQueryDesc2.All = local26

		[instruction error - managed method being called is null]
		ulong local30 = 0
		ulong local31 = 0
		System.Int32 constant69 = 1
		this.<>UpgradePylonJob_entityQuery = constant68
		this._EventQuery = constant70

		System.IntPtr intPtr2 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("UpgradePylonJob", {'constant69' (constant value of type System.UInt16)}, local30, local31) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>UpgradePylonJob_profilerMarker = intPtr2
		System.Int64 local33 = 1
		Unity.Entities.EntityQueryDesc[] local34 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc3 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc3..ctor()
		local34[0] = entityQueryDesc3
		System.Int64 local37 = 2
		Unity.Entities.ComponentType[] local38 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType5 = Unity.Entities.ComponentType.ReadOnly<ProjectM.CastleBuilding.CastleHeart>()
		local38[0] = componentType5

		Unity.Entities.ComponentType componentType6 = Unity.Entities.ComponentType.ReadOnly<ProjectM.UserOwner>()
		local38[1] = componentType6
		entityQueryDesc3.All = local38

		[instruction error - managed method being called is null]
		this.<>UpdateUserBuildingsMap_entityQuery = constant90
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate3 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local44 = 0

		jobChunkRunWithoutJobSystemDelegate3..ctor(local44, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.PylonstationSystem/ProjectM.<>c__DisplayClass_UpdateUserBuildingsMap.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate3
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst2 = ProjectM.PylonstationSystem/ProjectM.<>c__DisplayClass_UpdateUserBuildingsMap.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate4 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst2) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.PylonstationSystem/ProjectM.<>c__DisplayClass_UpdateUserBuildingsMap.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate4
		ulong local48 = 0
		ulong local49 = 0
		System.Int32 constant100 = 1

		System.IntPtr intPtr3 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("UpdateUserBuildingsMap", {'constant100' (constant value of type System.UInt16)}, local48, local49) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>UpdateUserBuildingsMap_profilerMarker = intPtr3
		System.Int64 local51 = 1
		Unity.Entities.EntityQueryDesc[] local52 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc4 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc4..ctor()
		local52[0] = entityQueryDesc4
		System.Int64 local55 = 1
		Unity.Entities.ComponentType[] local56 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType7 = Unity.Entities.ComponentType.ReadWrite<ProjectM.Network.UserHeartCount>()
		local56[0] = componentType7
		entityQueryDesc4.All = local56

		[instruction error - managed method being called is null]
		this.<>UpdateUserHeartCount_entityQuery = constant116
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate5 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local61 = 0

		jobChunkRunWithoutJobSystemDelegate5..ctor(local61, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.PylonstationSystem/ProjectM.<>c__DisplayClass_UpdateUserHeartCount.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate5
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst3 = ProjectM.PylonstationSystem/ProjectM.<>c__DisplayClass_UpdateUserHeartCount.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate6 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst3) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.PylonstationSystem/ProjectM.<>c__DisplayClass_UpdateUserHeartCount.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate6
		ulong local65 = 0
		ulong local66 = 0
		System.Int32 constant126 = 1

		System.IntPtr intPtr4 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("UpdateUserHeartCount", {'constant126' (constant value of type System.UInt16)}, local65, local66) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>UpdateUserHeartCount_profilerMarker = intPtr4
		System.Int64 local68 = 1
		Unity.Entities.EntityQueryDesc[] local69 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc5 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc5..ctor()
		local69[0] = entityQueryDesc5
		System.Int64 local72 = 2
		Unity.Entities.ComponentType[] local73 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType8 = Unity.Entities.ComponentType.ReadWrite<ProjectM.Pylonstation>()
		local73[0] = componentType8

		Unity.Entities.ComponentType componentType9 = Unity.Entities.ComponentType.ReadOnly<ProjectM.UserOwner>()
		local73[1] = componentType9
		entityQueryDesc5.All = local73

		[instruction error - managed method being called is null]
		ulong local77 = 0
		ulong local78 = 0
		System.Int32 constant146 = 1
		this.<>UpdatePylons_entityQuery = constant145

		System.IntPtr intPtr5 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("UpdatePylons", {'constant146' (constant value of type System.UInt16)}, local77, local78) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>UpdatePylons_profilerMarker = intPtr5
		System.Int64 local80 = 1
		Unity.Entities.ComponentType[] local81 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType10 = Unity.Entities.ComponentType.ReadOnly<ProjectM.ServerTime>()
		local81[0] = componentType10

		[instruction error - managed method being called is null]
		this._SingletonEntityQuery_ServerTime_12 = constant155
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.PylonstationSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForClaimPylonJob_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.UserOwner>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.CastleBuilding.CastleHeartConnection>()
		local4[1] = componentType2
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant28
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.PylonstationSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForUpgradePylonJob_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.UpgradePylonEvent>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.FromCharacter>()
		local4[1] = componentType2
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant28
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.PylonstationSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForUpdateUserBuildingsMap_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.CastleBuilding.CastleHeart>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.UserOwner>()
		local4[1] = componentType2
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant28
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.PylonstationSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForUpdateUserHeartCount_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.Network.UserHeartCount>()
		local4[0] = componentType
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant25
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.PylonstationSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForUpdatePylons_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.Pylonstation>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.UserOwner>()
		local4[1] = componentType2
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant28
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.PylonstationSystem
	static System.Void Initialize$<>c__DisplayClass_ClaimPylonJob_RunWithoutJobSystem_00000C5D$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.PylonstationSystem
	static System.Void Initialize$<>c__DisplayClass_UpdateUserBuildingsMap_RunWithoutJobSystem_00000C6F$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.PylonstationSystem
	static System.Void Initialize$<>c__DisplayClass_UpdateUserHeartCount_RunWithoutJobSystem_00000C78$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return


