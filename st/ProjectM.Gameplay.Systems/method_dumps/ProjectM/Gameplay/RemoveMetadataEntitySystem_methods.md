Type: RemoveMetadataEntitySystem


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.RemoveMetadataEntitySystem
	System.Void OnCreate()

		Unity.Entities.World world = base.World

		ProjectM.Gameplay.EntityMetadataSystem existingSystem = world.GetExistingSystem<ProjectM.Gameplay.EntityMetadataSystem>()
		this._EntityMetadataSystem = existingSystem
		Unity.Entities.EntityQuery _Query = this._Query

		base.RequireForUpdate(_Query) //(EntityQuery query)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.RemoveMetadataEntitySystem
	System.Void OnUpdate()
		ulong local2 = 0
		ulong local3 = 0
		ProjectM.Gameplay.EntityMetadataSystem _EntityMetadataSystem = this._EntityMetadataSystem
		Unity.Collections.NativeHashMap`2<Unity.Entities.Entity,ProjectM.Gameplay.EntityMetadataSystem/Metadata> _ActiveMetadatas = _EntityMetadataSystem._ActiveMetadatas

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities
		ulong local8 = 0

		[instruction error - managed method being called is null]

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>RemoveMetadataJob_entityQuery = this.<>RemoveMetadataJob_entityQuery
		ulong local12 = 0

		System.Boolean jobCompilerEnabled = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		if (jobCompilerEnabled != False)
		     += 8
		endif
        
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.Gameplay.RemoveMetadataEntitySystem/ProjectM.Gameplay.<>c__DisplayClass_RemoveMetadataJob.s_RunWithoutJobSystemDelegateFieldNoBurst
		Unity.Profiling.ProfilerMarker <>RemoveMetadataJob_profilerMarker = this.<>RemoveMetadataJob_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.Gameplay.RemoveMetadataEntitySystem/ProjectM.Gameplay.<>c__DisplayClass_RemoveMetadataJob>(local8, <>RemoveMetadataJob_entityQuery, s_RunWithoutJobSystemDelegateFieldNoBurst) //(T& jobData, EntityQuery query, JobChunkRunWithoutJobSystemDelegate functionPointer)

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local8) //(IntPtr markerPtr)

		if (constant16 != 0)
            goto INSN_180D087A1
        endif

		[instruction error - managed method being called is null]

		Unity.Entities.EntityManager entityManager = .EntityManager

		.RemoveComponent<ProjectM.Gameplay.EntityMetadata>()
		return
		throw new System.NullReferenceException()

		INSN_180D087A1:



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.RemoveMetadataEntitySystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.RemoveMetadataEntitySystem
	System.Void OnCreateForCompiler()

		base..ctor()
		System.Int64 local2 = 1
		Unity.Entities.EntityQueryDesc[] local3 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local3[0] = entityQueryDesc
		System.Int64 local6 = 2
		Unity.Entities.ComponentType[] local7 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<Unity.Entities.DestroyTag>()
		local7[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Gameplay.EntityMetadata>()
		local7[1] = componentType2
		entityQueryDesc.All = local7
		entityQueryDesc.Options = 2

		[instruction error - managed method being called is null]
		this.<>RemoveMetadataJob_entityQuery = constant29
		this._Query = constant30
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local13 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local13, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.Gameplay.RemoveMetadataEntitySystem/ProjectM.Gameplay.<>c__DisplayClass_RemoveMetadataJob.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.Gameplay.RemoveMetadataEntitySystem/ProjectM.Gameplay.<>c__DisplayClass_RemoveMetadataJob.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate2 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.Gameplay.RemoveMetadataEntitySystem/ProjectM.Gameplay.<>c__DisplayClass_RemoveMetadataJob.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate2
		ulong local17 = 0
		ulong local18 = 0
		System.Int32 constant40 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("RemoveMetadataJob", {'constant40' (constant value of type System.UInt16)}, local17, local18) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>RemoveMetadataJob_profilerMarker = intPtr
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.RemoveMetadataEntitySystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForRemoveMetadataJob_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<Unity.Entities.DestroyTag>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Gameplay.EntityMetadata>()
		local4[1] = componentType2
		entityQueryDesc.All = local4
		entityQueryDesc.Options = 2

		[instruction error - managed method being called is null]
		componentSystem. = constant28
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.RemoveMetadataEntitySystem
	static System.Void Initialize$<>c__DisplayClass_RemoveMetadataJob_RunWithoutJobSystem_00000F8B$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return


