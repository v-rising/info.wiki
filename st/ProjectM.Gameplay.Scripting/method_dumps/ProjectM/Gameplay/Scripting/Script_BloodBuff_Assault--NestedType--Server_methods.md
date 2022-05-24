Type: Server


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_BloodBuff_Assault/Server
	static System.Void Spawn(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)

		ProjectM.Gameplay.Scripting.BloodBuff_Assault_DataShared component = .GetComponent<ProjectM.Gameplay.Scripting.BloodBuff_Assault_DataShared>()

		ProjectM.Buff component2 = .GetComponent<ProjectM.Buff>()
		ProjectM.Scripting.ServerScriptMapper/StatChangeCallbackDelegate statChangeCallbackDelegate = new ProjectM.Scripting.ServerScriptMapper/StatChangeCallbackDelegate()
		ulong local7 = 0

		statChangeCallbackDelegate..ctor(local7, {'OnDamageDealt' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		ProjectM.Scripting.ListenerId listenerId = game.AddStatChangeListener()

		game.SetComponentImmediate<ProjectM.Gameplay.Scripting.BloodBuff_Assault_DataShared>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_BloodBuff_Assault/Server
	static System.Void OnDamageDealt(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self, ProjectM.StatChangeEvent& statChangeEvent)
		Unity.Entities.Entity source = statChangeEvent.Source

		System.Boolean boolean = .HasFlag(0x1000000) //(StatChangeFlag flag)

		if (boolean != False)
		    Unity.Entities.Entity entity = statChangeEvent.Entity
		    ulong local8 = 0

		    [instruction error - managed method being called is null]

		    [instruction error - managed method being called is null]

		    if (boolean == False)
		        Unity.Entities.Entity entity2 = statChangeEvent.Entity

		        ProjectM.Health component = game.GetComponent<ProjectM.Buff>(entity2) //(Entity entity)

		        if (component != 0)

		            ProjectM.Gameplay.Scripting.BloodBuff_Assault_DataShared component2 = .GetComponent<ProjectM.Gameplay.Scripting.BloodBuff_Assault_DataShared>()

		            Unity.Entities.Entity owner = game.GetOwner()

		            ProjectM.Buff component3 = .GetComponent<ProjectM.Buff>()

		            if (statChangeEvent.StatType == 0)
		                System.Single change = statChangeEvent.Change
		                ulong local17 = 0

		                if (local17 > change)

		                    ProjectM.EntityTypeModifiers default = ProjectM.EntityTypeModifiers.Default
		                    System.Single beast = default.Beast
		                    System.Single reinforcedStructure = default.ReinforcedStructure
		                    System.Single wood = default.Wood
		                    System.Single vBlood = default.VBlood
		                    ulong local26 = 0

		                    game.DealDamage()
		                endif
                        
		            endif
                    
		        endif
                
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_BloodBuff_Assault/Server
	System.Void .ctor()

		base..ctor()
		return


