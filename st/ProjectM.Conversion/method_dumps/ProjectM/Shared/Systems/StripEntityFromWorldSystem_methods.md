Type: StripEntityFromWorldSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.StripEntityFromWorldSystem
	System.Void OnCreate()

		base.RequireSingletonForUpdate<ProjectM.LoadToTargetWorld>()

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.op_Implicit()
		this._PublicEntityRefType = componentType
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.StripEntityFromWorldSystem
	System.Void OnUpdate()
		ulong local1 = 0

		this.StripEntitiesWithComponent()

		this.StripEmptyEntities(local1, local1) //(Int32& removedReferenceCount, Int32& removedEntityCount)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.StripEntityFromWorldSystem
	System.Void StripEntitiesWithComponent()
		. = 18446744073709551614
		ulong local1 = 0
		ulong local2 = 0

		ProjectM.LoadToTargetWorld singleton = .GetSingleton<ProjectM.LoadToTargetWorld>()

		if (constant11 == 0xFFFFFFFD)
		    ulong local5 = 0
		    System.Int64 local6 = 0x1388
		    System.Int32 3 = 3

		    ..ctor(local6, 3) //(Int32 capacity, Allocator allocator)

		    Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities
		    ulong local9 = 0

		    .ScheduleTimeInitialize(this, local5) //(StripEntityFromWorldSystem componentSystem, <>c__DisplayClass4_0& displayClass)

		    base.CompleteDependency()
		    Unity.Entities.EntityQuery <>StripEntitiesWithComponent_LambdaJob0_entityQuery = this.<>StripEntitiesWithComponent_LambdaJob0_entityQuery
		    ulong local13 = 0

		    System.Boolean jobCompilerEnabled = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		    if (jobCompilerEnabled != False)
		         += 8
		    endif
            
		    Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.Shared.Systems.StripEntityFromWorldSystem/ProjectM.Shared.Systems.<>c__DisplayClass_StripEntitiesWithComponent_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst
		    Unity.Profiling.ProfilerMarker <>StripEntitiesWithComponent_LambdaJob0_profilerMarker = this.<>StripEntitiesWithComponent_LambdaJob0_profilerMarker

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		    Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.Shared.Systems.StripEntityFromWorldSystem/ProjectM.Shared.Systems.<>c__DisplayClass_StripEntitiesWithComponent_LambdaJob0>(local9, <>StripEntitiesWithComponent_LambdaJob0_entityQuery, s_RunWithoutJobSystemDelegateFieldNoBurst) //(T& jobData, EntityQuery query, JobChunkRunWithoutJobSystemDelegate functionPointer)
		    System.Int64 local19 = 1

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local9) //(IntPtr markerPtr)

		    if (constant26 != 0)
                goto INSN_181BE8E4C
            endif

		    if (local19 == 0)
                goto INSN_181BE8C7F
            endif
		    System.UInt32 local21 = local19 - 1

		    INSN_181BE8C7F:

		    [instruction error - managed method being called is null]
		    ulong local23 = 0
		    System.Int32 2 = 2

		    ..ctor(2) //(Allocator label)

		    [instruction error - managed method being called is null]
		    ulong local26 = 0

		    .ScheduleTimeInitialize()

		    .CompleteDependency()
		    ulong local29 = 0

		    System.Boolean jobCompilerEnabled2 = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		    if (jobCompilerEnabled2 == False)
                goto INSN_181BE8D4E
            endif
		     += 8

		    INSN_181BE8D4E:
		    Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst2 = ProjectM.Shared.Systems.StripEntityFromWorldSystem/ProjectM.Shared.Systems.<>c__DisplayClass_StripEntitiesWithComponent_LambdaJob1.s_RunWithoutJobSystemDelegateFieldNoBurst

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		    Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.Shared.Systems.StripEntityFromWorldSystem/ProjectM.Shared.Systems.<>c__DisplayClass_StripEntitiesWithComponent_LambdaJob1>(local26, <>StripEntitiesWithComponent_LambdaJob0_entityQuery, s_RunWithoutJobSystemDelegateFieldNoBurst2) //(T& jobData, EntityQuery query, JobChunkRunWithoutJobSystemDelegate functionPointer)

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local26) //(IntPtr markerPtr)

		    if (constant43 != 0)
                goto INSN_181BE8E57
            endif

		    .WriteToDisplayClass(local5) //(<>c__DisplayClass4_0& displayClass)

		    Unity.Entities.EntityManager entityManager = .EntityManager

		    [instruction error - managed method being called is null]

		    .Dispose()

		    .Dispose()

		    Unity.Entities.EntityManager entityManager2 = .EntityManager

		    .RemoveComponent<ProjectM.Shared.StripEntityFromWorldExcept>(local23) //(EntityQuery entityQuery)
		endif
        
		return

		INSN_181BE8E4C:

		INSN_181BE8E57:



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.StripEntityFromWorldSystem
	System.Void StripEmptyEntities(System.Int32& removedReferenceCount, System.Int32& removedEntityCount)
		. = 18446744073709551614
		ulong local3 = 0
		ulong local4 = 0
		ulong local7 = 0
		ulong local10 = 0
		System.Int32 3 = 3

		..ctor(local10, 3) //(Int32 capacity, Allocator allocator)

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'LinkedEntityGroup' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.op_Implicit(typeFromHandle) //(Type type)

		System.Boolean boolean = .Add(componentType) //(T item)

		System.Type typeFromHandle2 = System.Type.GetTypeFromHandle({'EntityNameCollectionBuffer' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle2) //(Type type)

		System.Boolean boolean2 = .Add(componentType2) //(T item)

		System.Type typeFromHandle3 = System.Type.GetTypeFromHandle({'StaticHierarchyBuffer' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle3) //(Type type)

		System.Boolean boolean3 = .Add(componentType3) //(T item)

		System.Type typeFromHandle4 = System.Type.GetTypeFromHandle({'DoorChildren' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle4) //(Type type)

		System.Boolean boolean4 = .Add(componentType4) //(T item)
		Unity.Entities.ComponentType _PublicEntityRefType = this._PublicEntityRefType

		System.Boolean boolean5 = .Add(_PublicEntityRefType) //(T item)
		ulong local33 = 0
		System.Int32 100 = 100
		System.Int32 3 = 3

		..ctor(100, 3) //(Int32 capacity, Allocator allocator)

		System.Type typeFromHandle5 = System.Type.GetTypeFromHandle({'LinkedEntityGroup' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType5 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle5) //(Type type)

		System.Type typeFromHandle6 = System.Type.GetTypeFromHandle({'StaticHierarchyData' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType6 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle6) //(Type type)

		System.Type typeFromHandle7 = System.Type.GetTypeFromHandle({'StaticHierarchyBuffer' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType7 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle7) //(Type type)

		System.Boolean boolean6 = .Add(componentType5) //(T item)

		System.Boolean boolean7 = .Add(componentType6) //(T item)

		System.Boolean boolean8 = .Add(componentType7) //(T item)
		ulong local49 = 0
		System.Int32 100 = 100
		System.Int32 3 = 3

		..ctor(100, 3) //(Int32 capacity, Allocator allocator)

		System.Type typeFromHandle8 = System.Type.GetTypeFromHandle({'Translation' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType8 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle8) //(Type type)

		System.Boolean boolean9 = .Add(componentType8) //(T item)

		System.Type typeFromHandle9 = System.Type.GetTypeFromHandle({'Rotation' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType9 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle9) //(Type type)

		System.Boolean boolean10 = .Add(componentType9) //(T item)

		System.Type typeFromHandle10 = System.Type.GetTypeFromHandle({'LocalToWorld' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType10 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle10) //(Type type)

		System.Boolean boolean11 = .Add(componentType10) //(T item)

		System.Type typeFromHandle11 = System.Type.GetTypeFromHandle({'NonUniformScale' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType11 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle11) //(Type type)

		System.Boolean boolean12 = .Add(componentType11) //(T item)

		System.Type typeFromHandle12 = System.Type.GetTypeFromHandle({'Parent' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType12 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle12) //(Type type)

		System.Boolean boolean13 = .Add(componentType12) //(T item)

		System.Type typeFromHandle13 = System.Type.GetTypeFromHandle({'Prefab' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType13 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle13) //(Type type)

		System.Boolean boolean14 = .Add(componentType13) //(T item)

		System.Type typeFromHandle14 = System.Type.GetTypeFromHandle({'DestroyData' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType14 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle14) //(Type type)

		System.Boolean boolean15 = .Add(componentType14) //(T item)

		System.Type typeFromHandle15 = System.Type.GetTypeFromHandle({'DestroyState' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType15 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle15) //(Type type)

		System.Boolean boolean16 = .Add(componentType15) //(T item)

		System.Type typeFromHandle16 = System.Type.GetTypeFromHandle({'Static' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType16 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle16) //(Type type)

		System.Boolean boolean17 = .Add(componentType16) //(T item)

		System.Type typeFromHandle17 = System.Type.GetTypeFromHandle({'StaticSceneTag' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType17 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle17) //(Type type)

		System.Boolean boolean18 = .Add(componentType17) //(T item)

		System.Type typeFromHandle18 = System.Type.GetTypeFromHandle({'MakeStaticOnLoad' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType18 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle18) //(Type type)

		System.Boolean boolean19 = .Add(componentType18) //(T item)

		System.Type typeFromHandle19 = System.Type.GetTypeFromHandle({'LocalToParent' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType19 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle19) //(Type type)

		System.Boolean boolean20 = .Add(componentType19) //(T item)

		System.Type typeFromHandle20 = System.Type.GetTypeFromHandle({'PreviousParent' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType20 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle20) //(Type type)

		System.Boolean boolean21 = .Add(componentType20) //(T item)

		System.Type typeFromHandle21 = System.Type.GetTypeFromHandle({'Disabled' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType21 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle21) //(Type type)

		System.Boolean boolean22 = .Add(componentType21) //(T item)

		System.Type typeFromHandle22 = System.Type.GetTypeFromHandle({'Prefab' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType22 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle22) //(Type type)

		System.Boolean boolean23 = .Add(componentType22) //(T item)

		System.Type typeFromHandle23 = System.Type.GetTypeFromHandle({'SceneSection' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType23 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle23) //(Type type)

		System.Boolean boolean24 = .Add(componentType23) //(T item)

		System.Type typeFromHandle24 = System.Type.GetTypeFromHandle({'TerrainChunk' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType24 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle24) //(Type type)

		System.Boolean boolean25 = .Add(componentType24) //(T item)

		System.Type typeFromHandle25 = System.Type.GetTypeFromHandle({'TerrainChunkShared' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType25 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle25) //(Type type)

		System.Boolean boolean26 = .Add(componentType25) //(T item)

		Unity.Collections.HashSetExtensions.UnionWith<Unity.Entities.ComponentType>(local49, local33) //(NativeHashSet`1 container, NativeHashSet`1 other)
		ulong local140 = 0
		System.Int32 3 = 3

		..ctor(3) //(Allocator allocator)

		Unity.Entities.EntityManager entityManager = base.EntityManager

		.GetAllArchetypes(local140) //(NativeList`1 allArchetypes)
		ulong local144 = 0
		System.Int32 3 = 3

		..ctor(3) //(Allocator allocator)

		Unity.Entities.EntityTypeHandle entityTypeHandle = base.GetEntityTypeHandle()
		ulong local147 = 0
		System.Int64 local148 = 0x2710
		System.Int32 3 = 3

		..ctor(local148, 3) //(Int32 capacity, Allocator allocator)
		ulong local149 = 0
		System.Int64 local150 = 1000
		System.Int32 3 = 3

		..ctor(local150, 3) //(Int32 capacity, Allocator allocator)
		ulong local151 = 0
		System.Int64 local152 = 0x2710
		System.Int32 3 = 3

		..ctor(local152, 3) //(Int32 capacity, Allocator allocator)

		Unity.Entities.EntityManager entityManager2 = base.EntityManager

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities

		.ScheduleTimeInitialize(this, local140) //(StripEntityFromWorldSystem componentSystem, <>c__DisplayClass7_0& displayClass)

		base.CompleteDependency()
		ulong local161 = 0

		System.Boolean jobCompilerEnabled = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		if (jobCompilerEnabled != False)
		     += 8
		endif
        
		Unity.Entities.InternalCompilerInterface/JobRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.Shared.Systems.StripEntityFromWorldSystem/ProjectM.Shared.Systems.<>c__DisplayClass_StripEmptyEntities_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst
		Unity.Profiling.ProfilerMarker <>StripEmptyEntities_LambdaJob0_profilerMarker = this.<>StripEmptyEntities_LambdaJob0_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunIJob<ProjectM.Shared.Systems.StripEntityFromWorldSystem/ProjectM.Shared.Systems.<>c__DisplayClass_StripEmptyEntities_LambdaJob0>()
		System.Int64 local167 = 1
		ulong local168 = 0

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		if (local33 != 0)
            goto INSN_181BE89F3
        endif

		if (local167 == 0)
            goto INSN_181BE8710
        endif
		System.UInt32 local170 = local167 - 1

		INSN_181BE8710:

		.WriteToDisplayClass(local140) //(<>c__DisplayClass7_0& displayClass)

		Unity.Entities.World world = .World

		Unity.Collections.NativeList`1<ProjectM.SLSEntityRemapping/EntityReference> nativeList = ProjectM.SLSEntityRemapping.FindEntityReferences()

		.ProcessAndRemoveEntityReferences()

		Unity.Entities.EntityManager entityManager3 = .EntityManager

		.DestroyEntity(local3) //(NativeArray`1 entities)
		throw new System.MissingMethodException()

		[instruction error - managed method being called is null]
		ulong local186 = 0

		.ScheduleTimeInitialize()

		.CompleteDependency()
		ulong local189 = 0

		System.Boolean jobCompilerEnabled2 = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		if (jobCompilerEnabled2 == False)
            goto INSN_181BE88A8
        endif
		 += 8

		INSN_181BE88A8:
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst2 = ProjectM.Shared.Systems.StripEntityFromWorldSystem/ProjectM.Shared.Systems.<>c__DisplayClass_StripEmptyEntities_LambdaJob1.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.Shared.Systems.StripEntityFromWorldSystem/ProjectM.Shared.Systems.<>c__DisplayClass_StripEmptyEntities_LambdaJob1>(local186, local3, s_RunWithoutJobSystemDelegateFieldNoBurst2) //(T& jobData, EntityQuery query, JobChunkRunWithoutJobSystemDelegate functionPointer)

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local186) //(IntPtr markerPtr)

		if (local33 != 0)
            goto INSN_181BE89FE
        endif

		[instruction error - managed method being called is null]

		.Dispose()

		.Dispose()

		.Dispose()

		.Dispose()

		.Dispose()

		.Dispose()

		.Dispose()

		.Dispose()

		.Dispose()
		return

		INSN_181BE89F3:

		INSN_181BE89FE:



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.StripEntityFromWorldSystem
	System.Void ProcessAndRemoveEntityReferences(Unity.Collections.NativeHashSet`1<Unity.Entities.ComponentType> acceptedComponentRefs, Unity.Collections.NativeHashMap`2<Unity.Entities.Entity,System.Int32> blockingRefCounts, Unity.Collections.NativeHashMap`2<Unity.Entities.Entity,ProjectM.Shared.Systems.StripEntityFromWorldSystem/BlockingChildPointerComponents> blockedByPointersToChilds, Unity.Collections.NativeList`1<ProjectM.SLSEntityRemapping/EntityReference> allEntityReferences, System.Int32& removedReferenceCount, Unity.Collections.NativeArray`1<Unity.Entities.Entity>& entitiesToDestroy)
		. = 18446744073709551614
		ulong local7 = 0
		ulong local8 = 0
		System.Int32 104 = 104
		System.Int32 96 = 96
		Unity.Entities.ComponentType _PublicEntityRefType = this._PublicEntityRefType

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<Unity.Transforms.Parent>()
		System.Int64 local20 = 1000
		System.Int32 3 = 3

		..ctor(local20, 3) //(Int32 capacity, Allocator allocator)
		ulong local21 = 0
		System.Int32 3 = 3

		..ctor(3) //(Allocator allocator)

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities
		System.Int32 104 = 104

		.ScheduleTimeInitialize()

		base.CompleteDependency()
		ulong local27 = 0

		System.Boolean jobCompilerEnabled = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		if (jobCompilerEnabled != False)
		     += 8
		endif
        
		Unity.Entities.InternalCompilerInterface/JobRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.Shared.Systems.StripEntityFromWorldSystem/ProjectM.Shared.Systems.<>c__DisplayClass_BuildRefCountMap.s_RunWithoutJobSystemDelegateFieldNoBurst
		Unity.Profiling.ProfilerMarker <>BuildRefCountMap_profilerMarker = this.<>BuildRefCountMap_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunIJob<ProjectM.Shared.Systems.StripEntityFromWorldSystem/ProjectM.Shared.Systems.<>c__DisplayClass_BuildRefCountMap>()
		System.Int64 local33 = 1
		ulong local34 = 0

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		if (constant49 != 0)
            goto INSN_181BE7BF7
        endif

		if (local33 == 0)
            goto INSN_181BE77B9
        endif
		System.UInt32 local36 = local33 - 1

		INSN_181BE77B9:

		.WriteToDisplayClass()
		ulong local38 = 0
		System.Int32 3 = 3

		..ctor(3) //(Allocator allocator)
		ulong local39 = 0
		System.Int32 3 = 3

		..ctor(3) //(Allocator allocator)

		[instruction error - managed method being called is null]
		System.Int32 96 = 96

		.ScheduleTimeInitialize()

		.CompleteDependency()
		ulong local44 = 0

		System.Boolean jobCompilerEnabled2 = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		if (jobCompilerEnabled2 == False)
            goto INSN_181BE7893
        endif
		 += 8

		INSN_181BE7893:
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst2 = ProjectM.Shared.Systems.StripEntityFromWorldSystem/ProjectM.Shared.Systems.<>c__DisplayClass_ProcessAndRemoveEntityReferences_LambdaJob1.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.Shared.Systems.StripEntityFromWorldSystem/ProjectM.Shared.Systems.<>c__DisplayClass_ProcessAndRemoveEntityReferences_LambdaJob1>()
		local36 += 1

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		if (constant72 != 0)
            goto INSN_181BE7C02
        endif

		if (local36 == 0)
            goto INSN_181BE791E
        endif
		System.UInt32 local50 = local36 - 1
		local36 = local50
		if ( == 478) local36 = local50

		INSN_181BE791E:

		.WriteToDisplayClass()
		ulong local52 = 0
		System.Int64 local53 = 1000
		System.Int32 3 = 3

		..ctor(local53, 3) //(Int32 capacity, Allocator allocator)

		[instruction error - managed method being called is null]

		.ScheduleTimeInitialize()

		.CompleteDependency()
		ulong local59 = 0

		System.Boolean jobCompilerEnabled3 = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		if (jobCompilerEnabled3 == False)
            goto INSN_181BE79C4
        endif
		 += 8

		INSN_181BE79C4:
		Unity.Entities.InternalCompilerInterface/JobRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst3 = ProjectM.Shared.Systems.StripEntityFromWorldSystem/ProjectM.Shared.Systems.<>c__DisplayClass_RemoveReferencesJob.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunIJob<ProjectM.Shared.Systems.StripEntityFromWorldSystem/ProjectM.Shared.Systems.<>c__DisplayClass_RemoveReferencesJob>()

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		if (constant90 != 0)
            goto INSN_181BE7C0D
        endif

		.WriteToDisplayClass()

		Unity.Entities.EntityManager entityManager = .EntityManager

		Unity.Collections.NativeArray`1<T> nativeArray = Unity.Collections.NativeList`1.op_Implicit(local38) //(NativeList`1 nativeList)

		.RemoveComponent<ProjectM.StaticHierarchyBuffer>()

		Unity.Entities.EntityManager entityManager2 = .EntityManager

		Unity.Collections.NativeArray`1<T> nativeArray2 = Unity.Collections.NativeList`1.op_Implicit(local38) //(NativeList`1 nativeList)

		.RemoveComponent<ProjectM.StaticHierarchyData>()

		Unity.Entities.EntityManager entityManager3 = .EntityManager

		Unity.Collections.NativeArray`1<T> nativeArray3 = Unity.Collections.NativeList`1.op_Implicit(local38) //(NativeList`1 nativeList)

		.RemoveComponent<Unity.Entities.LinkedEntityGroup>()

		Unity.Collections.NativeArray`1<T> nativeArray4 = .ToNativeArray(local52) //(Allocator allocator)

		.Dispose()

		.Dispose()

		.Dispose()

		.Dispose()

		.Dispose()
		return

		INSN_181BE7BF7:

		INSN_181BE7C02:

		INSN_181BE7C0D:



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.StripEntityFromWorldSystem
	static System.Void UpdatePotentiallyRemovableStatus(Unity.Collections.NativeHashMap`2<Unity.Entities.Entity,ProjectM.Shared.Systems.StripEntityFromWorldSystem/BlockingChildPointerComponents> potentiallyRemovableEntities, Unity.Collections.NativeHashMap`2<Unity.Entities.Entity,System.Int32> refCounts, Unity.Collections.NativeList`1<Unity.Entities.Entity> newRemovableEntities, Unity.Entities.Entity entity, ProjectM.Shared.Systems.StripEntityFromWorldSystem/BlockingChildPointerComponents removedPointerComponentFlag)

		System.Boolean boolean = potentiallyRemovableEntities.TryGetValue()

		if (boolean != False)

		    if (local5 != 0)

		        potentiallyRemovableEntities.set_Item()

		        if (constant12 == 0)

		            System.Boolean boolean2 = refCounts.TryGetValue()

		            if (boolean2 != False)
		            endif
                    

		            newRemovableEntities.Add()
		        endif
                
		        return



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.StripEntityFromWorldSystem
	System.Void .ctor()

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.op_Implicit()
		this._PublicEntityRefType = componentType

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.StripEntityFromWorldSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		System.Int64 local2 = 1
		Unity.Entities.EntityQueryDesc[] local3 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local3[0] = entityQueryDesc
		System.Int64 local6 = 1
		Unity.Entities.ComponentType[] local7 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.RegisterPrefab>()
		local7[0] = componentType
		entityQueryDesc.All = local7
		entityQueryDesc.Options = 27

		[instruction error - managed method being called is null]
		this.<>StripEntitiesWithComponent_LambdaJob0_entityQuery = constant47
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local12 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local12, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.Shared.Systems.StripEntityFromWorldSystem/ProjectM.Shared.Systems.<>c__DisplayClass_StripEntitiesWithComponent_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.Shared.Systems.StripEntityFromWorldSystem/ProjectM.Shared.Systems.<>c__DisplayClass_StripEntitiesWithComponent_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate2 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.Shared.Systems.StripEntityFromWorldSystem/ProjectM.Shared.Systems.<>c__DisplayClass_StripEntitiesWithComponent_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate2
		ulong local16 = 0
		ulong local17 = 0
		ulong local18 = 0
		System.Int32 constant57 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("StripEntitiesWithComponent_LambdaJob0", {'constant57' (constant value of type System.UInt16)}, local16, local18) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>StripEntitiesWithComponent_LambdaJob0_profilerMarker = intPtr
		System.Int64 local20 = 1
		Unity.Entities.EntityQueryDesc[] local21 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc2 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc2..ctor()
		local21[0] = entityQueryDesc2
		System.Int64 local24 = 1
		Unity.Entities.ComponentType[] local25 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Shared.StripEntityFromWorldExcept>()
		local25[0] = componentType2
		entityQueryDesc2.All = local25
		entityQueryDesc2.Options = 27

		[instruction error - managed method being called is null]
		this.<>StripEntitiesWithComponent_LambdaJob1_entityQuery = constant73
		this._Query = constant74
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate3 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local30 = 0

		jobChunkRunWithoutJobSystemDelegate3..ctor(local30, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.Shared.Systems.StripEntityFromWorldSystem/ProjectM.Shared.Systems.<>c__DisplayClass_StripEntitiesWithComponent_LambdaJob1.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate3
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst2 = ProjectM.Shared.Systems.StripEntityFromWorldSystem/ProjectM.Shared.Systems.<>c__DisplayClass_StripEntitiesWithComponent_LambdaJob1.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate4 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst2) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.Shared.Systems.StripEntityFromWorldSystem/ProjectM.Shared.Systems.<>c__DisplayClass_StripEntitiesWithComponent_LambdaJob1.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate4
		ulong local34 = 0
		ulong local35 = 0
		System.Int32 constant84 = 1

		System.IntPtr intPtr2 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("StripEntitiesWithComponent_LambdaJob1", {'constant84' (constant value of type System.UInt16)}, local34, local35) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>StripEntitiesWithComponent_LambdaJob1_profilerMarker = intPtr2
		Unity.Entities.InternalCompilerInterface/JobRunWithoutJobSystemDelegate jobRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobRunWithoutJobSystemDelegate()
		ulong local39 = 0

		jobRunWithoutJobSystemDelegate..ctor(local39, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.Shared.Systems.StripEntityFromWorldSystem/ProjectM.Shared.Systems.<>c__DisplayClass_StripEmptyEntities_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobRunWithoutJobSystemDelegate
		Unity.Entities.InternalCompilerInterface/JobRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst3 = ProjectM.Shared.Systems.StripEntityFromWorldSystem/ProjectM.Shared.Systems.<>c__DisplayClass_StripEmptyEntities_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobRunWithoutJobSystemDelegate jobRunWithoutJobSystemDelegate2 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst3) //(JobRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.Shared.Systems.StripEntityFromWorldSystem/ProjectM.Shared.Systems.<>c__DisplayClass_StripEmptyEntities_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobRunWithoutJobSystemDelegate2
		ulong local43 = 0
		ulong local44 = 0
		System.Int32 constant94 = 1

		System.IntPtr intPtr3 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("StripEmptyEntities_LambdaJob0", {'constant94' (constant value of type System.UInt16)}, local43, local44) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>StripEmptyEntities_LambdaJob0_profilerMarker = intPtr3
		System.Int64 local46 = 1
		Unity.Entities.EntityQueryDesc[] local47 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc3 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc3..ctor()
		local47[0] = entityQueryDesc3
		System.Int64 local50 = 1
		Unity.Entities.ComponentType[] local51 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadWrite<ProjectM.EntityNameCollectionBuffer>()
		local51[0] = componentType3
		entityQueryDesc3.All = local51
		entityQueryDesc3.Options = 27

		[instruction error - managed method being called is null]
		this.<>StripEmptyEntities_LambdaJob1_entityQuery = constant110
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate5 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local56 = 0

		jobChunkRunWithoutJobSystemDelegate5..ctor(local56, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.Shared.Systems.StripEntityFromWorldSystem/ProjectM.Shared.Systems.<>c__DisplayClass_StripEmptyEntities_LambdaJob1.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate5
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst4 = ProjectM.Shared.Systems.StripEntityFromWorldSystem/ProjectM.Shared.Systems.<>c__DisplayClass_StripEmptyEntities_LambdaJob1.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate6 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst4) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.Shared.Systems.StripEntityFromWorldSystem/ProjectM.Shared.Systems.<>c__DisplayClass_StripEmptyEntities_LambdaJob1.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate6
		ulong local60 = 0
		ulong local61 = 0
		System.Int32 constant120 = 1

		System.IntPtr intPtr4 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("StripEmptyEntities_LambdaJob1", {'constant120' (constant value of type System.UInt16)}, local60, local61) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>StripEmptyEntities_LambdaJob1_profilerMarker = intPtr4
		Unity.Entities.InternalCompilerInterface/JobRunWithoutJobSystemDelegate jobRunWithoutJobSystemDelegate3 = new Unity.Entities.InternalCompilerInterface/JobRunWithoutJobSystemDelegate()
		ulong local65 = 0

		jobRunWithoutJobSystemDelegate3..ctor(local65, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.Shared.Systems.StripEntityFromWorldSystem/ProjectM.Shared.Systems.<>c__DisplayClass_BuildRefCountMap.s_RunWithoutJobSystemDelegateFieldNoBurst = jobRunWithoutJobSystemDelegate3
		Unity.Entities.InternalCompilerInterface/JobRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst5 = ProjectM.Shared.Systems.StripEntityFromWorldSystem/ProjectM.Shared.Systems.<>c__DisplayClass_BuildRefCountMap.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobRunWithoutJobSystemDelegate jobRunWithoutJobSystemDelegate4 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst5) //(JobRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.Shared.Systems.StripEntityFromWorldSystem/ProjectM.Shared.Systems.<>c__DisplayClass_BuildRefCountMap.s_RunWithoutJobSystemDelegateFieldNoBurst = jobRunWithoutJobSystemDelegate4
		ulong local69 = 0
		ulong local70 = 0
		System.Int32 constant130 = 1

		System.IntPtr intPtr5 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("BuildRefCountMap", {'constant130' (constant value of type System.UInt16)}, local69, local70) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>BuildRefCountMap_profilerMarker = intPtr5
		System.Int64 local72 = 1
		Unity.Entities.EntityQueryDesc[] local73 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc4 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc4..ctor()
		local73[0] = entityQueryDesc4
		System.Int64 local76 = 1
		Unity.Entities.ComponentType[] local77 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadWrite<Unity.Entities.LinkedEntityGroup>()
		local77[0] = componentType4
		entityQueryDesc4.All = local77
		entityQueryDesc4.Options = 27

		[instruction error - managed method being called is null]
		this.<>ProcessAndRemoveEntityReferences_LambdaJob1_entityQuery = constant146
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate7 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local82 = 0

		jobChunkRunWithoutJobSystemDelegate7..ctor(local82, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.Shared.Systems.StripEntityFromWorldSystem/ProjectM.Shared.Systems.<>c__DisplayClass_ProcessAndRemoveEntityReferences_LambdaJob1.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate7
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst6 = ProjectM.Shared.Systems.StripEntityFromWorldSystem/ProjectM.Shared.Systems.<>c__DisplayClass_ProcessAndRemoveEntityReferences_LambdaJob1.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate8 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst6) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.Shared.Systems.StripEntityFromWorldSystem/ProjectM.Shared.Systems.<>c__DisplayClass_ProcessAndRemoveEntityReferences_LambdaJob1.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate8
		ulong local86 = 0
		ulong local87 = 0
		System.Int32 constant156 = 1

		System.IntPtr intPtr6 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("ProcessAndRemoveEntityReferences_LambdaJob1", {'constant156' (constant value of type System.UInt16)}, local86, local87) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>ProcessAndRemoveEntityReferences_LambdaJob1_profilerMarker = intPtr6
		Unity.Entities.InternalCompilerInterface/JobRunWithoutJobSystemDelegate jobRunWithoutJobSystemDelegate5 = new Unity.Entities.InternalCompilerInterface/JobRunWithoutJobSystemDelegate()
		ulong local91 = 0

		jobRunWithoutJobSystemDelegate5..ctor(local91, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.Shared.Systems.StripEntityFromWorldSystem/ProjectM.Shared.Systems.<>c__DisplayClass_RemoveReferencesJob.s_RunWithoutJobSystemDelegateFieldNoBurst = jobRunWithoutJobSystemDelegate5
		Unity.Entities.InternalCompilerInterface/JobRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst7 = ProjectM.Shared.Systems.StripEntityFromWorldSystem/ProjectM.Shared.Systems.<>c__DisplayClass_RemoveReferencesJob.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobRunWithoutJobSystemDelegate jobRunWithoutJobSystemDelegate6 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst7) //(JobRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.Shared.Systems.StripEntityFromWorldSystem/ProjectM.Shared.Systems.<>c__DisplayClass_RemoveReferencesJob.s_RunWithoutJobSystemDelegateFieldNoBurst = jobRunWithoutJobSystemDelegate6
		ulong local95 = 0
		ulong local96 = 0
		System.Int32 constant166 = 1

		System.IntPtr intPtr7 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("RemoveReferencesJob", {'constant166' (constant value of type System.UInt16)}, local95, local96) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>RemoveReferencesJob_profilerMarker = intPtr7
		System.Int64 local98 = 1
		Unity.Entities.ComponentType[] local99 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType5 = Unity.Entities.ComponentType.ReadOnly<ProjectM.LoadToTargetWorld>()
		local99[0] = componentType5

		[instruction error - managed method being called is null]
		this._SingletonEntityQuery_LoadToTargetWorld_3 = constant174
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.StripEntityFromWorldSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForStripEntitiesWithComponent_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.RegisterPrefab>()
		local4[0] = componentType
		entityQueryDesc.All = local4
		entityQueryDesc.Options = 27

		[instruction error - managed method being called is null]
		componentSystem. = constant25
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.StripEntityFromWorldSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForStripEntitiesWithComponent_LambdaJob1_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Shared.StripEntityFromWorldExcept>()
		local4[0] = componentType
		entityQueryDesc.All = local4
		entityQueryDesc.Options = 27

		[instruction error - managed method being called is null]
		componentSystem. = constant25
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.StripEntityFromWorldSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForStripEmptyEntities_LambdaJob1_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.EntityNameCollectionBuffer>()
		local4[0] = componentType
		entityQueryDesc.All = local4
		entityQueryDesc.Options = 27

		[instruction error - managed method being called is null]
		componentSystem. = constant25
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.StripEntityFromWorldSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForProcessAndRemoveEntityReferences_LambdaJob1_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<Unity.Entities.LinkedEntityGroup>()
		local4[0] = componentType
		entityQueryDesc.All = local4
		entityQueryDesc.Options = 27

		[instruction error - managed method being called is null]
		componentSystem. = constant25
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.StripEntityFromWorldSystem
	static System.Void Initialize$<>c__DisplayClass_StripEntitiesWithComponent_LambdaJob0_RunWithoutJobSystem_00000088$BurstDirectCall()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.StripEntityFromWorldSystem
	static System.Void Initialize$<>c__DisplayClass_StripEntitiesWithComponent_LambdaJob1_RunWithoutJobSystem_00000091$BurstDirectCall()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.StripEntityFromWorldSystem
	static System.Void Initialize$<>c__DisplayClass_StripEmptyEntities_LambdaJob0_RunWithoutJobSystem_00000099$BurstDirectCall()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.StripEntityFromWorldSystem
	static System.Void Initialize$<>c__DisplayClass_StripEmptyEntities_LambdaJob1_RunWithoutJobSystem_000000A0$BurstDirectCall()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.StripEntityFromWorldSystem
	static System.Void Initialize$<>c__DisplayClass_BuildRefCountMap_RunWithoutJobSystem_000000A8$BurstDirectCall()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.StripEntityFromWorldSystem
	static System.Void Initialize$<>c__DisplayClass_ProcessAndRemoveEntityReferences_LambdaJob1_RunWithoutJobSystem_000000AF$BurstDirectCall()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.StripEntityFromWorldSystem
	static System.Void Initialize$<>c__DisplayClass_RemoveReferencesJob_RunWithoutJobSystem_000000B7$BurstDirectCall()
		return


