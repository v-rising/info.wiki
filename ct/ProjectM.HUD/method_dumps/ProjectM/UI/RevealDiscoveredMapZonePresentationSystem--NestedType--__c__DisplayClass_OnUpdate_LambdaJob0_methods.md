Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.RevealDiscoveredMapZonePresentationSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.Terrain.MapZoneData& chunkMapZoneData)
		  = chunkMapZoneData.
		  = chunkMapZoneData.
		  = chunkMapZoneData.
		ProjectM.PrefabGUID servantMissionAsset = chunkMapZoneData.ServantMissionAsset

		ProjectM.Terrain.MapZoneId zoneId = .ZoneId
		System.Int32 int32 = this.i
		int32 += int32
		//UNKNOWN CLASS OFFSET READ HERE
		System.Byte zoneIndex = zoneId.ZoneIndex

		[instruction error - managed method being called is null]

		if (zoneIndex != constant7)
		    Unity.Collections.NativeArray`1<Unity.Entities.Entity> mapZoneEntities = this.mapZoneEntities
		    mapZoneEntities.m_Buffer = entity
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.RevealDiscoveredMapZonePresentationSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.UI.RevealDiscoveredMapZonePresentationSystem/<>c__DisplayClass2_1& displayClass)
		ProjectM.UI.RevealDiscoveredMapZonePresentationSystem/<>c__DisplayClass2_0 cS$<>8__locals1 = displayClass.CS$<>8__locals1
		this.i = constant1
		this.events = cS$<>8__locals1
		Unity.Collections.NativeArray`1<Unity.Entities.Entity> mapZoneEntities = displayClass.CS$<>8__locals1.mapZoneEntities
		this.mapZoneEntities = mapZoneEntities
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.RevealDiscoveredMapZonePresentationSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.UI.RevealDiscoveredMapZonePresentationSystem/<>c__DisplayClass2_1& displayClass)
		System.Int32 int32 = this.i
		displayClass.CS$<>8__locals1 = constant1
		displayClass.i = int32
		Unity.Collections.NativeArray`1<Unity.Entities.Entity> mapZoneEntities = this.mapZoneEntities
		displayClass.CS$<>8__locals1.mapZoneEntities = mapZoneEntities
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.RevealDiscoveredMapZonePresentationSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0
		firstEntityIndex = chunkIndex

		ProjectM.UI.RevealDiscoveredMapZonePresentationSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local4

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.RevealDiscoveredMapZonePresentationSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.UI.RevealDiscoveredMapZonePresentationSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.Terrain.MapZoneData mapZoneData = .For(local5) //(Int32 i)

		    this.OriginalLambdaBody()
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.RevealDiscoveredMapZonePresentationSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.UI.RevealDiscoveredMapZonePresentationSystem componentSystem, ProjectM.UI.RevealDiscoveredMapZonePresentationSystem/<>c__DisplayClass2_1& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(RevealDiscoveredMapZonePresentationSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass2_1& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.RevealDiscoveredMapZonePresentationSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.UI.RevealDiscoveredMapZonePresentationSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0/ProjectM.UI.RunWithoutJobSystem_00000F4F$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.RevealDiscoveredMapZonePresentationSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.UI.RevealDiscoveredMapZonePresentationSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.UI.RevealDiscoveredMapZonePresentationSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.UI.RevealDiscoveredMapZonePresentationSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return


