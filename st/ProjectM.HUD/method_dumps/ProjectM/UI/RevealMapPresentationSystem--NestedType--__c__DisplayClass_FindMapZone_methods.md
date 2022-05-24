Type: <>c__DisplayClass_FindMapZone


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.RevealMapPresentationSystem/ProjectM.UI.<>c__DisplayClass_FindMapZone
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.Terrain.WorldZoneId& worldZoneId)

		if (constant2 == constant1)

		    if (worldZoneId.IsChunkInstance != False)
		        ProjectM.Terrain.TerrainChunk zoneStartChunk = worldZoneId.ZoneStartChunk

		        [instruction error - managed method being called is null]

		        if (zoneStartChunk == 0)
                    goto INSN_180665960
                endif
		    endif
            
		    this.worldZoneEntity = entity
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.RevealMapPresentationSystem/ProjectM.UI.<>c__DisplayClass_FindMapZone
	System.Void ReadFromDisplayClass(ProjectM.UI.RevealMapPresentationSystem/<>c__DisplayClass8_0& displayClass)
		this.zoneType = constant1
		ProjectM.Terrain.TerrainChunk currentChunk = displayClass.currentChunk
		this.currentChunk = currentChunk
		Unity.Entities.Entity worldZoneEntity = displayClass.worldZoneEntity
		this.worldZoneEntity = worldZoneEntity
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.RevealMapPresentationSystem/ProjectM.UI.<>c__DisplayClass_FindMapZone
	System.Void WriteToDisplayClass(ProjectM.UI.RevealMapPresentationSystem/<>c__DisplayClass8_0& displayClass)
		displayClass.zoneType = constant1
		ProjectM.Terrain.TerrainChunk currentChunk = this.currentChunk
		displayClass.currentChunk = currentChunk
		Unity.Entities.Entity worldZoneEntity = this.worldZoneEntity
		displayClass.worldZoneEntity = worldZoneEntity
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.RevealMapPresentationSystem/ProjectM.UI.<>c__DisplayClass_FindMapZone
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0
		firstEntityIndex = chunkIndex

		ProjectM.UI.RevealMapPresentationSystem/ProjectM.UI.<>c__DisplayClass_FindMapZone/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local4

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.RevealMapPresentationSystem/ProjectM.UI.<>c__DisplayClass_FindMapZone
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.UI.RevealMapPresentationSystem/ProjectM.UI.<>c__DisplayClass_FindMapZone/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.Terrain.WorldZoneId worldZoneId = .For(local5) //(Int32 i)

		    this.OriginalLambdaBody()
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.RevealMapPresentationSystem/ProjectM.UI.<>c__DisplayClass_FindMapZone
	System.Void ScheduleTimeInitialize(ProjectM.UI.RevealMapPresentationSystem componentSystem, ProjectM.UI.RevealMapPresentationSystem/<>c__DisplayClass8_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(RevealMapPresentationSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass8_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.RevealMapPresentationSystem/ProjectM.UI.<>c__DisplayClass_FindMapZone
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.UI.RevealMapPresentationSystem/ProjectM.UI.<>c__DisplayClass_FindMapZone/ProjectM.UI.RunWithoutJobSystem_00000F73$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.RevealMapPresentationSystem/ProjectM.UI.<>c__DisplayClass_FindMapZone
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.UI.RevealMapPresentationSystem/ProjectM.UI.<>c__DisplayClass_FindMapZone <>c__DisplayClass_FindMapZone = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.UI.RevealMapPresentationSystem/ProjectM.UI.<>c__DisplayClass_FindMapZone>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.UI.RevealMapPresentationSystem/ProjectM.UI.<>c__DisplayClass_FindMapZone>()
		return


