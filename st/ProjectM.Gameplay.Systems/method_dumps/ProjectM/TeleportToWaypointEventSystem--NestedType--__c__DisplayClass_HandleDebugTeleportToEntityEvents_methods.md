Type: <>c__DisplayClass_HandleDebugTeleportToEntityEvents


	Generated Pseudocode:

	Declaring Type: ProjectM.TeleportToWaypointEventSystem/ProjectM.<>c__DisplayClass_HandleDebugTeleportToEntityEvents
	System.Void OriginalLambdaBody(ProjectM.TeleportEvents_ToServer/DebugTeleportToEntityEvent& eventData, ProjectM.Network.FromCharacter& fromCharacter)
		ulong local3 = 0

		System.Boolean boolean = this.TryGetValue()

		if (boolean != False)
		    ulong local5 = 0

		    [instruction error - managed method being called is null]
		    ulong local7 = 0

		    [instruction error - managed method being called is null]
		    Unity.Entities.Entity requestPrefab = this.requestPrefab
		    Unity.Entities.Entity character = fromCharacter.Character

		    Unity.Entities.Entity entity = .Instantiate(requestPrefab) //(Entity e)

		    .SetComponent<ProjectM.TeleportationRequest>()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.TeleportToWaypointEventSystem/ProjectM.<>c__DisplayClass_HandleDebugTeleportToEntityEvents
	System.Void ReadFromDisplayClass(ProjectM.TeleportToWaypointEventSystem/<>c__DisplayClass10_0& displayClass)
		Unity.Entities.Entity requestPrefab = displayClass.requestPrefab
		this.requestPrefab = requestPrefab
		this.networkIds = constant1
		Unity.Entities.EntityCommandBuffer entityCommandBuffer = displayClass.entityCommandBuffer
		this.entityCommandBuffer = entityCommandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.TeleportToWaypointEventSystem/ProjectM.<>c__DisplayClass_HandleDebugTeleportToEntityEvents
	System.Void WriteToDisplayClass(ProjectM.TeleportToWaypointEventSystem/<>c__DisplayClass10_0& displayClass)
		Unity.Entities.Entity requestPrefab = this.requestPrefab
		displayClass.requestPrefab = requestPrefab
		displayClass.networkIds = constant1
		Unity.Entities.EntityCommandBuffer entityCommandBuffer = this.entityCommandBuffer
		displayClass.entityCommandBuffer = entityCommandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.TeleportToWaypointEventSystem/ProjectM.<>c__DisplayClass_HandleDebugTeleportToEntityEvents
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0
		firstEntityIndex = chunkIndex

		ProjectM.TeleportToWaypointEventSystem/ProjectM.<>c__DisplayClass_HandleDebugTeleportToEntityEvents/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local4

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.TeleportToWaypointEventSystem/ProjectM.<>c__DisplayClass_HandleDebugTeleportToEntityEvents
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.TeleportToWaypointEventSystem/ProjectM.<>c__DisplayClass_HandleDebugTeleportToEntityEvents/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    ProjectM.TeleportEvents_ToServer/DebugTeleportToEntityEvent debugTeleportToEntityEvent = runtimes.For(local5) //(Int32 i)

		    ProjectM.Network.FromCharacter fromCharacter = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.TeleportToWaypointEventSystem/ProjectM.<>c__DisplayClass_HandleDebugTeleportToEntityEvents
	System.Void ScheduleTimeInitialize(ProjectM.TeleportToWaypointEventSystem componentSystem, ProjectM.TeleportToWaypointEventSystem/<>c__DisplayClass10_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(TeleportToWaypointEventSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass10_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.TeleportToWaypointEventSystem/ProjectM.<>c__DisplayClass_HandleDebugTeleportToEntityEvents
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.TeleportToWaypointEventSystem/ProjectM.<>c__DisplayClass_HandleDebugTeleportToEntityEvents/ProjectM.RunWithoutJobSystem_00000E4B$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.TeleportToWaypointEventSystem/ProjectM.<>c__DisplayClass_HandleDebugTeleportToEntityEvents
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.TeleportToWaypointEventSystem/ProjectM.<>c__DisplayClass_HandleDebugTeleportToEntityEvents <>c__DisplayClass_HandleDebugTeleportToEntityEvents = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.TeleportToWaypointEventSystem/ProjectM.<>c__DisplayClass_HandleDebugTeleportToEntityEvents>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.TeleportToWaypointEventSystem/ProjectM.<>c__DisplayClass_HandleDebugTeleportToEntityEvents>()
		return


