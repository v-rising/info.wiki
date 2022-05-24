Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.SetCurrentMapZoneSystem_Client/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity userEntity, ProjectM.CurrentMapZone& currentMapZone, Unity.Entities.DynamicBuffer`1<ProjectM.UserMapZoneElement>& userZoneDatas, Unity.Transforms.Translation& translation)

		ProjectM.Terrain.TerrainChunk terrainChunk = ProjectM.Terrain.TerrainChunk.FromPosition()

		System.Boolean boolean = this.TryFindZoneForPosition()

		if (boolean != False)

		    System.Boolean boolean2 = ProjectM.WorldZoneCollection.TryGetUserZoneData()

		    if (boolean2 == False)
                goto INSN_181BE8ECF
            endif
		    currentMapZone.ZoneEntity = boolean2

		    Unity.Entities.Entity syncedEntityOrNull = this.GetSyncedEntityOrNull()
		else
		    currentMapZone.ZoneEntity = boolean
		    ulong local14 = 0
		endif
        
		currentMapZone.UserZoneEntity = local14
		currentMapZone.WorldZone = local14
		currentMapZone.TerrainChunk = terrainChunk

		INSN_181BE8ECF:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SetCurrentMapZoneSystem_Client/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.SetCurrentMapZoneSystem_Client/<>c__DisplayClass4_0& displayClass)
		  = displayClass.
		this.worldZones = constant1
		  = displayClass.
		this. = 
		this. = constant1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SetCurrentMapZoneSystem_Client/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.SetCurrentMapZoneSystem_Client/<>c__DisplayClass4_0& displayClass)
		  = this.
		displayClass.worldZones = constant1
		  = this.
		displayClass. = 
		displayClass. = constant1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SetCurrentMapZoneSystem_Client/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.SetCurrentMapZoneSystem_Client/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_DynamicBuffer`1/Runtime<ProjectM.UserMapZoneElement> runtime_userZoneDatas = runtimes.runtime_userZoneDatas
		  = runtimes.
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SetCurrentMapZoneSystem_Client/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.SetCurrentMapZoneSystem_Client/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.CurrentMapZone currentMapZone = .For(local5) //(Int32 i)

		    Unity.Entities.DynamicBuffer`1<T> dynamicBuffer = .For()

		    Unity.Transforms.Translation translation = .For(local5) //(Int32 i)

		    .OriginalLambdaBody()
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SetCurrentMapZoneSystem_Client/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.SetCurrentMapZoneSystem_Client componentSystem, ProjectM.SetCurrentMapZoneSystem_Client/<>c__DisplayClass4_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(SetCurrentMapZoneSystem_Client componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass4_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SetCurrentMapZoneSystem_Client/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.SetCurrentMapZoneSystem_Client/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/ProjectM.RunWithoutJobSystem_00001355$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SetCurrentMapZoneSystem_Client/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.SetCurrentMapZoneSystem_Client/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.SetCurrentMapZoneSystem_Client/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.SetCurrentMapZoneSystem_Client/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return


