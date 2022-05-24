Type: <>c__DisplayClass_UpdateUsersCurrentMapRegions


	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.UpdateUserWorldRegionSystem/ProjectM.Terrain.<>c__DisplayClass_UpdateUsersCurrentMapRegions
	System.Void OriginalLambdaBody(ProjectM.Terrain.CurrentWorldRegion& currentWorldRegion, ProjectM.Network.User& user, Unity.Transforms.Translation& translation)
		ulong local4 = 0
		ulong local5 = 0

		if (this.s_RunWithoutJobSystemDelegateFieldBurst > local4)
		    //UNKNOWN CLASS OFFSET READ HERE
		    //UNKNOWN CLASS OFFSET READ HERE
		    //UNKNOWN CLASS OFFSET READ HERE
		      = translation.

		    System.Boolean boolean = .Contains()

		    if (boolean != False)
		        //UNKNOWN CLASS OFFSET READ HERE
		        //UNKNOWN CLASS OFFSET READ HERE

		        Unity.Entities.DynamicBuffer`1<T> item = .Item

		        Unity.Entities.DynamicBuffer`1<Unity.Mathematics.float2> dynamicBuffer = .Reinterpret<Unity.Mathematics.float2>()

		        Unity.Collections.NativeArray`1<T> nativeArray = .AsNativeArray()
		          = translation.

		        System.Boolean isInPolygon = ProjectM.Terrain.PolygonUtilities.IsInPolygon()

		        if (isInPolygon != False)
                    goto INSN_1810910D3
                endif
		    endif
            
		    local5 += 1
		    local5 += 36

		    INSN_1810910D3:
		endif
        
		currentWorldRegion.CurrentRegion = local5

		if (local5 == 0)
            goto INSN_18109110D
        endif
		currentWorldRegion.LastValidRegion = local5

		INSN_18109110D:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.UpdateUserWorldRegionSystem/ProjectM.Terrain.<>c__DisplayClass_UpdateUsersCurrentMapRegions
	System.Void ReadFromDisplayClass(ProjectM.Terrain.UpdateUserWorldRegionSystem/<>c__DisplayClass7_0& displayClass)
		this.mapRegions = constant1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.UpdateUserWorldRegionSystem/ProjectM.Terrain.<>c__DisplayClass_UpdateUsersCurrentMapRegions
	System.Void WriteToDisplayClass(ProjectM.Terrain.UpdateUserWorldRegionSystem/<>c__DisplayClass7_0& displayClass)
		displayClass.mapRegions = constant1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.UpdateUserWorldRegionSystem/ProjectM.Terrain.<>c__DisplayClass_UpdateUsersCurrentMapRegions
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0

		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<T> runtime = .PrepareToExecuteOnEntitiesIn(chunk) //(ArchetypeChunk& chunk)

		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<T> runtime2 = .PrepareToExecuteOnEntitiesIn(chunk) //(ArchetypeChunk& chunk)

		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<T> runtime3 = .PrepareToExecuteOnEntitiesIn(chunk) //(ArchetypeChunk& chunk)
		this._runtimes = local4

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.UpdateUserWorldRegionSystem/ProjectM.Terrain.<>c__DisplayClass_UpdateUsersCurrentMapRegions
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Terrain.UpdateUserWorldRegionSystem/ProjectM.Terrain.<>c__DisplayClass_UpdateUsersCurrentMapRegions/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    ProjectM.Terrain.CurrentWorldRegion currentWorldRegion = runtimes.For(local5) //(Int32 i)

		    ProjectM.Network.User user = .For(local5) //(Int32 i)

		    Unity.Transforms.Translation translation = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.UpdateUserWorldRegionSystem/ProjectM.Terrain.<>c__DisplayClass_UpdateUsersCurrentMapRegions
	System.Void ScheduleTimeInitialize(ProjectM.Terrain.UpdateUserWorldRegionSystem componentSystem, ProjectM.Terrain.UpdateUserWorldRegionSystem/<>c__DisplayClass7_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(UpdateUserWorldRegionSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass7_0& displayClass)

		Unity.Entities.BufferFromEntity`1<ProjectM.Terrain.WorldRegionPolygonVertex> bufferFromEntity = .GetBufferFromEntity<ProjectM.Terrain.WorldRegionPolygonVertex>()
		  = bufferFromEntity.
		this._BufferFromEntity_WorldRegionPolygonVertex_0 = constant9
		this. = 
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.UpdateUserWorldRegionSystem/ProjectM.Terrain.<>c__DisplayClass_UpdateUsersCurrentMapRegions
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Terrain.UpdateUserWorldRegionSystem/ProjectM.Terrain.<>c__DisplayClass_UpdateUsersCurrentMapRegions/ProjectM.Terrain.RunWithoutJobSystem_000001FC$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.UpdateUserWorldRegionSystem/ProjectM.Terrain.<>c__DisplayClass_UpdateUsersCurrentMapRegions
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Terrain.UpdateUserWorldRegionSystem/ProjectM.Terrain.<>c__DisplayClass_UpdateUsersCurrentMapRegions <>c__DisplayClass_UpdateUsersCurrentMapRegions = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Terrain.UpdateUserWorldRegionSystem/ProjectM.Terrain.<>c__DisplayClass_UpdateUsersCurrentMapRegions>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Terrain.UpdateUserWorldRegionSystem/ProjectM.Terrain.<>c__DisplayClass_UpdateUsersCurrentMapRegions>()
		return


