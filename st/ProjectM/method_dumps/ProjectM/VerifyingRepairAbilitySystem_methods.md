Type: VerifyingRepairAbilitySystem


	Generated Pseudocode:

	Declaring Type: ProjectM.VerifyingRepairAbilitySystem
	System.Void OnCreate()
		Unity.Entities.ComponentType[] local1 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.AbilityCastFinishedEvent>()
		local1[0] = componentType

		[instruction error - managed method being called is null]
		this._QueryAbilityCastFinishedEvent = constant14

		Unity.Entities.World world = base.World

		ProjectM.PostUpdateBarrier orCreateSystem = world.GetOrCreateSystem<ProjectM.PostUpdateBarrier>()
		this._HealthChangeBarrier = orCreateSystem

		Unity.Entities.World world2 = base.World

		ProjectM.SpawnBarrier orCreateSystem2 = world2.GetOrCreateSystem<ProjectM.SpawnBarrier>()
		this._SpawnBarrier = orCreateSystem2

		Unity.Entities.World world3 = base.World

		ProjectM.PrefabCollectionSystem orCreateSystem3 = world3.GetOrCreateSystem<ProjectM.PrefabCollectionSystem>()
		this._PrefabCollectionSystem = orCreateSystem3
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.VerifyingRepairAbilitySystem
	System.Void OnUpdate()
		. = 18446744073709551614
		ulong local1 = 0
		ulong local2 = 0
		ProjectM.PostUpdateBarrier _HealthChangeBarrier = this._HealthChangeBarrier

		[instruction error - managed method being called is null]
		ProjectM.SpawnBarrier _SpawnBarrier = this._SpawnBarrier

		[instruction error - managed method being called is null]

		System.Boolean isEmptyIgnoreFilter = .IsEmptyIgnoreFilter

		if (isEmptyIgnoreFilter == False)

		    base.CompleteDependency()
		    System.Int32 3 = 3

		    Unity.Collections.NativeArray`1<ProjectM.AbilityCastFinishedEvent> nativeArray = .ToComponentDataArray<ProjectM.AbilityCastFinishedEvent>()

		    while (local2 < )
		        System.Int32 0 = 0

		        Unity.Entities.EntityManager entityManager = base.EntityManager

		        System.Boolean boolean = .HasComponent<ProjectM.RepairAbility>()

		        if (boolean != False)

		            Unity.Entities.EntityManager entityManager2 = base.EntityManager

		            ProjectM.RepairAbility componentData = .GetComponentData<ProjectM.RepairAbility>()

		            Unity.Entities.EntityManager entityManager3 = base.EntityManager

		            System.Boolean boolean2 = ProjectM.PlaceTileModelSystem.VerifyTileModelNotBeingDissolved()

		            if (boolean2 != False)

		                Unity.Entities.EntityManager entityManager4 = base.EntityManager

		                System.Boolean boolean3 = ProjectM.PlaceTileModelSystem.VerifyEditableTileModel()

		                if (boolean3 != False)

		                    Unity.Entities.EntityManager entityManager5 = base.EntityManager

		                    System.Boolean boolean4 = ProjectM.PlaceTileModelSystem.VerifyCorrectOwnership()

		                    if (boolean4 != False)

		                        Unity.Entities.EntityManager entityManager6 = base.EntityManager

		                        System.Boolean boolean5 = ProjectM.PlaceTileModelSystem.VerifyCanRepair()

		                        if (boolean5 != False)

		                            Unity.Entities.EntityManager entityManager7 = base.EntityManager

		                            System.Boolean boolean6 = ProjectM.PlaceTileModelSystem.VerifyIfNotBeingDismantled()

		                            if (boolean6 != False)

		                                Unity.Entities.EntityManager entityManager8 = base.EntityManager

		                                ProjectM.EditableTileModel componentData2 = .GetComponentData<ProjectM.EditableTileModel>()
		                                ProjectM.PrefabGUID dismantleAbility = componentData2.DismantleAbility
		                                System.Boolean canRepair = componentData2.CanRepair

		                                [instruction error - managed method being called is null]

		                                if (canRepair == False)

		                                    Unity.Entities.EntityManager entityManager9 = base.EntityManager

		                                    .SetComponentData<ProjectM.EditableTileModel>()

		                                    Unity.Entities.EntityManager entityManager10 = base.EntityManager

		                                    ProjectM.BlueprintData componentData3 = .GetComponentData<ProjectM.BlueprintData>()
		                                    ProjectM.SequenceGUID dismantledSequence = componentData3.DismantledSequence

		                                    Unity.Entities.EntityManager entityManager11 = base.EntityManager

		                                    System.Boolean boolean7 = EntityManagerExtensions.TryGetComponentData<ProjectM.Health>()

		                                    if (boolean7 != False)
		                                    endif
                                            
		                                    ulong local58 = 0

		                                    [instruction error - managed method being called is null]

		                                    Unity.Entities.Entity entity = ProjectM.StatChangeEvent.CreateStatChangeEvent()
		                                    ProjectM.PrefabCollectionSystem _PrefabCollectionSystem = this._PrefabCollectionSystem

		                                    Unity.Entities.Entity networkedSequencePrefab = _PrefabCollectionSystem.NetworkedSequencePrefab

		                                    Unity.Entities.Entity entity2 = .Instantiate(networkedSequencePrefab) //(Entity e)
		                                    ulong local67 = 0

		                                    [instruction error - managed method being called is null]
		                                      = local67.

		                                    .AssertEntitySpawnedWithinECB(entity2) //(Entity entity)

		                                    [instruction error - managed method being called is null]

		                                    Unity.Entities.EntityManager entityManager12 = base.EntityManager

		                                    Unity.Transforms.Translation componentData4 = .GetComponentData<Unity.Transforms.Translation>()
		                                      = componentData4.

		                                    .AssertEntitySpawnedWithinECB(entity2) //(Entity entity)

		                                    [instruction error - managed method being called is null]

		                                    Unity.Entities.EntityManager entityManager13 = base.EntityManager

		                                    Unity.Transforms.Rotation componentData5 = .GetComponentData<Unity.Transforms.Rotation>()

		                                    .AssertEntitySpawnedWithinECB(entity2) //(Entity entity)

		                                    [instruction error - managed method being called is null]
		                                endif
                                        
		                                local2 += 1
		                            endwhile
                                    
		                            local2 += 1
		                            throw new System.MissingMethodException()

		                            if (local2 != 0)
                                        goto INSN_184A9586F
                                    endif

		                            if (local2 == 0)
                                        goto INSN_184A9579A
                                    endif
		                            System.Int32 -1 = 4294967295
		                        endif
                                

		                        Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities

		                        base.CompleteDependency()
		                        Unity.Entities.EntityQuery <>OnUpdate_LambdaJob0_entityQuery = this.<>OnUpdate_LambdaJob0_entityQuery
		                        Unity.Profiling.ProfilerMarker <>OnUpdate_LambdaJob0_profilerMarker = this.<>OnUpdate_LambdaJob0_profilerMarker

		                        Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		                        .Execute(this, <>OnUpdate_LambdaJob0_entityQuery) //(ComponentSystemBase componentSystem, EntityQuery query)

		                        Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		                        if (local2 != 0)
                                    goto INSN_184A9587A
                                endif
		                        return
		                        throw new System.NullReferenceException()

		                        INSN_184A9586F:

		                        INSN_184A9587A:



	Generated Pseudocode:

	Declaring Type: ProjectM.VerifyingRepairAbilitySystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.VerifyingRepairAbilitySystem
	System.Void <OnUpdate>b__5_0(Unity.Entities.Entity entity, ProjectM.RepairAbility& repairAbility, ProjectM.EntityOwner& entityOwner)

		Unity.Entities.EntityManager entityManager = base.EntityManager

		System.Boolean boolean = this.HasComponent<ProjectM.AbilityIsCastingState>(entity) //(Entity entity)

		if (boolean != False)
		    ulong local7 = 0

		    Unity.Entities.EntityManager entityManager2 = base.EntityManager

		    ProjectM.AbilityIsCastingState componentData = this.GetComponentData<ProjectM.AbilityIsCastingState>(local7) //(Entity entity)

		    if (componentData <= 2)
                goto INSN_184A95A84
            endif
		endif
        

		Unity.Entities.EntityManager entityManager3 = base.EntityManager

		System.Boolean boolean2 = this.HasComponent<ProjectM.EditableTileModel>()

		if (boolean2 == False)
            goto INSN_184A95A84
        endif
		ulong local13 = 0

		Unity.Entities.EntityManager entityManager4 = base.EntityManager

		ProjectM.EditableTileModel componentData2 = this.GetComponentData<ProjectM.EditableTileModel>(local13) //(Entity entity)

		[instruction error - managed method being called is null]

		if (componentData2 != 0)
            goto INSN_184A95A7C
        endif

		Unity.Entities.EntityManager entityManager5 = base.EntityManager

		this.SetComponentData<ProjectM.EditableTileModel>()
		ulong local22 = 0
		repairAbility.RepairTarget = local22

		Unity.Entities.EntityManager entityManager6 = base.EntityManager

		this.SetComponentData<ProjectM.RepairAbility>()

		INSN_184A95A7C:

		INSN_184A95A84:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.VerifyingRepairAbilitySystem
	System.Void OnCreateForCompiler()

		base..ctor()
		Unity.Entities.EntityQueryDesc[] local2 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local2[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local5 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.RepairAbility>()
		local5[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.EntityOwner>()
		local5[1] = componentType2
		entityQueryDesc.All = local5

		[instruction error - managed method being called is null]
		ulong local9 = 0
		ulong local10 = 0
		System.Int32 constant29 = 1
		this.<>OnUpdate_LambdaJob0_entityQuery = constant28

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob0", {'constant29' (constant value of type System.UInt16)}, local9, local10) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob0_profilerMarker = intPtr
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.VerifyingRepairAbilitySystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.RepairAbility>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.EntityOwner>()
		local4[1] = componentType2
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant28
		return componentSystem
		throw new System.NullReferenceException()


