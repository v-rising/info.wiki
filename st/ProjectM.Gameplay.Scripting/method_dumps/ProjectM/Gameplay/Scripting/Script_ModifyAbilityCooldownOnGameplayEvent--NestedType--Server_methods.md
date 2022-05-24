Type: Server


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_ModifyAbilityCooldownOnGameplayEvent/Server
	static System.Void ModifyAbilityCooldownOnGameplayEvent(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self, ProjectM.GameplayEvent& gameplayEvent)
		ulong local3 = 0

		ProjectM.Gameplay.Scripting.Script_ModifyAbilityCooldownOnGameplayEvent_DataServer component = game.GetComponent<ProjectM.Gameplay.Scripting.Script_ModifyAbilityCooldownOnGameplayEvent_DataServer>()

		game.SetComponentImmediate<ProjectM.AbilityCooldownState>()

		if (component == 0)

		    game.SetComponentImmediate<ProjectM.AbilityCooldownState>()

		    if (component != 0)

		        game.SetComponentImmediate<ProjectM.AbilityCooldownState>()

		        if (component != 0)
                    goto INSN_181900E48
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

		            ProjectM.AbilityGroupSlot component2 = game.GetComponent<ProjectM.Gameplay.Scripting.Script_ModifyAbilityCooldownOnGameplayEvent_DataServer>()

		            if (component2 != 0)

		                ProjectM.AbilityGroupSlot component3 = game.GetComponent<ProjectM.AbilityGroupSlot>()

		                Unity.Entities.DynamicBuffer`1<ProjectM.AbilityStateBuffer> buffer = .GetBuffer<ProjectM.AbilityStateBuffer>()

		                T item2 = .Item
		                  = .

		                Unity.Entities.DynamicBuffer`1<ProjectM.AbilityStateBuffer> buffer2 = .GetBuffer<ProjectM.AbilityStateBuffer>()

		                System.Single currentCooldown = .GetCurrentCooldown()
		                ulong local23 = 0

		                if (local23 > currentCooldown)
		                endif
                        

		                if (local23 == currentCooldown)
                            goto INSN_181900F92
                        endif

		                .SetCooldown(currentCooldown, local23) //(Single cooldown, Double serverTime)

		                INSN_181900F92:

		                game.SetComponentImmediate<ProjectM.AbilityCooldownState>()
		            endif
                    
		            return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_ModifyAbilityCooldownOnGameplayEvent/Server
	static System.Boolean TryGetGroupSlots(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self, Unity.Entities.DynamicBuffer`1<ProjectM.AbilityGroupSlotBuffer>& result)

		System.Boolean boolean = game.TryGetBuffer<ProjectM.AbilityGroupSlotBuffer>()

		if (boolean == False)

		    System.Boolean boolean2 = game.TryGetBuffer<ProjectM.AbilityGroupSlotBuffer>()

		    if (boolean2 != False)

		        System.Boolean boolean3 = game.TryGetBuffer<ProjectM.AbilityGroupSlotBuffer>()

		        if (boolean3 != False)
                    goto INSN_18190AE41
                endif
		    endif
            
		    ulong local7 = 0
		    result.m_Buffer = local7
		    result. = local7
		    return local7
		endif
        
		return True



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_ModifyAbilityCooldownOnGameplayEvent/Server
	System.Void .ctor()

		base..ctor()
		return


