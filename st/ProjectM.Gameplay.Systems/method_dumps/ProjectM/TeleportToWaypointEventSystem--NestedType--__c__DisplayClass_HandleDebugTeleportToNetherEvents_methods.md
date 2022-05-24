Type: <>c__DisplayClass_HandleDebugTeleportToNetherEvents


	Generated Pseudocode:

	Declaring Type: ProjectM.TeleportToWaypointEventSystem/ProjectM.<>c__DisplayClass_HandleDebugTeleportToNetherEvents
	System.Void OriginalLambdaBody(ProjectM.TeleportEvents_ToServer/DebugTeleportToNetherEvent& eventData, ProjectM.Network.FromCharacter& fromCharacter)
		ulong local3 = 0
		ulong local5 = 0

		[instruction error - managed method being called is null]
		ulong local6 = 0

		[instruction error - managed method being called is null]
		ulong local7 = 0

		[instruction error - managed method being called is null]
		Unity.Entities.Entity requestPrefab = this.requestPrefab
		Unity.Entities.Entity character = fromCharacter.Character

		Unity.Entities.Entity entity = this.Instantiate(requestPrefab) //(Entity e)

		this.SetComponent<ProjectM.TeleportationRequest>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.TeleportToWaypointEventSystem/ProjectM.<>c__DisplayClass_HandleDebugTeleportToNetherEvents
	System.Void ReadFromDisplayClass(ProjectM.TeleportToWaypointEventSystem/<>c__DisplayClass10_0& displayClass)
		Unity.Entities.EntityCommandBuffer entityCommandBuffer = displayClass.entityCommandBuffer
		Unity.Entities.Entity requestPrefab = displayClass.requestPrefab
		this.requestPrefab = requestPrefab
		this.entityCommandBuffer = entityCommandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.TeleportToWaypointEventSystem/ProjectM.<>c__DisplayClass_HandleDebugTeleportToNetherEvents
	System.Void WriteToDisplayClass(ProjectM.TeleportToWaypointEventSystem/<>c__DisplayClass10_0& displayClass)
		Unity.Entities.Entity requestPrefab = this.requestPrefab
		displayClass.requestPrefab = requestPrefab
		displayClass.entityCommandBuffer = constant1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.TeleportToWaypointEventSystem/ProjectM.<>c__DisplayClass_HandleDebugTeleportToNetherEvents
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0
		firstEntityIndex = chunkIndex

		ProjectM.TeleportToWaypointEventSystem/ProjectM.<>c__DisplayClass_HandleDebugTeleportToNetherEvents/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local4

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.TeleportToWaypointEventSystem/ProjectM.<>c__DisplayClass_HandleDebugTeleportToNetherEvents
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.TeleportToWaypointEventSystem/ProjectM.<>c__DisplayClass_HandleDebugTeleportToNetherEvents/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    ProjectM.TeleportEvents_ToServer/DebugTeleportToNetherEvent debugTeleportToNetherEvent = runtimes.For(local5) //(Int32 i)

		    ProjectM.Network.FromCharacter fromCharacter = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.TeleportToWaypointEventSystem/ProjectM.<>c__DisplayClass_HandleDebugTeleportToNetherEvents
	System.Void ScheduleTimeInitialize(ProjectM.TeleportToWaypointEventSystem componentSystem, ProjectM.TeleportToWaypointEventSystem/<>c__DisplayClass10_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(TeleportToWaypointEventSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass10_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.TeleportToWaypointEventSystem/ProjectM.<>c__DisplayClass_HandleDebugTeleportToNetherEvents
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.TeleportToWaypointEventSystem/ProjectM.<>c__DisplayClass_HandleDebugTeleportToNetherEvents/ProjectM.RunWithoutJobSystem_00000E54$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.TeleportToWaypointEventSystem/ProjectM.<>c__DisplayClass_HandleDebugTeleportToNetherEvents
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.TeleportToWaypointEventSystem/ProjectM.<>c__DisplayClass_HandleDebugTeleportToNetherEvents <>c__DisplayClass_HandleDebugTeleportToNetherEvents = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.TeleportToWaypointEventSystem/ProjectM.<>c__DisplayClass_HandleDebugTeleportToNetherEvents>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.TeleportToWaypointEventSystem/ProjectM.<>c__DisplayClass_HandleDebugTeleportToNetherEvents>()
		return


