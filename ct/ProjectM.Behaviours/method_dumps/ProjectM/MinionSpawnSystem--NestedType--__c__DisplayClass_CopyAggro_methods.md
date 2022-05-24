Type: <>c__DisplayClass_CopyAggro


	Generated Pseudocode:

	Declaring Type: ProjectM.MinionSpawnSystem/ProjectM.<>c__DisplayClass_CopyAggro
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.AggroConsumer& aggroConsumer, ProjectM.EntityOwner& entityOwner, Unity.Transforms.Translation& translation)

		System.Boolean boolean = this.HasComponent()

		if (boolean != False)

		    Unity.Entities.DynamicBuffer`1<T> item = .Item

		    Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		    ProjectM.AggroUtility.CopyAggro()
		    aggroConsumer.PreCombatPosition.z = 0
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.MinionSpawnSystem/ProjectM.<>c__DisplayClass_CopyAggro
	System.Void ReadFromDisplayClass(ProjectM.MinionSpawnSystem/<>c__DisplayClass4_0& displayClass)
		  = displayClass.
		this.getAggroBuffer = constant1
		this. = 
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.MinionSpawnSystem/ProjectM.<>c__DisplayClass_CopyAggro
	System.Void WriteToDisplayClass(ProjectM.MinionSpawnSystem/<>c__DisplayClass4_0& displayClass)
		  = this.
		displayClass.getAggroBuffer = constant1
		displayClass. = 
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.MinionSpawnSystem/ProjectM.<>c__DisplayClass_CopyAggro
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.MinionSpawnSystem/ProjectM.<>c__DisplayClass_CopyAggro/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<ProjectM.EntityOwner> runtime_entityOwner = runtimes.runtime_entityOwner
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.MinionSpawnSystem/ProjectM.<>c__DisplayClass_CopyAggro
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.MinionSpawnSystem/ProjectM.<>c__DisplayClass_CopyAggro/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.AggroConsumer aggroConsumer = .For(local5) //(Int32 i)

		    ProjectM.EntityOwner entityOwner = .For(local5) //(Int32 i)

		    Unity.Transforms.Translation translation = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.MinionSpawnSystem/ProjectM.<>c__DisplayClass_CopyAggro
	System.Void ScheduleTimeInitialize(ProjectM.MinionSpawnSystem componentSystem, ProjectM.MinionSpawnSystem/<>c__DisplayClass4_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(MinionSpawnSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass4_0& displayClass)

		Unity.Entities.BufferFromEntity`1<ProjectM.AggroBuffer> bufferFromEntity = .GetBufferFromEntity<ProjectM.AggroBuffer>()
		  = bufferFromEntity.
		this._BufferFromEntity_AggroBuffer_0 = constant9
		this. = 
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.MinionSpawnSystem/ProjectM.<>c__DisplayClass_CopyAggro
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.MinionSpawnSystem/ProjectM.<>c__DisplayClass_CopyAggro/ProjectM.RunWithoutJobSystem_0000017A$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.MinionSpawnSystem/ProjectM.<>c__DisplayClass_CopyAggro
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.MinionSpawnSystem/ProjectM.<>c__DisplayClass_CopyAggro <>c__DisplayClass_CopyAggro = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.MinionSpawnSystem/ProjectM.<>c__DisplayClass_CopyAggro>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.MinionSpawnSystem/ProjectM.<>c__DisplayClass_CopyAggro>()
		return


