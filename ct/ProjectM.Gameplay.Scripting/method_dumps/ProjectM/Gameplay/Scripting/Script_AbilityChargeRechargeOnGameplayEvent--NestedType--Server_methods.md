Type: Server


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_AbilityChargeRechargeOnGameplayEvent/Server
	static System.Void SetAbilityCooldownOnGameplayEvent(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self, ProjectM.GameplayEvent& gameplayEvent)
		ulong local4 = 0

		System.Boolean boolean = game.TryGetBuffer<ProjectM.Gameplay.Scripting.AbilityChargeCooldowns>()

		if (boolean != False)

		    System.Boolean boolean2 = game.TryGetBuffer<ProjectM.Gameplay.Scripting.AbilityChargeCooldowns>()

		    if (boolean2 != False)

		        System.Boolean boolean3 = game.TryGetBuffer<ProjectM.Gameplay.Scripting.AbilityChargeCooldowns>()

		        if (boolean3 != False)

		            System.Int32 length = game.Length

		            if (length > 0)

		                T item = game.Item
		                  = .

		                if (item != 0)

		                    if (item != 1)

		                        if (item == 2)
		                        else
		                              =  * .
		                        else
		                        endif
                                

		                        .set_Item(local4, local4) //(Int32 index, T value)
		                        local4 += 1

		                        System.Int32 length2 = .Length
		                    endif
                            
		                    return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_AbilityChargeRechargeOnGameplayEvent/Server
	System.Void .ctor()

		base..ctor()
		return


