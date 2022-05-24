Type: <>c__DisplayClass_UpdateActivityLevel_LambdaJob2


	Generated Pseudocode:

	Declaring Type: ProjectM.ServerBootstrapSystem/ProjectM.<>c__DisplayClass_UpdateActivityLevel_LambdaJob2
	System.Void OriginalLambdaBody(Unity.Transforms.Translation& translation, ProjectM.Pylonstation& pylonstation)
		ulong local3 = 0
		ulong local4 = 0

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		if (local3 == 0)
		      = translation.

		    System.Boolean boolean = .Contains()

		    if (boolean != False)

		        Unity.Entities.DynamicBuffer`1<T> item = .Item

		        Unity.Entities.DynamicBuffer`1<Unity.Mathematics.float2> dynamicBuffer = .Reinterpret<Unity.Mathematics.float2>()

		        Unity.Collections.NativeArray`1<T> nativeArray = .AsNativeArray()
		          = translation.

		        System.Boolean isInPolygon = ProjectM.Terrain.PolygonUtilities.IsInPolygon()

		        if (isInPolygon != False)
		        endif
                
		        return



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerBootstrapSystem/ProjectM.<>c__DisplayClass_UpdateActivityLevel_LambdaJob2
	System.Void ReadFromDisplayClass(ProjectM.ServerBootstrapSystem/<>c__DisplayClass79_0& displayClass)
		System.Single single = displayClass.farbanePolygonData.PolygonBounds.Max.z
		ProjectM.Terrain.WorldRegionPolygon farbanePolygonData = displayClass.farbanePolygonData
		this.farbanePolygonData = farbanePolygonData
		this. = single
		Unity.Entities.Entity farbanePolygon = displayClass.farbanePolygon
		this.farbanePolygon = farbanePolygon
		System.Int32 farbaneCastlesNotInDecay = displayClass.farbaneCastlesNotInDecay
		this.farbaneCastlesNotInDecay = farbaneCastlesNotInDecay
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerBootstrapSystem/ProjectM.<>c__DisplayClass_UpdateActivityLevel_LambdaJob2
	System.Void WriteToDisplayClass(ProjectM.ServerBootstrapSystem/<>c__DisplayClass79_0& displayClass)
		  = this.
		displayClass.farbanePolygonData = constant1
		displayClass.farbanePolygonData.PolygonBounds.Max.z = 
		Unity.Entities.Entity farbanePolygon = this.farbanePolygon
		displayClass.farbanePolygon = farbanePolygon
		System.Int32 farbaneCastlesNotInDecay = this.farbaneCastlesNotInDecay
		displayClass.farbaneCastlesNotInDecay = farbaneCastlesNotInDecay
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerBootstrapSystem/ProjectM.<>c__DisplayClass_UpdateActivityLevel_LambdaJob2
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0
		firstEntityIndex = chunkIndex

		ProjectM.ServerBootstrapSystem/ProjectM.<>c__DisplayClass_UpdateActivityLevel_LambdaJob2/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local4

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerBootstrapSystem/ProjectM.<>c__DisplayClass_UpdateActivityLevel_LambdaJob2
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.ServerBootstrapSystem/ProjectM.<>c__DisplayClass_UpdateActivityLevel_LambdaJob2/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Transforms.Translation translation = runtimes.For(local5) //(Int32 i)

		    ProjectM.Pylonstation pylonstation = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerBootstrapSystem/ProjectM.<>c__DisplayClass_UpdateActivityLevel_LambdaJob2
	System.Void ScheduleTimeInitialize(ProjectM.ServerBootstrapSystem componentSystem, ProjectM.ServerBootstrapSystem/<>c__DisplayClass79_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(ServerBootstrapSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass79_0& displayClass)

		Unity.Entities.BufferFromEntity`1<ProjectM.Terrain.WorldRegionPolygonVertex> bufferFromEntity = .GetBufferFromEntity<ProjectM.Terrain.WorldRegionPolygonVertex>()
		  = bufferFromEntity.
		this._BufferFromEntity_WorldRegionPolygonVertex_0 = constant9
		this. = 
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerBootstrapSystem/ProjectM.<>c__DisplayClass_UpdateActivityLevel_LambdaJob2
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.ServerBootstrapSystem/ProjectM.<>c__DisplayClass_UpdateActivityLevel_LambdaJob2/ProjectM.RunWithoutJobSystem_00000381$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerBootstrapSystem/ProjectM.<>c__DisplayClass_UpdateActivityLevel_LambdaJob2
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.ServerBootstrapSystem/ProjectM.<>c__DisplayClass_UpdateActivityLevel_LambdaJob2 <>c__DisplayClass_UpdateActivityLevel_LambdaJob2 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.ServerBootstrapSystem/ProjectM.<>c__DisplayClass_UpdateActivityLevel_LambdaJob2>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.ServerBootstrapSystem/ProjectM.<>c__DisplayClass_UpdateActivityLevel_LambdaJob2>()
		return


