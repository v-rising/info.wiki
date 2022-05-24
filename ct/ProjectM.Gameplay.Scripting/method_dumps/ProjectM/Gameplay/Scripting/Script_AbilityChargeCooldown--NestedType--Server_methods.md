Type: Server


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_AbilityChargeCooldown/Server
	static System.Void Update(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)
		ulong local2 = 0

		Unity.Entities.DynamicBuffer`1<ProjectM.Gameplay.Scripting.AbilityChargeCooldowns> buffer = .GetBuffer<ProjectM.Gameplay.Scripting.AbilityChargeCooldowns>()
		ulong local4 = 0

		System.Int32 length = .Length

		if (length > 0)
		    ulong local7 = 0

		    T item = .Item
		      = .

		    [instruction error - managed method being called is null]

		    if (item == 0)

		        if (local7 > constant17)
		        endif
                
		    endif
            

		    .set_Item()
		    local4 += 1

		    System.Int32 length2 = .Length
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_AbilityChargeCooldown/Server
	static System.Void OnCastFinished(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self, ProjectM.AbilityCastEndedData& data)

		ProjectM.Gameplay.Scripting.Script_AbilityChargeCooldown/Server.ResetCooldown(game, self, data) //(ServerGameManager& game, SelfServer& self, AbilityCastEndedData& data)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_AbilityChargeCooldown/Server
	static System.Void ResetCooldown(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self, ProjectM.AbilityCastEndedData& data)
		ulong local4 = 0

		Unity.Entities.DynamicBuffer`1<ProjectM.Gameplay.Scripting.AbilityChargeCooldowns> buffer = .GetBuffer<ProjectM.Gameplay.Scripting.AbilityChargeCooldowns>()

		System.Int32 length = .Length

		if (length > 0)
		    ulong local7 = 0

		    T item = .Item
		    Unity.Entities.Entity abilityGroup = data.AbilityGroup
		      = .

		    System.Boolean boolean = game.TryGetComponent<ProjectM.PrefabGUID>(abilityGroup, local4) //(Entity entity, T& component)

		    if (boolean != False)

		        if (boolean != False)

		            if (data.SlotIndex != self)
                        goto INSN_182519623
                    endif

		            [instruction error - managed method being called is null]

		            if (self == 0)
                        goto INSN_182519623
                    endif
		            Unity.Entities.Entity abilityGroup2 = data.AbilityGroup

		            System.Boolean boolean2 = game.HasComponent<ProjectM.Gameplay.Scripting.AbilityChargeResetOnUse>(abilityGroup2) //(Entity entity)

		            if (boolean2 == False)
                        goto INSN_182519669
                    endif
		        else
		            ulong local14 = 0

		            [instruction error - managed method being called is null]

		            if (boolean != False)
                        goto INSN_182519669
                    endif

		            if (constant17 > local7)
                        goto INSN_182519669
                    endif
		        endif
                

		        if (data.SlotIndex != self)
                    goto INSN_182519669
                endif

		        if (data.WasInterrupted != False)
                    goto INSN_182519669
                endif

		        game.set_Item(local4, local14) //(Int32 index, T value)
		    endif
            
		    local4 += 1

		    System.Int32 length2 = game.Length
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_AbilityChargeCooldown/Server
	System.Void .ctor()

		base.OnCreateForCompiler()
		return


