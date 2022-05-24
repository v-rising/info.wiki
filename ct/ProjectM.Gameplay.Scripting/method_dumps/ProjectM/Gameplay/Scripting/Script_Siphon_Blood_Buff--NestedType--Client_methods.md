Type: Client


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Siphon_Blood_Buff/Client
	static System.Void Spawn(ProjectM.Scripting.ClientGameManager& game, ProjectM.Scripting.SelfClient& self)

		Unity.Entities.Entity owner = game.GetOwner()

		game.SetComponentImmediate<ProjectM.Gameplay.Scripting.Script_Siphon_Blood_Buff_DataClient>()

		if (owner != 0)

		    ProjectM.Gameplay.Scripting.Script_Siphon_Blood_Buff_DataClient component = game.GetComponent<ProjectM.Gameplay.Scripting.Script_Siphon_Blood_Buff_DataClient>()

		    Unity.Entities.Entity owner2 = game.GetOwner()

		    System.Boolean boolean = game.ApplyModification<System.Boolean, ProjectM.ModifiableBool>()

		    game.SetComponentImmediate<ProjectM.Gameplay.Scripting.Script_Siphon_Blood_Buff_DataClient>()
		    ulong local13 = 0

		    Unity.Entities.Entity owner3 = game.GetOwner()

		    game.SetComponentImmediate<ProjectM.CharacterHUD>(owner3, local13) //(Entity entity, T component)
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Siphon_Blood_Buff/Client
	static System.Void Update(ProjectM.Scripting.ClientGameManager& game, ProjectM.Scripting.SelfClient& self)

		ProjectM.Gameplay.Scripting.Script_Siphon_Blood_Buff_DataShared component = .GetComponent<ProjectM.Gameplay.Scripting.Script_Siphon_Blood_Buff_DataShared>()
		System.Boolean immaterialActive = component.ImmaterialActive
		System.Boolean immaterialActive2 = component.ImmaterialActive

		if (immaterialActive2 == False)

		    ProjectM.Gameplay.Scripting.Script_Siphon_Blood_Buff_DataClient component2 = game.GetComponent<ProjectM.Gameplay.Scripting.Script_Siphon_Blood_Buff_DataClient>()

		    [instruction error - managed method being called is null]

		    if (component2 == 0)

		        Unity.Entities.Entity owner = game.GetOwner()

		        game.SetComponentImmediate<ProjectM.Gameplay.Scripting.Script_Siphon_Blood_Buff_DataShared>()

		        if (owner != 0)

		            Unity.Entities.Entity owner2 = game.GetOwner()

		            System.Boolean boolean = game.RemoveModification<ProjectM.ModifiableBool>()

		            if (boolean != False)
		            else
		            endif
                    

		            game.SetComponentImmediate<ProjectM.Gameplay.Scripting.Script_Siphon_Blood_Buff_DataClient>()
		            ulong local17 = 0

		            Unity.Entities.Entity owner3 = game.GetOwner()

		            game.SetComponentImmediate<ProjectM.CharacterHUD>(owner3, local17) //(Entity entity, T component)
		        endif
                

		        System.Boolean boolean2 = game.Exists()

		        if (boolean2 == False)
                    goto INSN_183782E68
                endif

		        game.Destroy()
		    else

		        Unity.Entities.Entity owner4 = game.GetOwner()

		        game.PlaySequence()

		        game.SetComponentImmediate<ProjectM.Gameplay.Scripting.Script_Siphon_Blood_Buff_DataShared>()
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Siphon_Blood_Buff/Client
	static System.Void Destroy(ProjectM.Scripting.ClientGameManager& game, ProjectM.Scripting.SelfClient& self)

		ProjectM.Gameplay.Scripting.Script_Siphon_Blood_Buff_DataClient component = game.GetComponent<ProjectM.Gameplay.Scripting.Script_Siphon_Blood_Buff_DataClient>()

		[instruction error - managed method being called is null]

		if (component == 0)

		    Unity.Entities.Entity owner = game.GetOwner()

		    game.SetComponentImmediate<ProjectM.Gameplay.Scripting.Script_Siphon_Blood_Buff_DataClient>()

		    if (owner != 0)

		        Unity.Entities.Entity owner2 = game.GetOwner()

		        System.Boolean boolean = game.RemoveModification<ProjectM.ModifiableBool>()

		        if (boolean != False)
		        else
		        endif
                

		        game.SetComponentImmediate<ProjectM.Gameplay.Scripting.Script_Siphon_Blood_Buff_DataClient>()
		        ulong local12 = 0

		        Unity.Entities.Entity owner3 = game.GetOwner()

		        game.SetComponentImmediate<ProjectM.CharacterHUD>(owner3, local12) //(Entity entity, T component)
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Siphon_Blood_Buff/Client
	System.Void .ctor()

		base..ctor()
		return


