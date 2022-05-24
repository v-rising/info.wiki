Type: <>c__DisplayClass_InstantiateGlobalPatrol


	Generated Pseudocode:

	Declaring Type: ProjectM.PatrolMoveSystem/ProjectM.<>c__DisplayClass_InstantiateGlobalPatrol
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.GlobalPatrolState& globalPatrolState, ProjectM.MovePatrolState& movePatrolState, Unity.Transforms.Translation& translation, Unity.Transforms.Rotation& rotation, ProjectM.Velocity& velocity, Unity.Entities.DynamicBuffer`1<ProjectM.PatrolBusStopNode>& busStops)
		ulong local8 = 0

		T item = .Item

		if ( != 0)

		    T value = .Value
		      = .

		    System.Boolean boolean = ProjectM.Terrain.WorldRoadGraph.TryGetBusStopPosition()

		    if (boolean != False)
		        Unity.Mathematics.quaternion identity = Unity.Mathematics.quaternion.identity
		        movePatrolState.TargetPosition.z = local8
		        movePatrolState. = local8
		        movePatrolState.ToPosition.z = local8

		        .AddComponent<ProjectM.GlobalPatrolState/Initialized>(entity) //(Entity e)
		    else
		        movePatrolState.TargetPosition.z = item
		        movePatrolState. = item
		        movePatrolState.ToPosition.z = item
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.PatrolMoveSystem/ProjectM.<>c__DisplayClass_InstantiateGlobalPatrol
	System.Void ReadFromDisplayClass(ProjectM.PatrolMoveSystem/<>c__DisplayClass12_0& displayClass)
		System.Nullable`1<ProjectM.Terrain.WorldRoadGraph> worldRoadGraph = displayClass.worldRoadGraph
		  = displayClass.
		this.worldRoadGraph = worldRoadGraph
		this. = 
		EntityCommandBufferSafe commandBuffer = displayClass.commandBuffer
		this.commandBuffer = commandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.PatrolMoveSystem/ProjectM.<>c__DisplayClass_InstantiateGlobalPatrol
	System.Void WriteToDisplayClass(ProjectM.PatrolMoveSystem/<>c__DisplayClass12_0& displayClass)
		  = this.
		displayClass.worldRoadGraph = constant1
		displayClass. = 
		EntityCommandBufferSafe commandBuffer = this.commandBuffer
		displayClass.commandBuffer = commandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.PatrolMoveSystem/ProjectM.<>c__DisplayClass_InstantiateGlobalPatrol
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0
		firstEntityIndex = chunkIndex

		ProjectM.PatrolMoveSystem/ProjectM.<>c__DisplayClass_InstantiateGlobalPatrol/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<ProjectM.MovePatrolState> runtime_movePatrolState = runtimes.runtime_movePatrolState
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<Unity.Transforms.Rotation> runtime_rotation = runtimes.runtime_rotation
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_DynamicBuffer`1/Runtime<ProjectM.PatrolBusStopNode> runtime_busStops = runtimes.runtime_busStops
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.PatrolMoveSystem/ProjectM.<>c__DisplayClass_InstantiateGlobalPatrol
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.PatrolMoveSystem/ProjectM.<>c__DisplayClass_InstantiateGlobalPatrol/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.GlobalPatrolState globalPatrolState = .For(local5) //(Int32 i)

		    ProjectM.MovePatrolState movePatrolState = .For(local5) //(Int32 i)

		    Unity.Transforms.Translation translation = .For(local5) //(Int32 i)

		    Unity.Transforms.Rotation rotation = .For(local5) //(Int32 i)

		    ProjectM.Velocity velocity = .For(local5) //(Int32 i)

		    Unity.Entities.DynamicBuffer`1<T> dynamicBuffer = .For()
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.PatrolMoveSystem/ProjectM.<>c__DisplayClass_InstantiateGlobalPatrol
	System.Void ScheduleTimeInitialize(ProjectM.PatrolMoveSystem componentSystem, ProjectM.PatrolMoveSystem/<>c__DisplayClass12_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(PatrolMoveSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass12_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.PatrolMoveSystem/ProjectM.<>c__DisplayClass_InstantiateGlobalPatrol
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.PatrolMoveSystem/ProjectM.<>c__DisplayClass_InstantiateGlobalPatrol/ProjectM.RunWithoutJobSystem_00000B09$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.PatrolMoveSystem/ProjectM.<>c__DisplayClass_InstantiateGlobalPatrol
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.PatrolMoveSystem/ProjectM.<>c__DisplayClass_InstantiateGlobalPatrol <>c__DisplayClass_InstantiateGlobalPatrol = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.PatrolMoveSystem/ProjectM.<>c__DisplayClass_InstantiateGlobalPatrol>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.PatrolMoveSystem/ProjectM.<>c__DisplayClass_InstantiateGlobalPatrol>()
		return


