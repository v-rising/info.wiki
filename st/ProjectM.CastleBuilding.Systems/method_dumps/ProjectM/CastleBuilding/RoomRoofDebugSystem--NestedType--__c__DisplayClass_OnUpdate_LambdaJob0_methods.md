Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.RoomRoofDebugSystem/ProjectM.CastleBuilding.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, Unity.Transforms.Translation& translation, Unity.Transforms.Rotation& rotation, ProjectM.Roofs.RoofTileData& tileData)
		ulong local5 = 0

		System.Boolean boolean = .HasComponent(entity) //(Entity entity)

		if (constant7 == 1)

		    if (boolean != False)
		    else

		        if (constant7 == 2)
		        endif
                

		        [instruction error - managed method being called is null]

		        UnityEngine.Vector3 eulerAngles = .eulerAngles
		        System.Single single = eulerAngles.z
		          = translation.

		        ProjectM.Terrain.OrthogonalRotation orthogonalRotation = ProjectM.Terrain.OrthogonalRotationExtension.SubtractRotation()
		        System.Int32 local17 = orthogonalRotation.value__

		        ProjectM.Roofs.TileBlobUtilities.DrawWireframe()
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.RoomRoofDebugSystem/ProjectM.CastleBuilding.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.CastleBuilding.RoomRoofDebugSystem/<>c__DisplayClass1_0& displayClass)
		ProjectM.Roofs.EnableRoomRoofDebuggingSingleton singleton = displayClass.singleton
		this.singleton = singleton
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.RoomRoofDebugSystem/ProjectM.CastleBuilding.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.CastleBuilding.RoomRoofDebugSystem/<>c__DisplayClass1_0& displayClass)
		displayClass.singleton = constant1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.RoomRoofDebugSystem/ProjectM.CastleBuilding.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.CastleBuilding.RoomRoofDebugSystem/ProjectM.CastleBuilding.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<Unity.Transforms.Rotation> runtime_rotation = runtimes.runtime_rotation
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.RoomRoofDebugSystem/ProjectM.CastleBuilding.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.CastleBuilding.RoomRoofDebugSystem/ProjectM.CastleBuilding.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    Unity.Transforms.Translation translation = .For(local5) //(Int32 i)

		    Unity.Transforms.Rotation rotation = .For(local5) //(Int32 i)

		    ProjectM.Roofs.RoofTileData roofTileData = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.RoomRoofDebugSystem/ProjectM.CastleBuilding.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.CastleBuilding.RoomRoofDebugSystem componentSystem, ProjectM.CastleBuilding.RoomRoofDebugSystem/<>c__DisplayClass1_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(RoomRoofDebugSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass1_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.PrefabGUID> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.PrefabGUID>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_PrefabGUID_0 = constant10
		this._ComponentDataFromEntity_PrefabGUID_0.m_Cache = m_Cache
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.RoomRoofDebugSystem/ProjectM.CastleBuilding.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.CastleBuilding.RoomRoofDebugSystem/ProjectM.CastleBuilding.<>c__DisplayClass_OnUpdate_LambdaJob0/ProjectM.CastleBuilding.RunWithoutJobSystem_000000E5$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.RoomRoofDebugSystem/ProjectM.CastleBuilding.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.CastleBuilding.RoomRoofDebugSystem/ProjectM.CastleBuilding.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.CastleBuilding.RoomRoofDebugSystem/ProjectM.CastleBuilding.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.CastleBuilding.RoomRoofDebugSystem/ProjectM.CastleBuilding.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return


