Type: Server


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_SetAbilityCooldownOnGameplayEvent/Server
	static System.Void SetAbilityCooldownOnGameplayEvent(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self, ProjectM.GameplayEvent& gameplayEvent)
		ulong local3 = 0

		ProjectM.Gameplay.Scripting.Script_SetAbilityCooldownOnGameplayEvent_DataServer component = game.GetComponent<ProjectM.Gameplay.Scripting.Script_SetAbilityCooldownOnGameplayEvent_DataServer>()

		game.SetComponentImmediate<ProjectM.AbilityCooldownState>()

		if (component == 0)

		    game.SetComponentImmediate<ProjectM.AbilityCooldownState>()

		    if (component != 0)

		        game.SetComponentImmediate<ProjectM.AbilityCooldownState>()

		        if (component != 0)
                    goto INSN_181CE7EF6
                endif
		    endif
            
		    ulong local5 = 0

		    UnityEngine.Debug.LogError("Neither self nor its owner has AbilityGroupSlotBuffer which is required!") //(Object message)
		else

		    System.Int32 length = .Length

		    if (component < length)
		        System.Int32 local8 = component.AbilityIndex

		        T item = .Item
		          = .

		        System.Boolean isSlotEntityInitialized = .IsSlotEntityInitialized

		        if (isSlotEntityInitialized != False)

		            ProjectM.AbilityGroupSlot component2 = game.GetComponent<ProjectM.Gameplay.Scripting.Script_SetAbilityCooldownOnGameplayEvent_DataServer>()

		            if (component2 != 0)

		                ProjectM.AbilityGroupSlot component3 = game.GetComponent<ProjectM.AbilityGroupSlot>()
		                Unity.Entities.Entity _Entity = component3.StateEntity._Entity

		                game.SetComponentImmediate<ProjectM.AbilityCooldownState>(_Entity, local3) //(Entity entity, T component)

		                if (component3 != 0)

		                    System.Int32 length2 = .Length

		                    if (length2 != 0)

		                        T item2 = .Item
		                          = .

		                        ProjectM.AbilityCooldownState component4 = .GetComponent<ProjectM.AbilityCooldownState>()

		                        .SetCooldown()

		                        game.SetComponentImmediate<ProjectM.AbilityCooldownState>()
		                    endif
                            
		                    return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_SetAbilityCooldownOnGameplayEvent/Server
	static System.Boolean TryGetGroupSlots(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self, Unity.Entities.DynamicBuffer`1<ProjectM.AbilityGroupSlotBuffer>& result)

		System.Boolean boolean = game.TryGetBuffer<ProjectM.AbilityGroupSlotBuffer>()

		if (boolean == False)

		    System.Boolean boolean2 = game.TryGetBuffer<ProjectM.AbilityGroupSlotBuffer>()

		    if (boolean2 != False)

		        System.Boolean boolean3 = game.TryGetBuffer<ProjectM.AbilityGroupSlotBuffer>()

		        if (boolean3 != False)
                    goto INSN_181CECE01
                endif
		    endif
            
		    ulong local7 = 0
		    result.m_Buffer = local7
		    result. = local7
		    return local7
		endif
        
		return True



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_SetAbilityCooldownOnGameplayEvent/Server
	System.Void .ctor()

		base..ctor()
		return


