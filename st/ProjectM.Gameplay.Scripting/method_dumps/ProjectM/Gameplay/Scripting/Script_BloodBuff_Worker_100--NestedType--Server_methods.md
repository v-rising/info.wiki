Type: Server


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_BloodBuff_Worker_100/Server
	static System.Void Spawn(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)
		ProjectM.Scripting.ServerScriptMapper/GenericEventDelegate genericEventDelegate = new ProjectM.Scripting.ServerScriptMapper/GenericEventDelegate()
		ulong local4 = 0

		genericEventDelegate..ctor(local4, {'ResourceNodeDestroyEvent' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		ProjectM.Scripting.ListenerId listenerId = game.AddEventListener<ProjectM.Gameplay.Scripting.ResourceNodeDestroyEvent>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_BloodBuff_Worker_100/Server
	static System.Void ResourceNodeDestroyEvent(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self, Unity.Entities.Entity eventEntity)

		Unity.Entities.Entity owner = game.GetOwner()

		ProjectM.Gameplay.Scripting.ResourceNodeDestroyEvent component = game.GetComponent<ProjectM.Gameplay.Scripting.ResourceNodeDestroyEvent>(eventEntity) //(Entity entity)

		[instruction error - managed method being called is null]

		if (component != 0)

		    ProjectM.Gameplay.Scripting.BloodBuff_Worker_100_DataShared component2 = game.GetComponent<ProjectM.Gameplay.Scripting.BloodBuff_Worker_100_DataShared>()

		    Unity.Entities.Entity owner2 = game.GetOwner()

		    Unity.Entities.Entity owner3 = game.GetOwner()
		    ulong local12 = 0
		    ProjectM.PrefabGUID local13 = component2.MovementSpeedBuff

		    System.Boolean boolean = game.TryInstantiateBuffEntityImmediate(owner2, owner3, local13, local12) //(Entity creator, Entity target, PrefabGUID prefabGuid, OnSpawnedDelegate callback)
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_BloodBuff_Worker_100/Server
	System.Void .ctor()

		base..ctor()
		return


