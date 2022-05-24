Type: <>c__DisplayClass_Calculate


	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.TileLightSystem/ProjectM.Presentation.<>c__DisplayClass_Calculate
	System.Void OriginalLambdaBody(Unity.Entities.DynamicBuffer`1<ProjectM.Presentation.TileLightResultBuffer>& tileLightResultBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Presentation.TileLightCollisionBuffer>& tileLightCollisionBuffer, Unity.Transforms.LocalToWorld& localToWorld)
		ulong local5 = 0
		  = localToWorld.
		  = localToWorld.
		  = localToWorld.

		Unity.Mathematics.float3 position = .Position
		System.Single single = position.z

		Unity.Mathematics.float3 snappedPosition = ProjectM.Tiles.TileUtility.GetSnappedPosition()
		  = localToWorld.
		System.Single single2 = snappedPosition.z
		  = localToWorld.
		  = localToWorld.

		Unity.Mathematics.float3 position2 = .Position
		System.Int32 32 = 32
		System.Single single3 = position2.z

		Unity.Mathematics.int2 tileRectangleStartTile = ProjectM.Presentation.TileLightSystem.GetTileRectangleStartTile()
		  = localToWorld.
		  = localToWorld.
		  = localToWorld.

		Unity.Mathematics.float3 position3 = .Position
		  = localToWorld.
		  = localToWorld.
		  = localToWorld.

		Unity.Mathematics.float3 position4 = .Position
		System.Single single4 = position4.z

		Unity.Entities.DynamicBuffer`1<System.Boolean> dynamicBuffer = .Reinterpret<System.Boolean>()

		Unity.Collections.NativeArray`1<T> nativeArray = .AsNativeArray()

		Unity.Entities.DynamicBuffer`1<System.Byte> dynamicBuffer2 = .Reinterpret<System.Byte>()

		Unity.Collections.NativeArray`1<T> nativeArray2 = .AsNativeArray()
		System.Int64 local31 = 32

		..ctor(0.5, local31, local31) //(Single cellSize, Int32 gridSizeX, Int32 gridSizeY)

		local5.InitializeTraversal()
		ulong local34 = 0

		if (local34 == 0)

		    System.Boolean boolean = local5.UpdateTraversal()

		    if (boolean == False)
		    endwhile
            
		    goto INSN_180A82B9B
            
		else
		endif
        
		local5 += 1
		 += 1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.TileLightSystem/ProjectM.Presentation.<>c__DisplayClass_Calculate
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.Presentation.TileLightSystem/ProjectM.Presentation.<>c__DisplayClass_Calculate/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		  = runtimes.
		  = runtimes.
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.TileLightSystem/ProjectM.Presentation.<>c__DisplayClass_Calculate
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Presentation.TileLightSystem/ProjectM.Presentation.<>c__DisplayClass_Calculate/LambdaParameterValueProviders/Runtimes& runtimes)
		ulong local3 = 0

		System.Int32 count = chunk.Count
		ulong local6 = 0

		if (count > 0)

		    Unity.Entities.DynamicBuffer`1<T> dynamicBuffer = .For()

		    Unity.Entities.DynamicBuffer`1<T> dynamicBuffer2 = .For()

		    Unity.Transforms.LocalToWorld localToWorld = .For(local6) //(Int32 i)
		    local6 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.TileLightSystem/ProjectM.Presentation.<>c__DisplayClass_Calculate
	System.Void ScheduleTimeInitialize(ProjectM.Presentation.TileLightSystem componentSystem)

		this.ScheduleTimeInitialize(componentSystem) //(TileLightSystem componentSystem)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.TileLightSystem/ProjectM.Presentation.<>c__DisplayClass_Calculate
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		if (constant1 == 0)
		endif
        

		ProjectM.Presentation.TileLightSystem/ProjectM.Presentation.<>c__DisplayClass_Calculate/ProjectM.Presentation.RunWithoutJobSystem_00000229$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.TileLightSystem/ProjectM.Presentation.<>c__DisplayClass_Calculate
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Presentation.TileLightSystem/ProjectM.Presentation.<>c__DisplayClass_Calculate <>c__DisplayClass_Calculate = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Presentation.TileLightSystem/ProjectM.Presentation.<>c__DisplayClass_Calculate>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Presentation.TileLightSystem/ProjectM.Presentation.<>c__DisplayClass_Calculate>()
		return


