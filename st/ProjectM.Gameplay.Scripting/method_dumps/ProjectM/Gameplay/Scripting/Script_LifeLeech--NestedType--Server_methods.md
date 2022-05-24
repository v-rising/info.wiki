Type: Server


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_LifeLeech/Server
	static System.Void Spawn(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)

		ProjectM.LifeLeech component = .GetComponent<ProjectM.LifeLeech>()
		ProjectM.Scripting.ServerScriptMapper/StatChangeCallbackDelegate statChangeCallbackDelegate = new ProjectM.Scripting.ServerScriptMapper/StatChangeCallbackDelegate()
		ulong local5 = 0

		statChangeCallbackDelegate..ctor(local5, {'OnDamageGiven' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		ProjectM.Scripting.ListenerId listenerId = game.AddStatChangeListener()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_LifeLeech/Server
	static System.Void OnDamageGiven(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self, ProjectM.StatChangeEvent& statChangeEvent)
		ulong local3 = 0

		if (statChangeEvent.StatType == local3)

		    System.Boolean boolean = game.TryGetComponent<ProjectM.DamageTypeData>()

		    if (boolean != False)

		        ProjectM.LifeLeech component = game.GetComponent<ProjectM.LifeLeech>()

		        System.Boolean boolean2 = game.TryGetComponent<ProjectM.EntityCategory>()

		        if (boolean2 != False)

		            System.Boolean boolean3 = game.HasFlag(128) //(StatChangeFlag flag)

		            if (boolean3 == False)

		                if (boolean3 != False)

		                    if (boolean3 == True)
		                    else
		                    else
		                    endif
                            

		                    [instruction error - managed method being called is null]

		                    game.DealHealing()
		                endif
                        
		            endif
                    
		        endif
                
		        return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_LifeLeech/Server
	System.Void .ctor()

		base..ctor()
		return


