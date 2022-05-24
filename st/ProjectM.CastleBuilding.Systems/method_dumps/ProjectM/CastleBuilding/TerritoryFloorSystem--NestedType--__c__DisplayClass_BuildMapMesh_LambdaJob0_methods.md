Type: <>c__DisplayClass_BuildMapMesh_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.TerritoryFloorSystem/ProjectM.CastleBuilding.<>c__DisplayClass_BuildMapMesh_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.CastleBuilding.TerritoryTile& territoryTile, ProjectM.CastleBuilding.CastleFloor& castleFloor, Unity.Transforms.Translation& translation)

		this.Add()

		.Add()

		.Add()

		.Add()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.TerritoryFloorSystem/ProjectM.CastleBuilding.<>c__DisplayClass_BuildMapMesh_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.CastleBuilding.TerritoryFloorSystem/<>c__DisplayClass13_0& displayClass)
		this.edgeTiles = constant1
		Unity.Collections.NativeList`1<ProjectM.CastleBuilding.CastleFloor> castleFloors = displayClass.castleFloors
		this.castleFloors = castleFloors
		Unity.Collections.NativeList`1<Unity.Transforms.Translation> translations = displayClass.translations
		this.translations = translations
		Unity.Collections.NativeList`1<Unity.Entities.Entity> entityList = displayClass.entityList
		this.entityList = entityList
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.TerritoryFloorSystem/ProjectM.CastleBuilding.<>c__DisplayClass_BuildMapMesh_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.CastleBuilding.TerritoryFloorSystem/<>c__DisplayClass13_0& displayClass)
		displayClass.edgeTiles = constant1
		Unity.Collections.NativeList`1<ProjectM.CastleBuilding.CastleFloor> castleFloors = this.castleFloors
		displayClass.castleFloors = castleFloors
		Unity.Collections.NativeList`1<Unity.Transforms.Translation> translations = this.translations
		displayClass.translations = translations
		Unity.Collections.NativeList`1<Unity.Entities.Entity> entityList = this.entityList
		displayClass.entityList = entityList
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.TerritoryFloorSystem/ProjectM.CastleBuilding.<>c__DisplayClass_BuildMapMesh_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.CastleBuilding.TerritoryFloorSystem/ProjectM.CastleBuilding.<>c__DisplayClass_BuildMapMesh_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<ProjectM.CastleBuilding.CastleFloor> runtime_castleFloor = runtimes.runtime_castleFloor
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.TerritoryFloorSystem/ProjectM.CastleBuilding.<>c__DisplayClass_BuildMapMesh_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.CastleBuilding.TerritoryFloorSystem/ProjectM.CastleBuilding.<>c__DisplayClass_BuildMapMesh_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.CastleBuilding.TerritoryTile territoryTile = .For(local5) //(Int32 i)

		    ProjectM.CastleBuilding.CastleFloor castleFloor = .For(local5) //(Int32 i)

		    Unity.Transforms.Translation translation = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.TerritoryFloorSystem/ProjectM.CastleBuilding.<>c__DisplayClass_BuildMapMesh_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.CastleBuilding.TerritoryFloorSystem componentSystem, ProjectM.CastleBuilding.TerritoryFloorSystem/<>c__DisplayClass13_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(TerritoryFloorSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass13_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.TerritoryFloorSystem/ProjectM.CastleBuilding.<>c__DisplayClass_BuildMapMesh_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.CastleBuilding.TerritoryFloorSystem/ProjectM.CastleBuilding.<>c__DisplayClass_BuildMapMesh_LambdaJob0/ProjectM.CastleBuilding.RunWithoutJobSystem_0000016C$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.TerritoryFloorSystem/ProjectM.CastleBuilding.<>c__DisplayClass_BuildMapMesh_LambdaJob0
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.CastleBuilding.TerritoryFloorSystem/ProjectM.CastleBuilding.<>c__DisplayClass_BuildMapMesh_LambdaJob0 <>c__DisplayClass_BuildMapMesh_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.CastleBuilding.TerritoryFloorSystem/ProjectM.CastleBuilding.<>c__DisplayClass_BuildMapMesh_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.CastleBuilding.TerritoryFloorSystem/ProjectM.CastleBuilding.<>c__DisplayClass_BuildMapMesh_LambdaJob0>()
		return


