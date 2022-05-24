Type: SpawnChains


	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.Game/SpawnChains
	static System.Void CreateTransitionEvent(ProjectM.Scripting.ServerGameManager game, Unity.Entities.Entity spawnChainEntity, Unity.Collections.FixedString32 transitionId)
		Unity.Entities.EntityManager _EntityManager = game._EntityManager
		ulong local4 = 0
		  = transitionId.

		ProjectM.SpawnChainTransitionEvent.CreateTransitionEvent()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.Game/SpawnChains
	static System.Void CreateTransitionEvent(Unity.Entities.EntityCommandBuffer spawnBuffer, Unity.Entities.ComponentDataFromEntity`1<ProjectM.SpawnChainData/ActiveChildElement> getActiveChildElement, Unity.Entities.ComponentDataFromEntity`1<ProjectM.SpawnChainChild> getSpawnChainChild, Unity.Entities.Entity spawnChainEntity, Unity.Collections.FixedString32 transitionId, Unity.Collections.FixedString32 secondaryTransitionId)
		ulong local6 = 0

		ProjectM.SpawnChainTransitionEvent.CreateTransitionEvent()
		return


