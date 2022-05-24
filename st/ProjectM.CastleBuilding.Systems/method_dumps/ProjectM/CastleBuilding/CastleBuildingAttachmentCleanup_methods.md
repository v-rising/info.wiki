Type: CastleBuildingAttachmentCleanup


	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.CastleBuildingAttachmentCleanup
	System.Void OnCreate()

		Unity.Entities.World world = base.World

		ProjectM.SpawnBarrier existingSystem = world.GetExistingSystem<ProjectM.SpawnBarrier>()
		this._SpawnBarrier = existingSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.CastleBuildingAttachmentCleanup
	System.Void OnUpdate()
		. = 18446744073709551614
		System.Int32 88 = 88
		System.Int32 88 = 88
		ulong local3 = 0
		ulong local4 = 0

		Unity.Entities.BufferFromEntity`1<ProjectM.CastleBuilding.CastleBuildingAttachedChildrenBuffer> bufferFromEntity = .GetBufferFromEntity<ProjectM.CastleBuilding.CastleBuildingAttachedChildrenBuffer>()
		  = bufferFromEntity.
		ProjectM.SpawnBarrier _SpawnBarrier = this._SpawnBarrier

		[instruction error - managed method being called is null]

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities
		System.Int32 88 = 88

		.ScheduleTimeInitialize()

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>CleanupCastleBuildingAttachmentsWhenChildDestroyed_entityQuery = this.<>CleanupCastleBuildingAttachmentsWhenChildDestroyed_entityQuery
		ulong local17 = 0

		System.Boolean jobCompilerEnabled = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		if (jobCompilerEnabled != False)
		     += 8
		endif
        
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.CastleBuilding.CastleBuildingAttachmentCleanup/ProjectM.CastleBuilding.<>c__DisplayClass_CleanupCastleBuildingAttachmentsWhenChildDestroyed.s_RunWithoutJobSystemDelegateFieldNoBurst
		Unity.Profiling.ProfilerMarker <>CleanupCastleBuildingAttachmentsWhenChildDestroyed_profilerMarker = this.<>CleanupCastleBuildingAttachmentsWhenChildDestroyed_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.CastleBuilding.CastleBuildingAttachmentCleanup/ProjectM.CastleBuilding.<>c__DisplayClass_CleanupCastleBuildingAttachmentsWhenChildDestroyed>()
		System.Int64 local23 = 1

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		if (constant30 != 0)
            goto INSN_184BDEDFC
        endif

		if (local23 == 0)
            goto INSN_184BDECB6
        endif
		System.UInt32 local25 = local23 - 1

		INSN_184BDECB6:

		[instruction error - managed method being called is null]

		Unity.Entities.BufferFromEntity`1<ProjectM.CastleBuilding.CastleBuildingAttachToParentsBuffer> bufferFromEntity2 = .GetBufferFromEntity<ProjectM.CastleBuilding.CastleBuildingAttachToParentsBuffer>()
		  = bufferFromEntity2.

		[instruction error - managed method being called is null]
		System.Int32 88 = 88

		.ScheduleTimeInitialize()

		.CompleteDependency()
		ulong local34 = 0

		System.Boolean jobCompilerEnabled2 = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		if (jobCompilerEnabled2 == False)
            goto INSN_184BDED67
        endif
		 += 8

		INSN_184BDED67:
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst2 = ProjectM.CastleBuilding.CastleBuildingAttachmentCleanup/ProjectM.CastleBuilding.<>c__DisplayClass_CleanupCastleBuildingAttachmentsWhenParentDestroyed.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.CastleBuilding.CastleBuildingAttachmentCleanup/ProjectM.CastleBuilding.<>c__DisplayClass_CleanupCastleBuildingAttachmentsWhenParentDestroyed>()

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		if (constant50 != 0)
            goto INSN_184BDEE07
        endif

		.WriteToDisplayClass()
		return
		throw new System.NullReferenceException()

		INSN_184BDEDFC:

		INSN_184BDEE07:



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.CastleBuildingAttachmentCleanup
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.CastleBuildingAttachmentCleanup
	System.Void OnCreateForCompiler()

		base..ctor()
		System.Int64 local2 = 1
		Unity.Entities.EntityQueryDesc[] local3 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local3[0] = entityQueryDesc
		System.Int64 local6 = 2
		Unity.Entities.ComponentType[] local7 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.CastleBuilding.CastleBuildingAttachToParentsBuffer>()
		local7[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<Unity.Entities.DestroyTag>()
		local7[1] = componentType2
		entityQueryDesc.All = local7

		[instruction error - managed method being called is null]
		this.<>CleanupCastleBuildingAttachmentsWhenChildDestroyed_entityQuery = constant32
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local13 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local13, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.CastleBuilding.CastleBuildingAttachmentCleanup/ProjectM.CastleBuilding.<>c__DisplayClass_CleanupCastleBuildingAttachmentsWhenChildDestroyed.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.CastleBuilding.CastleBuildingAttachmentCleanup/ProjectM.CastleBuilding.<>c__DisplayClass_CleanupCastleBuildingAttachmentsWhenChildDestroyed.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate2 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.CastleBuilding.CastleBuildingAttachmentCleanup/ProjectM.CastleBuilding.<>c__DisplayClass_CleanupCastleBuildingAttachmentsWhenChildDestroyed.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate2
		ulong local17 = 0
		ulong local18 = 0
		System.Int32 constant42 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("CleanupCastleBuildingAttachmentsWhenChildDestroyed", {'constant42' (constant value of type System.UInt16)}, local17, local18) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>CleanupCastleBuildingAttachmentsWhenChildDestroyed_profilerMarker = intPtr
		System.Int64 local20 = 1
		Unity.Entities.EntityQueryDesc[] local21 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc2 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc2..ctor()
		local21[0] = entityQueryDesc2
		System.Int64 local24 = 2
		Unity.Entities.ComponentType[] local25 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadWrite<ProjectM.CastleBuilding.CastleBuildingAttachedChildrenBuffer>()
		local25[0] = componentType3

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadOnly<Unity.Entities.DestroyTag>()
		local25[1] = componentType4
		entityQueryDesc2.All = local25

		[instruction error - managed method being called is null]
		this.<>CleanupCastleBuildingAttachmentsWhenParentDestroyed_entityQuery = constant64
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate3 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local31 = 0

		jobChunkRunWithoutJobSystemDelegate3..ctor(local31, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.CastleBuilding.CastleBuildingAttachmentCleanup/ProjectM.CastleBuilding.<>c__DisplayClass_CleanupCastleBuildingAttachmentsWhenParentDestroyed.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate3
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst2 = ProjectM.CastleBuilding.CastleBuildingAttachmentCleanup/ProjectM.CastleBuilding.<>c__DisplayClass_CleanupCastleBuildingAttachmentsWhenParentDestroyed.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate4 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst2) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.CastleBuilding.CastleBuildingAttachmentCleanup/ProjectM.CastleBuilding.<>c__DisplayClass_CleanupCastleBuildingAttachmentsWhenParentDestroyed.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate4
		ulong local35 = 0
		ulong local36 = 0
		System.Int32 constant74 = 1

		System.IntPtr intPtr2 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("CleanupCastleBuildingAttachmentsWhenParentDestroyed", {'constant74' (constant value of type System.UInt16)}, local35, local36) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>CleanupCastleBuildingAttachmentsWhenParentDestroyed_profilerMarker = intPtr2
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.CastleBuildingAttachmentCleanup
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForCleanupCastleBuildingAttachmentsWhenChildDestroyed_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.CastleBuilding.CastleBuildingAttachToParentsBuffer>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<Unity.Entities.DestroyTag>()
		local4[1] = componentType2
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant28
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.CastleBuildingAttachmentCleanup
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForCleanupCastleBuildingAttachmentsWhenParentDestroyed_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.CastleBuilding.CastleBuildingAttachedChildrenBuffer>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<Unity.Entities.DestroyTag>()
		local4[1] = componentType2
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant28
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.CastleBuildingAttachmentCleanup
	static System.Void Initialize$<>c__DisplayClass_CleanupCastleBuildingAttachmentsWhenChildDestroyed_RunWithoutJobSystem_00000088$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.CastleBuildingAttachmentCleanup
	static System.Void Initialize$<>c__DisplayClass_CleanupCastleBuildingAttachmentsWhenParentDestroyed_RunWithoutJobSystem_00000091$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return


