Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.UpdateSurfaceFootstepSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(ProjectM.FootstepEvent& footstepEvent)
		  = footstepEvent.
		ulong local2 = 0

		ProjectM.Terrain.TerrainChunk terrainChunk = ProjectM.Terrain.TerrainChunk.FromPosition()

		System.Boolean boolean = this.TryGetCoreChunk()

		if (boolean != False)

		    System.Boolean boolean2 = .HasComponent()

		    if (boolean2 != False)

		        Unity.Entities.DynamicBuffer`1<T> item = .Item
		          = footstepEvent.

		        Unity.Mathematics.int2 relativeTileCoordinate = .GetRelativeTileCoordinate()
		         += relativeTileCoordinate

		        System.Int32 length = relativeTileCoordinate.Length

		        if ( < length)

		            ProjectM.Terrain.SurfaceTypeElement item2 = relativeTileCoordinate.Item
		        else
		            ulong local13 = 0
		        endif
                

		        if ( <= local13)
                    goto INSN_1810905CE
                endif
		        System.Int64 local14 = local13 * 92
		          = local14.

		        if (constant19 == local2)
                    goto INSN_1810905CE
                endif
		        footstepEvent.SurfaceID = local13
		        return
		    endif
            
		    footstepEvent.SurfaceID = local2
		endif
        
		footstepEvent.SurfaceID = local2



	Generated Pseudocode:

	Declaring Type: ProjectM.UpdateSurfaceFootstepSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.UpdateSurfaceFootstepSystem/<>c__DisplayClass3_0& displayClass)
		  = displayClass.
		this.terrainChunks = constant1
		Unity.Entities.BufferFromEntity`1<ProjectM.Terrain.SurfaceTypeElement> getSurfaceTypeBuffer = displayClass.getSurfaceTypeBuffer
		this.getSurfaceTypeBuffer = getSurfaceTypeBuffer
		this. = 
		Unity.Collections.NativeArray`1<ProjectM.Terrain.ChunkSurfaceData> surfaces = displayClass.surfaces
		this.surfaces = surfaces
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UpdateSurfaceFootstepSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.UpdateSurfaceFootstepSystem/<>c__DisplayClass3_0& displayClass)
		  = this.
		displayClass.terrainChunks = constant1
		Unity.Entities.BufferFromEntity`1<ProjectM.Terrain.SurfaceTypeElement> getSurfaceTypeBuffer = this.getSurfaceTypeBuffer
		displayClass.getSurfaceTypeBuffer = getSurfaceTypeBuffer
		displayClass. = 
		Unity.Collections.NativeArray`1<ProjectM.Terrain.ChunkSurfaceData> surfaces = this.surfaces
		displayClass.surfaces = surfaces
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UpdateSurfaceFootstepSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)

		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<T> runtime = .PrepareToExecuteOnEntitiesIn(chunk) //(ArchetypeChunk& chunk)
		this._runtimes = runtime

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UpdateSurfaceFootstepSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.UpdateSurfaceFootstepSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    ProjectM.FootstepEvent footstepEvent = runtimes.For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UpdateSurfaceFootstepSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.UpdateSurfaceFootstepSystem componentSystem, ProjectM.UpdateSurfaceFootstepSystem/<>c__DisplayClass3_0& displayClass)
		ulong local3 = 0

		.ScheduleTimeInitialize(componentSystem, local3) //(ComponentSystemBase jobComponentSystem, Boolean isReadOnly)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass3_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UpdateSurfaceFootstepSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.UpdateSurfaceFootstepSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/ProjectM.RunWithoutJobSystem_00000012$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UpdateSurfaceFootstepSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.UpdateSurfaceFootstepSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.UpdateSurfaceFootstepSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.UpdateSurfaceFootstepSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return


