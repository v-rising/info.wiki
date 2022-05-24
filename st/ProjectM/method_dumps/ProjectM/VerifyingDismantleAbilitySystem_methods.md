Type: VerifyingDismantleAbilitySystem


	Generated Pseudocode:

	Declaring Type: ProjectM.VerifyingDismantleAbilitySystem
	System.Void OnCreate()
		Unity.Entities.ComponentType[] local1 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.AbilityCastFinishedEvent>()
		local1[0] = componentType

		[instruction error - managed method being called is null]
		this._QueryAbilityCastFinishedEvent = constant15

		Unity.Entities.World world = base.World

		ProjectM.CastleBuilding.Placement.GetPlacementResult/SystemData systemData = ProjectM.CastleBuilding.Placement.GetPlacementResult/SystemData.Create()
		this._PlacementSystemData = constant18
		ProjectM.Terrain.TerrainManager _TerrainManager = systemData._TerrainManager
		this._PlacementSystemData = _TerrainManager
		ProjectM.CastleBuilding.ApplyPlacementHistorySystem _ApplyPlacementHistorySystem = systemData._ApplyPlacementHistorySystem
		this._PlacementSystemData = _ApplyPlacementHistorySystem
		  = systemData.
		this._PlacementSystemData = _TerrainManager
		  = systemData.
		this._PlacementSystemData = _ApplyPlacementHistorySystem
		  = systemData.
		this._PlacementSystemData = _TerrainManager
		  = systemData.
		this._PlacementSystemData = _ApplyPlacementHistorySystem

		Unity.Entities.World world2 = base.World

		ProjectM.SpawnBarrier existingSystem = world2.GetExistingSystem<ProjectM.SpawnBarrier>()
		this._SpawnBarrier = existingSystem

		Unity.Entities.World world3 = base.World

		ProjectM.DestroyBarrier existingSystem2 = world3.GetExistingSystem<ProjectM.DestroyBarrier>()
		this._DestroyBarrier = existingSystem2

		Unity.Entities.World world4 = base.World

		ProjectM.GameDataSystem existingSystem3 = world4.GetExistingSystem<ProjectM.GameDataSystem>()
		this._GameDataSystem = existingSystem3

		Unity.Entities.World world5 = base.World

		ProjectM.PrefabCollectionSystem existingSystem4 = world5.GetExistingSystem<ProjectM.PrefabCollectionSystem>()
		this._PrefabCollectionSystem = existingSystem4
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.VerifyingDismantleAbilitySystem
	System.Void OnDestroy()

		.Dispose()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.VerifyingDismantleAbilitySystem
	System.Void OnUpdate()
		System.Int64 local1 = 0x32C0
		ulong local3 = 0
		ulong local4 = 0
		System.Int64 local5 = 0xE40
		ulong local6 = 0
		System.Int64 local7 = 0xD70
		ulong local8 = 0
		System.Int64 local9 = 160
		ulong local10 = 0
		ulong local11 = 0
		ProjectM.GameDataSystem local12 = this._GameDataSystem
		ProjectM.SpawnBarrier local13 = this._SpawnBarrier
		ProjectM.DestroyBarrier local14 = this._DestroyBarrier
		ulong local15 = 0

		[instruction error - managed method being called is null]
		ulong local17 = 0

		[instruction error - managed method being called is null]

		ProjectM.ServerTime local19 = .GetSingleton<ProjectM.ServerTime>()
		ulong local21 = 0

		System.Boolean local22 = .IsEmptyIgnoreFilter

		if (local22 == False)
		    ulong local23 = 0

		    base.CompleteDependency()
		    System.Int32 3 = 3

		    Unity.Collections.NativeArray`1<ProjectM.AbilityCastFinishedEvent> local24 = .ToComponentDataArray<ProjectM.AbilityCastFinishedEvent>()

		    if (local11 < )
		        System.Int32 0 = 0
		        ulong local27 = 0

		        Unity.Entities.EntityManager local28 = base.EntityManager

		        System.Boolean local29 = .HasComponent<ProjectM.DismantleAbility>()

		        if (local29 != False)
		            ulong local30 = 0

		            Unity.Entities.EntityManager local31 = base.EntityManager

		            ProjectM.DismantleAbility local32 = .GetComponentData<ProjectM.DismantleAbility>()
		            ulong local33 = 0

		            Unity.Entities.EntityManager local34 = base.EntityManager
		            ulong local35 = 0

		            System.Boolean local36 = ProjectM.PlaceTileModelSystem.VerifyTileModelNotBeingDissolved()

		            if (local36 != False)
		                ulong local37 = 0

		                Unity.Entities.EntityManager local38 = base.EntityManager
		                ulong local39 = 0

		                System.Boolean local40 = ProjectM.PlaceTileModelSystem.VerifyEditableTileModel()

		                if (local40 != False)
		                    ulong local41 = 0

		                    Unity.Entities.EntityManager local42 = base.EntityManager
		                    ulong local43 = 0

		                    System.Boolean local44 = ProjectM.PlaceTileModelSystem.VerifyCanBuildTileModels()

		                    if (local44 != False)
		                        ulong local45 = 0

		                        Unity.Entities.EntityManager local46 = base.EntityManager
		                        ulong local47 = 0

		                        System.Boolean local48 = ProjectM.PlaceTileModelSystem.VerifyCorrectOwnership()

		                        if (local48 != False)
		                            ulong local49 = 0

		                            Unity.Entities.EntityManager local50 = base.EntityManager
		                            ulong local51 = 0

		                            System.Boolean local52 = ProjectM.PlaceTileModelSystem.VerifyCanDismantle()

		                            if (local52 != False)
		                                ulong local53 = 0

		                                Unity.Entities.EntityManager local54 = base.EntityManager

		                                ProjectM.EditableTileModel local55 = .GetComponentData<ProjectM.EditableTileModel>()
		                                ProjectM.PrefabGUID local57 = local55.DismantleAbility
		                                System.Boolean local58 = local55.CanRepair
		                                ulong local59 = 0

		                                [instruction error - managed method being called is null]

		                                if (local55 == 0)
		                                    ulong local60 = 0

		                                    Unity.Entities.EntityManager local61 = base.EntityManager

		                                    .SetComponentData<ProjectM.EditableTileModel>()
		                                    ulong local63 = 0

		                                    [instruction error - managed method being called is null]
		                                    ulong local64 = 0
		                                    ulong local65 = 0
		                                    ulong local66 = 0
		                                    System.Int32 3 = 3

		                                    ProjectM.CastleBuilding.Placement.GetPlacementResult/Operation local70 = ProjectM.CastleBuilding.Placement.GetPlacementResult/Operation.Create()
		                                    System.Int32 local72 = local70.TileModelPrefab.Version
		                                    Unity.Transforms.Rotation local73 = local70.NewRotation
		                                    System.Boolean local74 = local70.SkipNetworkedChildren

		                                    ProjectM.CastleBuilding.Placement.FullPlacementJobData local76 = .CreateFullJobData()
		                                    System.Int64 local77 = 0xE40
		                                    ulong local78 = 0

		                                    ProjectM.CastleBuilding.Placement.GetPlacementResult/JobData local79 = .CreateGetPlacementJobData()
		                                    System.Int64 local80 = 0xD70
		                                    ulong local81 = 0

		                                    ProjectM.CastleBuilding.Placement.PlacementResult local82 = ProjectM.CastleBuilding.Placement.GetPlacementResult.GetResult()
		                                    System.Boolean local83 = local82.UserTeam.has_value
		                                      = local82.
		                                    Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.CreateTileModelData> local84 = local82.TileModelsToCreate
		                                    Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.MoveTileModelData> local85 = local82.TileModelsToMove
		                                    Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.BlockedTileModelData> local86 = local82.TileModelsToBlock
		                                    Unity.Collections.NativeMultiHashMap`2<System.Int32,ProjectM.CastleBuilding.Placement.TileModelBlockReasonData> local87 = local82.BlockReasonsPerBlockedTileModel
		                                    Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.DestroyTileModelData> local88 = local82.TileModelsToDestroy
		                                    Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.AttachTileModelData> local89 = local82.TileModelsToAttach
		                                    Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.DetachTileModelData> local90 = local82.TileModelsToDetach
		                                    ulong local91 = 0

		                                    Unity.Entities.EntityManager local92 = base.EntityManager

		                                    ProjectM.ControlledBy local93 = .GetComponentData<ProjectM.ControlledBy>()
		                                    ulong local94 = 0

		                                    ..ctor(local93) //(T value)
		                                    ulong local95 = 0

		                                    ProjectM.CastleBuilding.Placement.ApplyPlacementResult/JobData local96 = .CreateApplyPlacementJobData()
		                                    System.Int32 7 = 7
		                                      = local96.
		                                      = local96.
		                                    System.Int32 local97 = local96.GetUserOwner.m_TypeIndex



	Generated Pseudocode:

	Declaring Type: ProjectM.VerifyingDismantleAbilitySystem
	System.Void DropInventoryOnDismantle(Unity.Entities.Entity inventoryOwner)
		. = 18446744073709551614
		ulong local2 = 0
		System.Int32 112 = 112
		ulong local6 = 0
		System.Int32 2 = 2
		System.Int32 3 = 3

		..ctor(2, 3) //(Int32 initialCapacity, Allocator allocator)

		Unity.Entities.EntityManager entityManager = base.EntityManager

		System.Boolean boolean = .HasComponent<ProjectM.InventoryOwner>()

		if (boolean != False)

		    Unity.Entities.EntityManager entityManager2 = base.EntityManager

		    System.Boolean boolean2 = .HasComponent<Unity.Transforms.Translation>()

		    if (boolean2 != False)

		        .Add()
		    endif
            

		    Unity.Entities.EntityManager entityManager3 = base.EntityManager

		    System.Boolean boolean3 = .HasComponent<ProjectM.Refinementstation>()

		    if (boolean3 == False)
                goto INSN_184A9324E
            endif

		    Unity.Entities.EntityManager entityManager4 = base.EntityManager

		    ProjectM.Refinementstation componentData = .GetComponentData<ProjectM.Refinementstation>()
		    Unity.Entities.Entity _Entity = componentData.OutputInventoryEntity._Entity
		    System.Single progress = componentData.Progress
		    ProjectM.SequenceGUID activeSequenceGuid = componentData.ActiveSequenceGuid

		    Unity.Entities.EntityManager entityManager5 = base.EntityManager

		    System.Boolean boolean4 = .HasComponent<ProjectM.InventoryBuffer>()

		    if (boolean4 == False)
                goto INSN_184A931D9
            endif

		    Unity.Entities.EntityManager entityManager6 = base.EntityManager

		    System.Boolean boolean5 = .HasComponent<Unity.Transforms.Translation>()

		    if (boolean5 == False)
                goto INSN_184A931D9
            endif

		    .Add()

		    INSN_184A931D9:

		    Unity.Entities.EntityManager entityManager7 = base.EntityManager

		    System.Boolean boolean6 = .HasComponent<ProjectM.InventoryBuffer>(_Entity) //(Entity entity)

		    if (boolean6 == False)
                goto INSN_184A9324E
            endif

		    Unity.Entities.EntityManager entityManager8 = base.EntityManager

		    System.Boolean boolean7 = .HasComponent<Unity.Transforms.Translation>(_Entity) //(Entity entity)

		    if (boolean7 == False)
                goto INSN_184A9324E
            endif

		    .Add()

		    INSN_184A9324E:

		    System.Int32 length = .Length

		    if (length <= 0)
                goto INSN_184A935B8
            endif
		    System.Int64 local37 = 4
		    System.Object[] local38 = new System.Object[4]

		    if ("DropInventoryOnDismantle" == 0)
                goto INSN_184A932B2
            endif

		    if ("DropInventoryOnDismantle" == 0)
                goto INSN_184A935E6
            endif

		    INSN_184A932B2:
		    local38[0] = "DropInventoryOnDismantle"

		    if (constant78 == 0)
                goto INSN_184A9330D
            endif

		    if (constant78 == 0)
                goto INSN_184A93606
            endif

		    INSN_184A9330D:
		    local38[1] = constant78

		    if (constant86 == 0)
                goto INSN_184A93367
            endif

		    if (constant86 == 0)
                goto INSN_184A93626
            endif

		    INSN_184A93367:
		    local38[2] = constant86

		    System.Int32 length2 = .Length

		    if (length2 == 0)
                goto INSN_184A933C9
            endif

		    if (length2 == 0)
                goto INSN_184A93646
            endif

		    INSN_184A933C9:
		    local38[3] = length2

		    System.String string = System.String.Format("[DEBUG] {0} Called for Entity ({1}:{2}) with Inventory Count: {3}", local38) //(String format, Object[] args)

		    UnityEngine.Debug.Log(string) //(Object message)
		    ProjectM.SpawnBarrier _SpawnBarrier = this._SpawnBarrier

		    [instruction error - managed method being called is null]

		    Unity.Entities.BufferFromEntity`1<ProjectM.InventoryBuffer> bufferFromEntity = .GetBufferFromEntity<ProjectM.InventoryBuffer>()
		      = bufferFromEntity.

		    Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.Translation> componentDataFromEntity = .GetComponentDataFromEntity<Unity.Transforms.Translation>()
		    Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		    ProjectM.PrefabCollectionSystem _PrefabCollectionSystem = this._PrefabCollectionSystem

		    Unity.Entities.Entity deathContainerPrefab = _PrefabCollectionSystem.DeathContainerPrefab
		    ProjectM.GameDataSystem _GameDataSystem = this._GameDataSystem
		    Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.ItemData> ItemHashLookupMap = _GameDataSystem.<ItemHashLookupMap>k__BackingField

		    Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities

		    .ScheduleTimeInitialize(this, local6) //(VerifyingDismantleAbilitySystem componentSystem, <>c__DisplayClass9_0& displayClass)

		    base.CompleteDependency()
		    ulong local66 = 0

		    System.Boolean jobCompilerEnabled = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		    if (jobCompilerEnabled == False)
                goto INSN_184A9354D
            endif
		     += 8

		    INSN_184A9354D:
		    Unity.Entities.InternalCompilerInterface/JobRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.VerifyingDismantleAbilitySystem/ProjectM.<>c__DisplayClass_DropInventoryJob.s_RunWithoutJobSystemDelegateFieldNoBurst
		    Unity.Profiling.ProfilerMarker <>DropInventoryJob_profilerMarker = this.<>DropInventoryJob_profilerMarker

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		    Unity.Entities.InternalCompilerInterface.RunIJob<ProjectM.VerifyingDismantleAbilitySystem/ProjectM.<>c__DisplayClass_DropInventoryJob>()

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		    if (local39 != 0)
                goto INSN_184A93666
            endif

		    .WriteToDisplayClass(local6) //(<>c__DisplayClass9_0& displayClass)

		    INSN_184A935B8:

		    .Dispose()
		    return
		    throw new System.NullReferenceException()

		    INSN_184A935E6:

		    INSN_184A93606:

		    INSN_184A93626:

		    INSN_184A93646:

		    INSN_184A93666:



	Generated Pseudocode:

	Declaring Type: ProjectM.VerifyingDismantleAbilitySystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.VerifyingDismantleAbilitySystem
	System.Void <OnUpdate>b__8_0(Unity.Entities.Entity entity, ProjectM.DismantleAbility& dismantleAbility, ProjectM.EntityOwner& entityOwner)

		Unity.Entities.EntityManager entityManager = base.EntityManager

		System.Boolean boolean = this.HasComponent<ProjectM.AbilityIsCastingState>(entity) //(Entity entity)

		if (boolean != False)
		    ulong local7 = 0

		    Unity.Entities.EntityManager entityManager2 = base.EntityManager

		    ProjectM.AbilityIsCastingState componentData = this.GetComponentData<ProjectM.AbilityIsCastingState>(local7) //(Entity entity)

		    if (componentData <= 2)
                goto INSN_184A94AD4
            endif
		endif
        

		Unity.Entities.EntityManager entityManager3 = base.EntityManager

		System.Boolean boolean2 = this.HasComponent<ProjectM.EditableTileModel>()

		if (boolean2 == False)
            goto INSN_184A94AD4
        endif
		ulong local13 = 0

		Unity.Entities.EntityManager entityManager4 = base.EntityManager

		ProjectM.EditableTileModel componentData2 = this.GetComponentData<ProjectM.EditableTileModel>(local13) //(Entity entity)

		[instruction error - managed method being called is null]

		if (componentData2 != 0)
            goto INSN_184A94ACC
        endif

		Unity.Entities.EntityManager entityManager5 = base.EntityManager

		this.SetComponentData<ProjectM.EditableTileModel>()
		ulong local22 = 0
		dismantleAbility.DismantleTarget = local22

		Unity.Entities.EntityManager entityManager6 = base.EntityManager

		this.SetComponentData<ProjectM.DismantleAbility>()

		INSN_184A94ACC:

		INSN_184A94AD4:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.VerifyingDismantleAbilitySystem
	System.Void OnCreateForCompiler()

		base..ctor()
		System.Int64 local2 = 1
		Unity.Entities.EntityQueryDesc[] local3 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local3[0] = entityQueryDesc
		System.Int64 local6 = 2
		Unity.Entities.ComponentType[] local7 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.DismantleAbility>()
		local7[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.EntityOwner>()
		local7[1] = componentType2
		entityQueryDesc.All = local7

		[instruction error - managed method being called is null]
		ulong local11 = 0
		ulong local12 = 0
		ulong local13 = 0
		System.Int32 constant33 = 1
		this.<>OnUpdate_LambdaJob0_entityQuery = constant32

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob0", {'constant33' (constant value of type System.UInt16)}, local11, local13) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob0_profilerMarker = intPtr
		Unity.Entities.InternalCompilerInterface/JobRunWithoutJobSystemDelegate jobRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobRunWithoutJobSystemDelegate()
		ulong local17 = 0

		jobRunWithoutJobSystemDelegate..ctor(local17, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.VerifyingDismantleAbilitySystem/ProjectM.<>c__DisplayClass_DropInventoryJob.s_RunWithoutJobSystemDelegateFieldNoBurst = jobRunWithoutJobSystemDelegate
		Unity.Entities.InternalCompilerInterface/JobRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.VerifyingDismantleAbilitySystem/ProjectM.<>c__DisplayClass_DropInventoryJob.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobRunWithoutJobSystemDelegate jobRunWithoutJobSystemDelegate2 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst) //(JobRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.VerifyingDismantleAbilitySystem/ProjectM.<>c__DisplayClass_DropInventoryJob.s_RunWithoutJobSystemDelegateFieldNoBurst = jobRunWithoutJobSystemDelegate2
		System.Int32 constant44 = 1
		ulong local21 = 0
		ulong local22 = 0

		System.IntPtr intPtr2 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("DropInventoryJob", {'constant44' (constant value of type System.UInt16)}, local21, local22) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>DropInventoryJob_profilerMarker = intPtr2
		System.Int32 1 = 1
		Unity.Entities.ComponentType[] local24 = new Unity.Entities.ComponentType[0]

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.ServerTime>()
		local24[0] = componentType3

		[instruction error - managed method being called is null]
		this._SingletonEntityQuery_ServerTime_9 = constant52
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.VerifyingDismantleAbilitySystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.DismantleAbility>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.EntityOwner>()
		local4[1] = componentType2
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant28
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.VerifyingDismantleAbilitySystem
	static System.Void Initialize$<>c__DisplayClass_DropInventoryJob_RunWithoutJobSystem_00000972$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return


