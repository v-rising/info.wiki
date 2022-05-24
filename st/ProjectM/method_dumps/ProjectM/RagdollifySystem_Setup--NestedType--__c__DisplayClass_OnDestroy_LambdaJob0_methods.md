Type: <>c__DisplayClass_OnDestroy_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.RagdollifySystem_Setup/ProjectM.<>c__DisplayClass_OnDestroy_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.DynamicBuffer`1<ProjectM.RagdollBoneEntityElement>& boneEntityBuffer)
		ulong local2 = 0

		System.Int32 length = .Length

		if (length > 0)

		    ProjectM.RagdollBoneEntityElement item = .Item

		    ProjectM.RagdollBoneEntityElement item2 = .Item

		    Unity.Physics.PhysicsCollider item3 = this.Item

		    .Dispose()
		    local2 += 1

		    System.Int32 length2 = .Length
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.RagdollifySystem_Setup/ProjectM.<>c__DisplayClass_OnDestroy_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.RagdollifySystem_Setup/ProjectM.<>c__DisplayClass_OnDestroy_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.RagdollifySystem_Setup/ProjectM.<>c__DisplayClass_OnDestroy_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.RagdollifySystem_Setup/ProjectM.<>c__DisplayClass_OnDestroy_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.DynamicBuffer`1<T> dynamicBuffer = .For()
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.RagdollifySystem_Setup/ProjectM.<>c__DisplayClass_OnDestroy_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.RagdollifySystem_Setup componentSystem)

		.ScheduleTimeInitialize(componentSystem) //(RagdollifySystem_Setup componentSystem)

		Unity.Entities.ComponentDataFromEntity`1<Unity.Physics.PhysicsCollider> componentDataFromEntity = .GetComponentDataFromEntity<Unity.Physics.PhysicsCollider>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_PhysicsCollider_0 = constant10
		this. = m_Cache
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.RagdollifySystem_Setup/ProjectM.<>c__DisplayClass_OnDestroy_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.RagdollifySystem_Setup/ProjectM.<>c__DisplayClass_OnDestroy_LambdaJob0/ProjectM.RunWithoutJobSystem_000016D0$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.RagdollifySystem_Setup/ProjectM.<>c__DisplayClass_OnDestroy_LambdaJob0
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.RagdollifySystem_Setup/ProjectM.<>c__DisplayClass_OnDestroy_LambdaJob0 <>c__DisplayClass_OnDestroy_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.RagdollifySystem_Setup/ProjectM.<>c__DisplayClass_OnDestroy_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.RagdollifySystem_Setup/ProjectM.<>c__DisplayClass_OnDestroy_LambdaJob0>()
		return


