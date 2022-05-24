Type: <>c__DisplayClass_OnUpdate_LambdaJob1


	Generated Pseudocode:

	Declaring Type: ProjectM.SetupLocalToWorldOnLoadSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void OriginalLambdaBody(ProjectM.TileBounds& tileBounds, ProjectM.TilePosition& tilePosition, Unity.Transforms.LocalToWorld& localToWorld, ProjectM.TileData& tileData)
		ulong local5 = 0

		ProjectM.TileBlob value = .Value
		System.Single single = value.PivotSettings.CustomPivotPoint.y

		ProjectM.TilePosition tilePosition = ProjectM.TilePosition.GetTilePosition()
		ProjectM.Tiles.TileRotation tileRotation = tilePosition.TileRotation
		tilePosition.TileRotation = tileRotation

		ProjectM.TileBlob value2 = .Value

		ProjectM.BoundsMinMax boundsMinMax = .Rotate()

		ProjectM.BoundsMinMax boundsMinMax2 = .Offset()
		tileBounds.Value = constant18
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SetupLocalToWorldOnLoadSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.SetupLocalToWorldOnLoadSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<Unity.Transforms.LocalToWorld> runtime_localToWorld = runtimes.runtime_localToWorld
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SetupLocalToWorldOnLoadSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.SetupLocalToWorldOnLoadSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    ProjectM.TileBounds tileBounds = runtimes.For(local5) //(Int32 i)

		    ProjectM.TilePosition tilePosition = .For(local5) //(Int32 i)

		    Unity.Transforms.LocalToWorld localToWorld = .For(local5) //(Int32 i)

		    ProjectM.TileData tileData = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SetupLocalToWorldOnLoadSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void ScheduleTimeInitialize(ProjectM.SetupLocalToWorldOnLoadSystem componentSystem)

		this.ScheduleTimeInitialize(componentSystem) //(SetupLocalToWorldOnLoadSystem componentSystem)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SetupLocalToWorldOnLoadSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.SetupLocalToWorldOnLoadSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1/ProjectM.RunWithoutJobSystem_00001603$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SetupLocalToWorldOnLoadSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.SetupLocalToWorldOnLoadSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1 <>c__DisplayClass_OnUpdate_LambdaJob1 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.SetupLocalToWorldOnLoadSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.SetupLocalToWorldOnLoadSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1>()
		return


