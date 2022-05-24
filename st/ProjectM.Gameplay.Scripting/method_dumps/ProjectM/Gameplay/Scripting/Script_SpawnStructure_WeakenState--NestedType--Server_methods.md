Type: Server


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_SpawnStructure_WeakenState/Server
	static System.Void Spawn(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)

		ProjectM.Gameplay.Scripting.SpawnStructure_WeakenState_DataShared component = game.GetComponent<ProjectM.Gameplay.Scripting.SpawnStructure_WeakenState_DataShared>()

		Unity.Entities.Entity owner = game.GetOwner()

		ProjectM.Buff component2 = .GetComponent<ProjectM.Buff>()
		ProjectM.Scripting.ServerScriptMapper/StatChangeCallbackDelegate statChangeCallbackDelegate = new ProjectM.Scripting.ServerScriptMapper/StatChangeCallbackDelegate()
		ulong local9 = 0

		statChangeCallbackDelegate..ctor(local9, {'OnDamageTaken' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		ProjectM.Scripting.ListenerId listenerId = game.AddStatChangeListener()

		game.SetComponentImmediate<ProjectM.Gameplay.Scripting.SpawnStructure_WeakenState_DataShared>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_SpawnStructure_WeakenState/Server
	static System.Void OnDamageTaken(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self, ProjectM.StatChangeEvent& statChangeEvent)
		ulong local3 = 0

		ProjectM.Buff component = .GetComponent<ProjectM.Buff>()
		Unity.Entities.Entity source = statChangeEvent.Source
		System.Single change = statChangeEvent.Change

		System.Boolean boolean = game.TryGetComponent<ProjectM.EntityOwner>(source, local3) //(Entity entity, T& component)

		if (boolean != False)

		    System.Boolean boolean2 = game.TryGetComponent<ProjectM.EntityCategory>(local3, local3) //(Entity entity, T& component)

		    if (boolean2 != False)

		        if (local3 == 6)

		            if (statChangeEvent.StatType == 0)
		                ulong local10 = 0

		                game.DestroyImmediate()
		            endif
                    
		            return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_SpawnStructure_WeakenState/Server
	System.Void .ctor()

		base..ctor()
		return


