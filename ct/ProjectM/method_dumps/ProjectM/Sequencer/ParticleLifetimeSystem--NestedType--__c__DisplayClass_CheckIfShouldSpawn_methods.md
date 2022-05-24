Type: <>c__DisplayClass_CheckIfShouldSpawn


	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.ParticleLifetimeSystem/ProjectM.Sequencer.<>c__DisplayClass_CheckIfShouldSpawn
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, Unity.Transforms.Translation& translation)
		  = translation.
		  = this.
		  = this.

		if (this.hasValidPosition != False)
		endif
        

		.Add()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.ParticleLifetimeSystem/ProjectM.Sequencer.<>c__DisplayClass_CheckIfShouldSpawn
	System.Void ReadFromDisplayClass(ProjectM.Sequencer.ParticleLifetimeSystem/<>c__DisplayClass15_0& displayClass)
		  = displayClass.
		Unity.Collections.NativeList`1<ProjectM.Sequencer.ParticleLifetimeSystem/ParticleToSpawn> particlesToSpawn = displayClass.particlesToSpawn
		this. = 
		System.Boolean hasValidPosition = displayClass.hasValidPosition
		this.particlesToSpawn = particlesToSpawn
		this.hasValidPosition = hasValidPosition
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.ParticleLifetimeSystem/ProjectM.Sequencer.<>c__DisplayClass_CheckIfShouldSpawn
	System.Void WriteToDisplayClass(ProjectM.Sequencer.ParticleLifetimeSystem/<>c__DisplayClass15_0& displayClass)
		  = this.
		Unity.Collections.NativeList`1<ProjectM.Sequencer.ParticleLifetimeSystem/ParticleToSpawn> particlesToSpawn = this.particlesToSpawn
		displayClass. = 
		System.Boolean hasValidPosition = this.hasValidPosition
		displayClass.particlesToSpawn = particlesToSpawn
		displayClass.hasValidPosition = hasValidPosition
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.ParticleLifetimeSystem/ProjectM.Sequencer.<>c__DisplayClass_CheckIfShouldSpawn
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0
		firstEntityIndex = chunkIndex

		ProjectM.Sequencer.ParticleLifetimeSystem/ProjectM.Sequencer.<>c__DisplayClass_CheckIfShouldSpawn/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local4

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.ParticleLifetimeSystem/ProjectM.Sequencer.<>c__DisplayClass_CheckIfShouldSpawn
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Sequencer.ParticleLifetimeSystem/ProjectM.Sequencer.<>c__DisplayClass_CheckIfShouldSpawn/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    Unity.Transforms.Translation translation = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.ParticleLifetimeSystem/ProjectM.Sequencer.<>c__DisplayClass_CheckIfShouldSpawn
	System.Void ScheduleTimeInitialize(ProjectM.Sequencer.ParticleLifetimeSystem componentSystem, ProjectM.Sequencer.ParticleLifetimeSystem/<>c__DisplayClass15_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(ParticleLifetimeSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass15_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.ParticleLifetimeSystem/ProjectM.Sequencer.<>c__DisplayClass_CheckIfShouldSpawn
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Sequencer.ParticleLifetimeSystem/ProjectM.Sequencer.<>c__DisplayClass_CheckIfShouldSpawn/ProjectM.Sequencer.RunWithoutJobSystem_00002273$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.ParticleLifetimeSystem/ProjectM.Sequencer.<>c__DisplayClass_CheckIfShouldSpawn
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Sequencer.ParticleLifetimeSystem/ProjectM.Sequencer.<>c__DisplayClass_CheckIfShouldSpawn <>c__DisplayClass_CheckIfShouldSpawn = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Sequencer.ParticleLifetimeSystem/ProjectM.Sequencer.<>c__DisplayClass_CheckIfShouldSpawn>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Sequencer.ParticleLifetimeSystem/ProjectM.Sequencer.<>c__DisplayClass_CheckIfShouldSpawn>()
		return


