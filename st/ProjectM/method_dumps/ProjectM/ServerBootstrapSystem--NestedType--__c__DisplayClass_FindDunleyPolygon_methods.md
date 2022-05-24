Type: <>c__DisplayClass_FindDunleyPolygon


	Generated Pseudocode:

	Declaring Type: ProjectM.ServerBootstrapSystem/ProjectM.<>c__DisplayClass_FindDunleyPolygon
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, System.Int32 entityInQueryIndex, ProjectM.Terrain.WorldRegionPolygon& polygon)

		if (constant1 == 3)
		    System.Single single = polygon.PolygonBounds.Max.z
		    this.farbanePolygonData = constant3
		    this.farbanePolygon = entity
		    this.farbanePolygonData.PolygonBounds.Max.z = single
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerBootstrapSystem/ProjectM.<>c__DisplayClass_FindDunleyPolygon
	System.Void ReadFromDisplayClass(ProjectM.ServerBootstrapSystem/<>c__DisplayClass79_0& displayClass)
		Unity.Entities.Entity farbanePolygon = displayClass.farbanePolygon
		ProjectM.Terrain.WorldRegionPolygon farbanePolygonData = displayClass.farbanePolygonData
		this.farbanePolygon = farbanePolygon
		System.Single single = displayClass.farbanePolygonData.PolygonBounds.Max.z
		this.farbanePolygonData = farbanePolygonData
		this.farbanePolygonData.PolygonBounds.Max.z = single
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerBootstrapSystem/ProjectM.<>c__DisplayClass_FindDunleyPolygon
	System.Void WriteToDisplayClass(ProjectM.ServerBootstrapSystem/<>c__DisplayClass79_0& displayClass)
		ProjectM.Terrain.WorldRegionPolygon farbanePolygonData = this.farbanePolygonData
		displayClass.farbanePolygon = constant1
		System.Single single = this.farbanePolygonData.PolygonBounds.Max.z
		displayClass.farbanePolygonData = farbanePolygonData
		displayClass.farbanePolygonData.PolygonBounds.Max.z = single
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerBootstrapSystem/ProjectM.<>c__DisplayClass_FindDunleyPolygon
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.ServerBootstrapSystem/ProjectM.<>c__DisplayClass_FindDunleyPolygon/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerBootstrapSystem/ProjectM.<>c__DisplayClass_FindDunleyPolygon
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.ServerBootstrapSystem/ProjectM.<>c__DisplayClass_FindDunleyPolygon/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    System.Int32 int32 = .For(local5) //(Int32 i)

		    ProjectM.Terrain.WorldRegionPolygon worldRegionPolygon = .For(local5) //(Int32 i)

		    this.OriginalLambdaBody()
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerBootstrapSystem/ProjectM.<>c__DisplayClass_FindDunleyPolygon
	System.Void ScheduleTimeInitialize(ProjectM.ServerBootstrapSystem componentSystem, ProjectM.ServerBootstrapSystem/<>c__DisplayClass79_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(ServerBootstrapSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass79_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerBootstrapSystem/ProjectM.<>c__DisplayClass_FindDunleyPolygon
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.ServerBootstrapSystem/ProjectM.<>c__DisplayClass_FindDunleyPolygon/ProjectM.RunWithoutJobSystem_00000378$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerBootstrapSystem/ProjectM.<>c__DisplayClass_FindDunleyPolygon
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.ServerBootstrapSystem/ProjectM.<>c__DisplayClass_FindDunleyPolygon <>c__DisplayClass_FindDunleyPolygon = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.ServerBootstrapSystem/ProjectM.<>c__DisplayClass_FindDunleyPolygon>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.ServerBootstrapSystem/ProjectM.<>c__DisplayClass_FindDunleyPolygon>()
		return


