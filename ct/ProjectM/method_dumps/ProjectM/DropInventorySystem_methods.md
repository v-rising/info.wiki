Type: DropInventorySystem


	Generated Pseudocode:

	Declaring Type: ProjectM.DropInventorySystem
	System.Void OnCreate()

		Unity.Entities.World world = base.World

		ProjectM.SpawnBarrier existingSystem = world.GetExistingSystem<ProjectM.SpawnBarrier>()
		this._SpawnBarrier = existingSystem

		Unity.Entities.World world2 = base.World

		ProjectM.PrefabCollectionSystem existingSystem2 = world2.GetExistingSystem<ProjectM.PrefabCollectionSystem>()
		this._PrefabCollectionSystem = existingSystem2
		Unity.Entities.ComponentType[] local7 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.DropTable>()
		local7[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<Unity.Entities.DestroyTag>()
		local7[1] = componentType2

		[instruction error - managed method being called is null]
		this._DestroyedDropTableQuery = constant24

		Unity.Entities.World world3 = base.World

		ProjectM.GameDataSystem existingSystem3 = world3.GetExistingSystem<ProjectM.GameDataSystem>()
		this._GameDataSystem = existingSystem3

		Unity.Entities.EntityManager entityManager = base.EntityManager

		SingletonAccessor`1<T> singletonAccessor = SingletonAccessor`1.Create()
		this._ServerGameSettings = constant31
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.DropInventorySystem
	System.Void OnUpdate()
		ulong local5 = 0
		System.Int32 104 = 104
		ulong local11 = 0

		System.Boolean isEmptyIgnoreFilter = .IsEmptyIgnoreFilter

		if (isEmptyIgnoreFilter == False)
		    System.Int32 100 = 100

		    T singleton = .GetSingleton()
		    ulong local17 = 0

		    Unity.Mathematics.Random random = ProjectM.RandomHelper.Create()

		    Unity.Entities.BufferFromEntity`1<ProjectM.ItemDataDropGroupBuffer> bufferFromEntity = .GetBufferFromEntity<ProjectM.ItemDataDropGroupBuffer>()
		      = bufferFromEntity.

		    Unity.Entities.BufferFromEntity`1<ProjectM.DropTableDataBuffer> bufferFromEntity2 = .GetBufferFromEntity<ProjectM.DropTableDataBuffer>()
		      = bufferFromEntity2.
		    ProjectM.SpawnBarrier _SpawnBarrier = this._SpawnBarrier

		    [instruction error - managed method being called is null]
		    ProjectM.GameDataSystem _GameDataSystem = this._GameDataSystem
		    Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.ItemDataDropGroup> ItemGroupHashLookupMap = _GameDataSystem.<ItemGroupHashLookupMap>k__BackingField
		    Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.DropTableData> DropTableDataHashLookupMap = _GameDataSystem.<DropTableDataHashLookupMap>k__BackingField
		    ProjectM.PrefabCollectionSystem _PrefabCollectionSystem = this._PrefabCollectionSystem
		    Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> _PrefabGuidToEntityMap = _PrefabCollectionSystem._PrefabGuidToEntityMap
		    Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.ItemData> ItemHashLookupMap = _GameDataSystem.<ItemHashLookupMap>k__BackingField

		    Unity.Entities.Entity singletonEntity = .GetSingletonEntity()

		    Unity.Entities.BufferFromEntity`1<ProjectM.RelicDropped> bufferFromEntity3 = .GetBufferFromEntity<ProjectM.RelicDropped>()
		      = bufferFromEntity3.

		    Unity.Entities.DynamicBuffer`1<T> item = .Item

		    Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities

		    .ScheduleTimeInitialize()

		    base.CompleteDependency()
		    Unity.Entities.EntityQuery <>CreateDropTableItemsJob_DropOnDestroy_entityQuery = this.<>CreateDropTableItemsJob_DropOnDestroy_entityQuery
		    ulong local48 = 0

		    System.Boolean jobCompilerEnabled = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		    if (jobCompilerEnabled != False)
		         += 8
		    endif
            
		    Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.DropInventorySystem/ProjectM.<>c__DisplayClass_CreateDropTableItemsJob_DropOnDestroy.s_RunWithoutJobSystemDelegateFieldNoBurst
		    Unity.Profiling.ProfilerMarker <>CreateDropTableItemsJob_DropOnDestroy_profilerMarker = this.<>CreateDropTableItemsJob_DropOnDestroy_profilerMarker

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		    Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.DropInventorySystem/ProjectM.<>c__DisplayClass_CreateDropTableItemsJob_DropOnDestroy>()
		    System.Int64 local54 = 1

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		    if (constant63 != 0)
                goto INSN_1824388BC
            endif

		    if (local54 == 0)
                goto INSN_18243860F
            endif
		    System.UInt32 local56 = local54 - 1

		    INSN_18243860F:

		    [instruction error - managed method being called is null]

		    [instruction error - managed method being called is null]

		    .ScheduleTimeInitialize()

		    .CompleteDependency()
		    ulong local63 = 0

		    System.Boolean jobCompilerEnabled2 = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		    if (jobCompilerEnabled2 == False)
                goto INSN_18243868C
            endif
		     += 8

		    INSN_18243868C:
		    Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst2 = ProjectM.DropInventorySystem/ProjectM.<>c__DisplayClass_CreateDropTableItemsJob_DropOnSalvageDestroy.s_RunWithoutJobSystemDelegateFieldNoBurst

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		    Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.DropInventorySystem/ProjectM.<>c__DisplayClass_CreateDropTableItemsJob_DropOnSalvageDestroy>()
		    local56 += 1

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		    if (constant79 != 0)
                goto INSN_1824388C7
            endif

		    if (local56 == 0)
                goto INSN_182438717
            endif
		    System.UInt32 local69 = local56 - 1
		    local56 = local69
		    if ( == 611) local56 = local69

		    INSN_182438717:

		    [instruction error - managed method being called is null]
		endif
        

		System.Boolean isEmptyIgnoreFilter2 = .IsEmptyIgnoreFilter

		if (isEmptyIgnoreFilter2 != False)
            goto INSN_1824388A0
        endif
		ulong local73 = 0
		System.Int32 3 = 3

		..ctor(3) //(Allocator label)

		Unity.Entities.BufferFromEntity`1<ProjectM.InventoryBuffer> bufferFromEntity4 = .GetBufferFromEntity<ProjectM.InventoryBuffer>()
		  = bufferFromEntity4.

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities2 = base.Entities
		System.Int32 104 = 104

		.ScheduleTimeInitialize()

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>CreateDropTableItemsJob_DestroyInventoryOnDestroy_entityQuery = this.<>CreateDropTableItemsJob_DestroyInventoryOnDestroy_entityQuery
		ulong local84 = 0

		System.Boolean jobCompilerEnabled3 = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		if (jobCompilerEnabled3 == False)
            goto INSN_182438801
        endif
		 += 8

		INSN_182438801:
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst3 = ProjectM.DropInventorySystem/ProjectM.<>c__DisplayClass_CreateDropTableItemsJob_DestroyInventoryOnDestroy.s_RunWithoutJobSystemDelegateFieldNoBurst
		Unity.Profiling.ProfilerMarker <>CreateDropTableItemsJob_DestroyInventoryOnDestroy_profilerMarker = this.<>CreateDropTableItemsJob_DestroyInventoryOnDestroy_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.DropInventorySystem/ProjectM.<>c__DisplayClass_CreateDropTableItemsJob_DestroyInventoryOnDestroy>()

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		if (constant103 != 0)
            goto INSN_1824388D2
        endif

		[instruction error - managed method being called is null]

		Unity.Entities.EntityManager entityManager = .EntityManager

		[instruction error - managed method being called is null]

		.Dispose()

		INSN_1824388A0:
		return

		INSN_1824388BC:

		INSN_1824388C7:

		INSN_1824388D2:



	Generated Pseudocode:

	Declaring Type: ProjectM.DropInventorySystem
	static System.Void DropItem(EntityCommandBufferSafe commandBuffer, Unity.Transforms.Translation& translation, ProjectM.PrefabGUID itemHash, System.Int32 amount)
		System.Int32 local4 = itemHash.GuidHash

		if (amount > 0)

		    Unity.Entities.Entity entity = commandBuffer.CreateEntity()
		      = translation.

		    commandBuffer.AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		    [instruction error - managed method being called is null]
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DropInventorySystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DropInventorySystem
	System.Void OnCreateForCompiler()

		base..ctor()

		Unity.Entities.EntityQuery entityQuery = ProjectM.DropInventorySystem.<>GetEntityQuery_ForCreateDropTableItemsJob_DropOnDestroy_From()
		this.<>CreateDropTableItemsJob_DropOnDestroy_entityQuery = constant16
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local6 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local6, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.DropInventorySystem/ProjectM.<>c__DisplayClass_CreateDropTableItemsJob_DropOnDestroy.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.DropInventorySystem/ProjectM.<>c__DisplayClass_CreateDropTableItemsJob_DropOnDestroy.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate2 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.DropInventorySystem/ProjectM.<>c__DisplayClass_CreateDropTableItemsJob_DropOnDestroy.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate2
		ulong local10 = 0
		ulong local11 = 0
		System.Int32 constant26 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("CreateDropTableItemsJob_DropOnDestroy", {'constant26' (constant value of type System.UInt16)}, local10, local11) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>CreateDropTableItemsJob_DropOnDestroy_profilerMarker = intPtr

		Unity.Entities.EntityQuery entityQuery2 = ProjectM.DropInventorySystem.<>GetEntityQuery_ForCreateDropTableItemsJob_DropOnSalvageDestroy_From()
		this.<>CreateDropTableItemsJob_DropOnSalvageDestroy_entityQuery = constant28
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate3 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local17 = 0

		jobChunkRunWithoutJobSystemDelegate3..ctor(local17, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.DropInventorySystem/ProjectM.<>c__DisplayClass_CreateDropTableItemsJob_DropOnSalvageDestroy.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate3
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst2 = ProjectM.DropInventorySystem/ProjectM.<>c__DisplayClass_CreateDropTableItemsJob_DropOnSalvageDestroy.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate4 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst2) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.DropInventorySystem/ProjectM.<>c__DisplayClass_CreateDropTableItemsJob_DropOnSalvageDestroy.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate4
		ulong local21 = 0
		ulong local22 = 0
		System.Int32 constant38 = 1

		System.IntPtr intPtr2 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("CreateDropTableItemsJob_DropOnSalvageDestroy", {'constant38' (constant value of type System.UInt16)}, local21, local22) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>CreateDropTableItemsJob_DropOnSalvageDestroy_profilerMarker = intPtr2
		System.Int64 local24 = 1
		Unity.Entities.EntityQueryDesc[] local25 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local25[0] = entityQueryDesc
		System.Int64 local28 = 3
		Unity.Entities.ComponentType[] local29 = new Unity.Entities.ComponentType[3]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<Unity.Entities.DestroyTag>()
		local29[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.InventoryOwner>()
		local29[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.DestroyData>()
		local29[2] = componentType3
		entityQueryDesc.All = local29

		[instruction error - managed method being called is null]
		this.<>CreateDropTableItemsJob_DestroyInventoryOnDestroy_entityQuery = constant63
		this._DestroyInventoryOnDestroyQuery = constant64
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate5 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local36 = 0

		jobChunkRunWithoutJobSystemDelegate5..ctor(local36, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.DropInventorySystem/ProjectM.<>c__DisplayClass_CreateDropTableItemsJob_DestroyInventoryOnDestroy.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate5
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst3 = ProjectM.DropInventorySystem/ProjectM.<>c__DisplayClass_CreateDropTableItemsJob_DestroyInventoryOnDestroy.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate6 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst3) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.DropInventorySystem/ProjectM.<>c__DisplayClass_CreateDropTableItemsJob_DestroyInventoryOnDestroy.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate6
		ulong local40 = 0
		ulong local41 = 0
		System.Int32 constant74 = 1

		System.IntPtr intPtr3 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("CreateDropTableItemsJob_DestroyInventoryOnDestroy", {'constant74' (constant value of type System.UInt16)}, local40, local41) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>CreateDropTableItemsJob_DestroyInventoryOnDestroy_profilerMarker = intPtr3
		System.Int64 local43 = 1
		Unity.Entities.ComponentType[] local44 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadOnly<ProjectM.RelicDropped>()
		local44[0] = componentType4

		[instruction error - managed method being called is null]
		this._SingletonEntityQuery_RelicDropped_15 = constant82
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.DropInventorySystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForCreateDropTableItemsJob_DropOnDestroy_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[4]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<Unity.Entities.DestroyTag>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.DropTableOnDestroy>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.DropTableBuffer>()
		local4[2] = componentType3

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.Translation>()
		local4[3] = componentType4
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant34
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.DropInventorySystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForCreateDropTableItemsJob_DropOnSalvageDestroy_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[5]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<Unity.Entities.DestroyTag>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.DropTableOnSalvageDestroy>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.WasSalvaged>()
		local4[2] = componentType3

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadOnly<ProjectM.DropTableBuffer>()
		local4[3] = componentType4

		Unity.Entities.ComponentType componentType5 = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.Translation>()
		local4[4] = componentType5
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant37
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.DropInventorySystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForCreateDropTableItemsJob_DestroyInventoryOnDestroy_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[3]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<Unity.Entities.DestroyTag>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.InventoryOwner>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.DestroyData>()
		local4[2] = componentType3
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant31
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.DropInventorySystem
	static System.Void Initialize$<>c__DisplayClass_CreateDropTableItemsJob_DropOnDestroy_RunWithoutJobSystem_00000BBA$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DropInventorySystem
	static System.Void Initialize$<>c__DisplayClass_CreateDropTableItemsJob_DropOnSalvageDestroy_RunWithoutJobSystem_00000BC3$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DropInventorySystem
	static System.Void Initialize$<>c__DisplayClass_CreateDropTableItemsJob_DestroyInventoryOnDestroy_RunWithoutJobSystem_00000BCC$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return


