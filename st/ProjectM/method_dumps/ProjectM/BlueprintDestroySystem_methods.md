Type: BlueprintDestroySystem


	Generated Pseudocode:

	Declaring Type: ProjectM.BlueprintDestroySystem
	System.Void OnCreate()

		if (constant1 == 0)
		endif
        

		Unity.Entities.World world = base.World

		ProjectM.PrefabCollectionSystem orCreateSystem = world.GetOrCreateSystem<ProjectM.PrefabCollectionSystem>()
		this._PrefabCollectionSystem = orCreateSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.BlueprintDestroySystem
	System.Void OnUpdate()
		ulong local2 = 0
		ulong local3 = 0
		ulong local5 = 0
		System.Int32 3 = 3

		..ctor(3) //(Allocator allocator)

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities
		ulong local8 = 0

		.ScheduleTimeInitialize(this, local5) //(BlueprintDestroySystem componentSystem, <>c__DisplayClass2_0& displayClass)

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>BlueprintDismantleSequences_entityQuery = this.<>BlueprintDismantleSequences_entityQuery
		ulong local12 = 0

		System.Boolean jobCompilerEnabled = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		if (jobCompilerEnabled != False)
		     += 8
		endif
        
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.BlueprintDestroySystem/ProjectM.<>c__DisplayClass_BlueprintDismantleSequences.s_RunWithoutJobSystemDelegateFieldNoBurst
		Unity.Profiling.ProfilerMarker <>BlueprintDismantleSequences_profilerMarker = this.<>BlueprintDismantleSequences_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.BlueprintDestroySystem/ProjectM.<>c__DisplayClass_BlueprintDismantleSequences>(local8, <>BlueprintDismantleSequences_entityQuery, s_RunWithoutJobSystemDelegateFieldNoBurst) //(T& jobData, EntityQuery query, JobChunkRunWithoutJobSystemDelegate functionPointer)
		System.Int64 local18 = 1
		ulong local19 = 0

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local8) //(IntPtr markerPtr)

		if (local18 != 0)
            goto INSN_1847BB483
        endif

		if (local18 == 0)
            goto INSN_1847BB0AF
        endif
		System.UInt32 local21 = local18 - 1

		INSN_1847BB0AF:

		[instruction error - managed method being called is null]
		  = local21.

		System.Int32 length = .Length

		if (length <= 0)
            goto INSN_1847BB364
        endif

		Unity.Entities.Entity item = .Item

		Unity.Entities.EntityManager entityManager = .EntityManager

		ProjectM.BlueprintData componentData = .GetComponentData<ProjectM.BlueprintData>()
		ProjectM.SequenceGUID dismantledSequence = componentData.DismantledSequence

		[instruction error - managed method being called is null]
		System.Int32 local30 = dismantledSequence.GuidHash

		System.Boolean boolean = .TryGetValue(local30, local2) //(TKey key, TValue& item)

		if (boolean == False)
            goto INSN_1847BB338
        endif

		Unity.Entities.EntityManager entityManager2 = .EntityManager

		ProjectM.DismantleDestroyData componentData2 = .GetComponentData<ProjectM.DismantleDestroyData>()

		Unity.Entities.EntityManager entityManager3 = .EntityManager

		Unity.Entities.EntityManager entityManager4 = .EntityManager

		Unity.Transforms.Translation componentData3 = .GetComponentData<Unity.Transforms.Translation>()
		  = componentData3.

		Unity.Entities.EntityManager entityManager5 = .EntityManager

		Unity.Transforms.Rotation componentData4 = .GetComponentData<Unity.Transforms.Rotation>()

		ProjectM.SequenceState sequenceState = ProjectM.SequenceUtility.PlaySequence()

		Unity.Entities.EntityManager entityManager6 = .EntityManager

		Unity.Collections.FixedString64 fixedString64 = Unity.Collections.FixedString64.op_Implicit()
		  = fixedString64.
		System.Byte byte0014 = fixedString64.bytes.offset0016.byte0014
		System.Byte byte00142 = fixedString64.bytes.offset0032.byte0014

		ProjectM.SequenceStateExtensions.SetBlackboardInput<Unity.Entities.Entity>()

		Unity.Entities.EntityManager entityManager7 = .EntityManager

		.SetComponentData<ProjectM.DismantleDestroyData>()

		INSN_1847BB338:
		local19 += 1

		System.Int32 length2 = .Length

		INSN_1847BB364:

		.Dispose()

		[instruction error - managed method being called is null]
		ulong local60 = 0

		.ScheduleTimeInitialize()

		.CompleteDependency()

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		.Execute()

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local60) //(IntPtr markerPtr)

		if (local21 != 0)
            goto INSN_1847BB48E
        endif

		.WriteToDisplayClass(local5) //(<>c__DisplayClass2_0& displayClass)
		return
		throw new System.NullReferenceException()

		INSN_1847BB483:

		INSN_1847BB48E:



	Generated Pseudocode:

	Declaring Type: ProjectM.BlueprintDestroySystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.BlueprintDestroySystem
	System.Void OnCreateForCompiler()

		base..ctor()
		System.Int64 local2 = 1
		Unity.Entities.EntityQueryDesc[] local3 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local3[0] = entityQueryDesc
		System.Int64 local6 = 2
		Unity.Entities.ComponentType[] local7 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.BlueprintData>()
		local7[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.DismantleDestroyData>()
		local7[1] = componentType2
		entityQueryDesc.All = local7

		[instruction error - managed method being called is null]
		this.<>BlueprintDismantleSequences_entityQuery = constant30
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local13 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local13, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.BlueprintDestroySystem/ProjectM.<>c__DisplayClass_BlueprintDismantleSequences.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.BlueprintDestroySystem/ProjectM.<>c__DisplayClass_BlueprintDismantleSequences.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate2 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.BlueprintDestroySystem/ProjectM.<>c__DisplayClass_BlueprintDismantleSequences.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate2
		ulong local17 = 0
		ulong local18 = 0
		System.Int32 constant40 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("BlueprintDismantleSequences", {'constant40' (constant value of type System.UInt16)}, local17, local18) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>BlueprintDismantleSequences_profilerMarker = intPtr
		System.Int64 local20 = 1
		Unity.Entities.EntityQueryDesc[] local21 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc2 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc2..ctor()
		local21[0] = entityQueryDesc2
		System.Int64 local24 = 3
		Unity.Entities.ComponentType[] local25 = new Unity.Entities.ComponentType[3]

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<Unity.Entities.DestroyTag>()
		local25[0] = componentType3

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadOnly<ProjectM.BlueprintData>()
		local25[1] = componentType4

		Unity.Entities.ComponentType componentType5 = Unity.Entities.ComponentType.ReadOnly<ProjectM.DismantleDestroyData>()
		local25[2] = componentType5
		entityQueryDesc2.All = local25

		[instruction error - managed method being called is null]
		ulong local30 = 0
		ulong local31 = 0
		System.Int32 constant66 = 1
		this.<>BlueprintDestroySequences_entityQuery = constant65

		System.IntPtr intPtr2 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("BlueprintDestroySequences", {'constant66' (constant value of type System.UInt16)}, local30, local31) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>BlueprintDestroySequences_profilerMarker = intPtr2
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.BlueprintDestroySystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForBlueprintDismantleSequences_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.BlueprintData>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.DismantleDestroyData>()
		local4[1] = componentType2
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant28
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.BlueprintDestroySystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForBlueprintDestroySequences_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[3]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<Unity.Entities.DestroyTag>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.BlueprintData>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.DismantleDestroyData>()
		local4[2] = componentType3
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant31
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.BlueprintDestroySystem
	static System.Void Initialize$<>c__DisplayClass_BlueprintDismantleSequences_RunWithoutJobSystem_00000481$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return


