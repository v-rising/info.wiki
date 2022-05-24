Type: Server


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_BloodBuff_CriticalStrikeOnNextAttack/Server
	static System.Void Spawn(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)
		ulong local2 = 0

		ProjectM.Gameplay.Scripting.BloodBuff_CriticalStrikeOnNextAttack_DataShared component = .GetComponent<ProjectM.Gameplay.Scripting.BloodBuff_CriticalStrikeOnNextAttack_DataShared>()

		Unity.Entities.Entity owner = game.GetOwner()

		ProjectM.Buff component2 = game.GetComponent<ProjectM.Buff>()
		System.Int64 local9 = 3
		System.Double startTime = component2.StartTime
		game. = constant21
		  = component2.
		game. = startTime
		  = component2.
		game. = constant21
		  = component2.
		game. = startTime
		  = component2.
		game. = constant21
		  = component2.
		game. = startTime
		  = component2.
		game. = constant21
		game. = startTime
		System.Double startTime2 = component2.StartTime
		game.DependenciesInitialized = constant22
		  = component2.
		game. = startTime2
		  = component2.
		game. = constant22
		  = component2.
		game. = startTime2
		  = component2.
		  = component2.
		game. = constant22
		game. = startTime2
		game. = component2
		System.Double startTime3 = component2.StartTime
		game. = constant23
		  = component2.
		game. = startTime3
		  = component2.
		game. = constant23
		  = component2.
		game. = startTime3
		  = component2.
		game. = constant23
		  = component2.
		game. = startTime3
		  = component2.
		game. = constant23
		game. = startTime3
		  = component2.
		System.Double startTime4 = component2.StartTime
		game.DependenciesInitialized = constant24
		  = component2.
		game. = startTime4
		  = component2.
		game. = constant24
		  = component2.
		game. = startTime4
		  = component2.
		game. = constant24
		game. = startTime4
		game. = local9

		System.Single single = game.ApplyModification<System.Single, ProjectM.ModifiableFloat>()
		//UNKNOWN CLASS OFFSET READ HERE
		ProjectM.Scripting.ServerScriptMapper/StatChangeCallbackDelegate statChangeCallbackDelegate = new ProjectM.Scripting.ServerScriptMapper/StatChangeCallbackDelegate()
		ulong local20 = 0

		statChangeCallbackDelegate..ctor(local20, {'OnDamageDealt' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		ProjectM.Scripting.ListenerId listenerId = game.AddStatChangeListener()

		game.SetComponentImmediate<ProjectM.Gameplay.Scripting.BloodBuff_CriticalStrikeOnNextAttack_DataShared>()
		  = listenerId.
		game. = constant34
		  = listenerId.
		game. = startTime4
		  = listenerId.
		game. = constant34
		  = listenerId.
		game. = startTime4
		  = listenerId.
		game. = constant34
		  = listenerId.
		game. = startTime4
		  = listenerId.
		game. = constant34
		game. = startTime4
		  = listenerId.
		game.DependenciesInitialized = constant35
		  = listenerId.
		game. = startTime4
		  = listenerId.
		game. = constant35
		  = listenerId.
		game. = startTime4
		  = listenerId.
		  = listenerId.
		game. = constant35
		game. = startTime4
		game. = listenerId
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_BloodBuff_CriticalStrikeOnNextAttack/Server
	static System.Void Update(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)

		ProjectM.Gameplay.Scripting.BloodBuff_CriticalStrikeOnNextAttack_DataShared component = .GetComponent<ProjectM.Gameplay.Scripting.BloodBuff_CriticalStrikeOnNextAttack_DataShared>()

		Unity.Entities.Entity owner = game.GetOwner()

		ProjectM.Blood component2 = .GetComponent<ProjectM.Blood>()
		System.Single quality = component2.Quality
		  = component2.
		  = component2.
		  = component2.
		  = component2.
		  = component2.
		  = component2.
		  = component2.
		  = component2.

		System.Single bloodMoonBuffBonus = game.GetBloodMoonBuffBonus()
		  = bloodMoonBuffBonus * .

		System.Boolean boolean = game.ModifyModification<System.Single, ProjectM.ModifiableFloat>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_BloodBuff_CriticalStrikeOnNextAttack/Server
	static System.Void OnDamageDealt(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self, ProjectM.StatChangeEvent& statChangeEvent)

		if (statChangeEvent.StatType == 0)
		    ulong local4 = 0

		    if (local4 > statChangeEvent.Change)

		        System.Boolean boolean = game.TryGetComponent<ProjectM.DamageTypeData>()

		        if (boolean != False)

		            if ( == 0)

		                game.DestroyImmediate()
		            endif
                    
		            return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_BloodBuff_CriticalStrikeOnNextAttack/Server
	static System.Void Destroy(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)

		ProjectM.Gameplay.Scripting.BloodBuff_CriticalStrikeOnNextAttack_DataShared component = .GetComponent<ProjectM.Gameplay.Scripting.BloodBuff_CriticalStrikeOnNextAttack_DataShared>()

		Unity.Entities.Entity owner = game.GetOwner()
		  = owner.
		  = owner.
		  = owner.
		  = owner.
		  = owner.
		  = owner.
		  = owner.
		  = owner.
		  = owner.
		  = owner.
		  = owner.
		  = owner.
		  = owner.

		System.Boolean boolean = game.RemoveModification<ProjectM.ModifiableFloat>()

		game.SetComponentImmediate<ProjectM.Gameplay.Scripting.BloodBuff_CriticalStrikeOnNextAttack_DataShared>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_BloodBuff_CriticalStrikeOnNextAttack/Server
	System.Void .ctor()

		base..ctor()
		return


