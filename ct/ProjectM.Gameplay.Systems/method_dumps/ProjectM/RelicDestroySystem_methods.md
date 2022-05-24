Type: RelicDestroySystem


	Generated Pseudocode:

	Declaring Type: ProjectM.RelicDestroySystem
	System.Void OnCreate()
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.ComponentType[] local2 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.InventoryOwner>()
		local2[0] = componentType
		System.Int32 18 = 18

		Unity.Entities.EntityQueryDesc entityQueryDesc = SystemUtilities.CreateEntityQueryDesc(18, local2) //(EntityQueryOptions options, ComponentType[] componentTypes)

		if (entityQueryDesc != 0)

		    if (entityQueryDesc == 0)
                goto INSN_18248FC45
            endif
		endif
        
		local1[0] = entityQueryDesc

		[instruction error - managed method being called is null]
		Unity.Entities.EntityQuery _Query = this._Query
		this._InventoriesQuery = constant23

		base.RequireForUpdate(_Query) //(EntityQuery query)

		base.RequireSingletonForUpdate<ProjectM.RelicDropped>()
		return
		throw new System.NullReferenceException()

		INSN_18248FC45:



	Generated Pseudocode:

	Declaring Type: ProjectM.RelicDestroySystem
	System.Void OnUpdate()
		ulong local2 = 0
		System.Int32 112 = 112
		ulong local4 = 0

		Unity.Entities.Entity singletonEntity = .GetSingletonEntity()
		System.Int32 3 = 3

		Unity.Collections.NativeArray`1<Unity.Entities.Entity> nativeArray = .ToEntityArray()
		ulong local10 = 0
		System.Int32 3 = 3

		..ctor(3) //(Allocator allocator)
		ulong local11 = 0
		System.Int32 3 = 3

		..ctor(3) //(Allocator allocator)

		Unity.Entities.EntityManager entityManager = base.EntityManager

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities

		.ScheduleTimeInitialize()

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>OnUpdate_LambdaJob0_entityQuery = this.<>OnUpdate_LambdaJob0_entityQuery
		ulong local19 = 0

		System.Boolean jobCompilerEnabled = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		if (jobCompilerEnabled != False)
		     += 8
		endif
        
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.RelicDestroySystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst
		Unity.Profiling.ProfilerMarker <>OnUpdate_LambdaJob0_profilerMarker = this.<>OnUpdate_LambdaJob0_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.RelicDestroySystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		System.Int64 local25 = 1
		ulong local26 = 0

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		if (constant33 != 0)
            goto INSN_182490084
        endif

		if (local25 == 0)
            goto INSN_18248FEC0
        endif
		System.UInt32 local28 = local25 - 1

		INSN_18248FEC0:

		.WriteToDisplayClass()

		System.Int32 length = .Length

		if (local26 >= length)
            goto INSN_18248FFBC
        endif

		Unity.Entities.Entity item = .Item

		Unity.Entities.Entity item2 = .Item

		Unity.Entities.EntityManager entityManager2 = .EntityManager
		System.Int64 local36 = 1

		System.Boolean boolean = ProjectM.InventoryUtilitiesServer.TryRemoveItem(entityManager2, item2, item, local36, local35) //(EntityManager entityManager, Entity target, Entity itemEntity, Int32 stacks, Boolean deleteIfNoStacks)

		Unity.Entities.EntityManager entityManager3 = .EntityManager

		System.Boolean boolean2 = .HasComponent<ProjectM.ItemPickup>(item2) //(Entity entity)

		if (boolean2 == False)
            goto INSN_18248FFB4
        endif

		Unity.Entities.EntityManager entityManager4 = .EntityManager

		System.Boolean isInventoryEmpty = ProjectM.InventoryUtilities.IsInventoryEmpty(entityManager4, item2) //(EntityManager entityManager, Entity inventoryTarget)

		if (isInventoryEmpty == False)
            goto INSN_18248FFB4
        endif

		Unity.Entities.EntityManager entityManager5 = .EntityManager
		ulong local48 = 0

		ProjectM.Shared.DestroyUtility.Destroy(entityManager5, item2, local48) //(EntityManager entityManager, Entity entity, DestroyDebugReason debugReason)

		INSN_18248FFB4:
		local26 += 1

		INSN_18248FFBC:
		local28 += 1

		.Dispose()

		if (constant49 != 0)
            goto INSN_18249008F
        endif

		if (local28 == 0)
            goto INSN_18249000F
        endif
		System.UInt32 local50 = local28 - 1

		if ( != 538)
            goto INSN_18249000F
        endif

		INSN_18249000F:

		.Dispose()

		if (constant55 != 0)
            goto INSN_18249009A
        endif

		if (local28 == 0)
            goto INSN_182490049
        endif
		System.UInt32 local51 = local28 - 1

		if ( != 538)
            goto INSN_182490049
        endif

		INSN_182490049:
		throw new System.MissingMethodException()

		if (constant61 != 0)
            goto INSN_1824900A5
        endif
		return

		INSN_182490084:

		INSN_18249008F:

		INSN_18249009A:

		INSN_1824900A5:



	Generated Pseudocode:

	Declaring Type: ProjectM.RelicDestroySystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.RelicDestroySystem
	System.Void OnCreateForCompiler()

		base..ctor()

		Unity.Entities.EntityQuery entityQuery = ProjectM.RelicDestroySystem.<>GetEntityQuery_ForOnUpdate_LambdaJob0_From()
		this.<>OnUpdate_LambdaJob0_entityQuery = constant10
		this._Query = constant11
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local6 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local6, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.RelicDestroySystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.RelicDestroySystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate2 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.RelicDestroySystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate2
		ulong local10 = 0
		ulong local11 = 0
		System.Int32 constant21 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob0", {'constant21' (constant value of type System.UInt16)}, local10, local11) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob0_profilerMarker = intPtr
		System.Int64 local13 = 1
		Unity.Entities.ComponentType[] local14 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.RelicDropped>()
		local14[0] = componentType

		[instruction error - managed method being called is null]
		this._SingletonEntityQuery_RelicDropped_13 = constant28
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.RelicDestroySystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[4]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.ItemData>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Shared.Relic>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<Unity.Entities.DestroyTag>()
		local4[2] = componentType3

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadOnly<ProjectM.DestroyData>()
		local4[3] = componentType4
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant34
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.RelicDestroySystem
	static System.Void Initialize$<>c__DisplayClass_OnUpdate_LambdaJob0_RunWithoutJobSystem_00000D0E$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return


