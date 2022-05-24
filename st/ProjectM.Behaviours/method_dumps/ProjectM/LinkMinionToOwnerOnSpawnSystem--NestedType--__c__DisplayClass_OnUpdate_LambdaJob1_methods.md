Type: <>c__DisplayClass_OnUpdate_LambdaJob1


	Generated Pseudocode:

	Declaring Type: ProjectM.LinkMinionToOwnerOnSpawnSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.EntityOwner& entityOwner)
		ulong local3 = 0

		System.Boolean boolean = .HasComponent()

		if (boolean != False)

		    Unity.Entities.DynamicBuffer`1<T> item = .Item

		    System.Int32 int32 = .Add(entity) //(T elem)
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.LinkMinionToOwnerOnSpawnSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void ReadFromDisplayClass(ProjectM.LinkMinionToOwnerOnSpawnSystem/<>c__DisplayClass0_0& displayClass)
		Unity.Entities.BufferFromEntity`1<ProjectM.MinionBuffer> getMinionBuffer = displayClass.getMinionBuffer
		  = displayClass.
		this.getMinionBuffer = getMinionBuffer
		this. = 
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.LinkMinionToOwnerOnSpawnSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void WriteToDisplayClass(ProjectM.LinkMinionToOwnerOnSpawnSystem/<>c__DisplayClass0_0& displayClass)
		  = this.
		displayClass.getMinionBuffer = constant1
		displayClass. = 
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.LinkMinionToOwnerOnSpawnSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0

		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_Entity/Runtime runtime = .PrepareToExecuteOnEntitiesIn(chunk) //(ArchetypeChunk& chunk)

		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<T> runtime2 = .PrepareToExecuteOnEntitiesIn(chunk) //(ArchetypeChunk& chunk)
		this._runtimes = runtime

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.LinkMinionToOwnerOnSpawnSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.LinkMinionToOwnerOnSpawnSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.EntityOwner entityOwner = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.LinkMinionToOwnerOnSpawnSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void ScheduleTimeInitialize(ProjectM.LinkMinionToOwnerOnSpawnSystem componentSystem, ProjectM.LinkMinionToOwnerOnSpawnSystem/<>c__DisplayClass0_0& displayClass)

		.ScheduleTimeInitialize(componentSystem, True) //(ComponentSystemBase jobComponentSystem, Boolean isReadOnly)

		.ScheduleTimeInitialize(componentSystem, True) //(ComponentSystemBase jobComponentSystem, Boolean isReadOnly)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass0_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.PrefabGUID> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.PrefabGUID>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_PrefabGUID_0 = constant18
		this._ComponentDataFromEntity_PrefabGUID_0.m_Cache = m_Cache
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.LinkMinionToOwnerOnSpawnSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.LinkMinionToOwnerOnSpawnSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1/ProjectM.RunWithoutJobSystem_000001B9$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.LinkMinionToOwnerOnSpawnSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.LinkMinionToOwnerOnSpawnSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1 <>c__DisplayClass_OnUpdate_LambdaJob1 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.LinkMinionToOwnerOnSpawnSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.LinkMinionToOwnerOnSpawnSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1>()
		return


