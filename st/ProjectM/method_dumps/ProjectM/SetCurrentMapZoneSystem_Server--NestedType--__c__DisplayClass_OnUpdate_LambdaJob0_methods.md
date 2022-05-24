Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.SetCurrentMapZoneSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity userEntity, ProjectM.CurrentMapZone& currentMapZone, Unity.Entities.DynamicBuffer`1<ProjectM.UserMapZoneElement>& userZoneDatas, Unity.Transforms.Translation& translation)

		ProjectM.Terrain.TerrainChunk terrainChunk = ProjectM.Terrain.TerrainChunk.FromPosition()

		System.Boolean boolean = this.TryFindZoneForPosition()

		if (boolean != False)

		    System.Boolean boolean2 = ProjectM.WorldZoneCollection.TryGetUserZoneData()

		    if (boolean2 == False)

		        T item = this.Item

		        .Add()
		    else
		        currentMapZone.ZoneEntity = boolean2
		    else
		        currentMapZone.ZoneEntity = boolean
		        ulong local13 = 0
		    endif
            
		    currentMapZone.UserZoneEntity = local13
		    currentMapZone.WorldZone = local13
		    currentMapZone.TerrainChunk = terrainChunk
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SetCurrentMapZoneSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.SetCurrentMapZoneSystem_Server/<>c__DisplayClass5_0& displayClass)
		  = displayClass.
		this.worldZones = constant1
		  = displayClass.
		this. = 
		this. = constant1
		Unity.Collections.NativeList`1<ProjectM.SetCurrentMapZoneSystem_Server/InstantiateWorldZone> toInstantiate = displayClass.toInstantiate
		this.toInstantiate = toInstantiate
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SetCurrentMapZoneSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.SetCurrentMapZoneSystem_Server/<>c__DisplayClass5_0& displayClass)
		  = this.
		displayClass.worldZones = constant1
		  = this.
		displayClass. = 
		displayClass. = constant1
		Unity.Collections.NativeList`1<ProjectM.SetCurrentMapZoneSystem_Server/InstantiateWorldZone> toInstantiate = this.toInstantiate
		displayClass.toInstantiate = toInstantiate
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SetCurrentMapZoneSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.SetCurrentMapZoneSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_DynamicBuffer`1/Runtime<ProjectM.UserMapZoneElement> runtime_userZoneDatas = runtimes.runtime_userZoneDatas
		  = runtimes.
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SetCurrentMapZoneSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.SetCurrentMapZoneSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.CurrentMapZone currentMapZone = .For(local5) //(Int32 i)

		    Unity.Entities.DynamicBuffer`1<T> dynamicBuffer = .For()

		    Unity.Transforms.Translation translation = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SetCurrentMapZoneSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.SetCurrentMapZoneSystem_Server componentSystem, ProjectM.SetCurrentMapZoneSystem_Server/<>c__DisplayClass5_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(SetCurrentMapZoneSystem_Server componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass5_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Terrain.WorldZoneId> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.Terrain.WorldZoneId>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_WorldZoneId_0 = constant10
		this._ComponentDataFromEntity_WorldZoneId_0.m_Cache = m_Cache
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.SetCurrentMapZoneSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.SetCurrentMapZoneSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/ProjectM.RunWithoutJobSystem_00001344$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SetCurrentMapZoneSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.SetCurrentMapZoneSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.SetCurrentMapZoneSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.SetCurrentMapZoneSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return


