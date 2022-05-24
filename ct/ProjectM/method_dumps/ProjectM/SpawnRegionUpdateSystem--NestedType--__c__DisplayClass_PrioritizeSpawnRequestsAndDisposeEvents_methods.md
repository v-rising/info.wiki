Type: <>c__DisplayClass_PrioritizeSpawnRequestsAndDisposeEvents


	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnRegionUpdateSystem/ProjectM.<>c__DisplayClass_PrioritizeSpawnRequestsAndDisposeEvents
	System.Void OriginalLambdaBody()

		Unity.Collections.NativeSortExtension.Sort<ProjectM.SpawnRegionUpdateSystem/QueuedSpawnRequest>()
		ulong local2 = 0

		if ( > local2)

		    .DestroyEntity()
		    local2 += 1
		    System.Int32 8 = 8
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnRegionUpdateSystem/ProjectM.<>c__DisplayClass_PrioritizeSpawnRequestsAndDisposeEvents
	System.Void ReadFromDisplayClass(ProjectM.SpawnRegionUpdateSystem/<>c__DisplayClass16_0& displayClass)
		Unity.Collections.NativeList`1<ProjectM.SpawnRegionUpdateSystem/QueuedSpawnRequest> queuedSpawnRequests = displayClass.queuedSpawnRequests
		this.queuedSpawnRequests = queuedSpawnRequests
		EntityCommandBufferSafe spawnECB = displayClass.spawnECB
		this.spawnECB = spawnECB
		Unity.Collections.NativeArray`1<Unity.Entities.Entity> replaceEventEntities = displayClass.replaceEventEntities
		this.replaceEventEntities = replaceEventEntities
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnRegionUpdateSystem/ProjectM.<>c__DisplayClass_PrioritizeSpawnRequestsAndDisposeEvents
	System.Void Execute()



	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnRegionUpdateSystem/ProjectM.<>c__DisplayClass_PrioritizeSpawnRequestsAndDisposeEvents
	System.Void ScheduleTimeInitialize(ProjectM.SpawnRegionUpdateSystem componentSystem, ProjectM.SpawnRegionUpdateSystem/<>c__DisplayClass16_0& displayClass)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass16_0& displayClass)
		return


