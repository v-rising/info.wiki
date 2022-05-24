Type: <>c__DisplayClass_RandomizedSpawnChain_SpawnJob


	Generated Pseudocode:

	Declaring Type: ProjectM.RandomizedSpawnChainSpawnSystem/ProjectM.<>c__DisplayClass_RandomizedSpawnChain_SpawnJob
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.RandomizedSpawnChain& randomizedSpawnChain, ProjectM.PrefabGUID& prefabGuid, Unity.Transforms.Translation& translation)
		System.Int64 local6 = TryFind * 0x27D4EB2D
		randomizedSpawnChain.Random = local6

		ProjectM.Terrain.TerrainChunk terrainChunk = ProjectM.Terrain.TerrainChunk.FromPosition()

		System.Boolean boolean = this.TryFind()

		if (boolean != False)
		    randomizedSpawnChain.Settings = local5
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.RandomizedSpawnChainSpawnSystem/ProjectM.<>c__DisplayClass_RandomizedSpawnChain_SpawnJob
	System.Void ReadFromDisplayClass(ProjectM.RandomizedSpawnChainSpawnSystem/<>c__DisplayClass2_0& displayClass)
		this.settingReplacementLookup = constant1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.RandomizedSpawnChainSpawnSystem/ProjectM.<>c__DisplayClass_RandomizedSpawnChain_SpawnJob
	System.Void WriteToDisplayClass(ProjectM.RandomizedSpawnChainSpawnSystem/<>c__DisplayClass2_0& displayClass)
		displayClass.settingReplacementLookup = constant1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.RandomizedSpawnChainSpawnSystem/ProjectM.<>c__DisplayClass_RandomizedSpawnChain_SpawnJob
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.RandomizedSpawnChainSpawnSystem/ProjectM.<>c__DisplayClass_RandomizedSpawnChain_SpawnJob/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<ProjectM.PrefabGUID> runtime_prefabGuid = runtimes.runtime_prefabGuid
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.RandomizedSpawnChainSpawnSystem/ProjectM.<>c__DisplayClass_RandomizedSpawnChain_SpawnJob
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.RandomizedSpawnChainSpawnSystem/ProjectM.<>c__DisplayClass_RandomizedSpawnChain_SpawnJob/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.RandomizedSpawnChain randomizedSpawnChain = .For(local5) //(Int32 i)

		    ProjectM.PrefabGUID prefabGUID = .For(local5) //(Int32 i)

		    Unity.Transforms.Translation translation = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.RandomizedSpawnChainSpawnSystem/ProjectM.<>c__DisplayClass_RandomizedSpawnChain_SpawnJob
	System.Void ScheduleTimeInitialize(ProjectM.RandomizedSpawnChainSpawnSystem componentSystem, ProjectM.RandomizedSpawnChainSpawnSystem/<>c__DisplayClass2_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(RandomizedSpawnChainSpawnSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass2_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.RandomizedSpawnChainSpawnSystem/ProjectM.<>c__DisplayClass_RandomizedSpawnChain_SpawnJob
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.RandomizedSpawnChainSpawnSystem/ProjectM.<>c__DisplayClass_RandomizedSpawnChain_SpawnJob/ProjectM.RunWithoutJobSystem_0000182C$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.RandomizedSpawnChainSpawnSystem/ProjectM.<>c__DisplayClass_RandomizedSpawnChain_SpawnJob
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.RandomizedSpawnChainSpawnSystem/ProjectM.<>c__DisplayClass_RandomizedSpawnChain_SpawnJob <>c__DisplayClass_RandomizedSpawnChain_SpawnJob = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.RandomizedSpawnChainSpawnSystem/ProjectM.<>c__DisplayClass_RandomizedSpawnChain_SpawnJob>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.RandomizedSpawnChainSpawnSystem/ProjectM.<>c__DisplayClass_RandomizedSpawnChain_SpawnJob>()
		return


