Type: Server


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_AbilityChargeBuff/Server
	static System.Void Update(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)
		ulong local2 = 0

		game.SetComponentImmediate<ProjectM.Gameplay.Scripting.AbilityChargeBuff_DataShared>()

		if (local2 != 0)

		    game.SetComponentImmediate<ProjectM.Gameplay.Scripting.AbilityChargeBuff_DataShared>()

		    if (local2 != 0)

		        game.SetComponentImmediate<ProjectM.Gameplay.Scripting.AbilityChargeBuff_DataShared>()

		        if (local2 != 0)

		            game.SetComponentImmediate<ProjectM.Gameplay.Scripting.AbilityChargeBuff_DataShared>()

		            if (local2 != 0)
		                ulong local4 = 0
		                ulong local5 = 0

		                System.Int32 length = .Length

		                if (length > 0)

		                    T item = .Item
		                      = .

		                    if (item == local2)

		                        .set_Item(local5, local5) //(Int32 index, T value)
		                    endif
                            
		                    local5 += 1

		                    System.Int32 length2 = .Length

		                    if (local4 == 0)
                                goto INSN_18251C0C5
                            endif

		                    [instruction error - managed method being called is null]

		                    if (local4 != 0)
                                goto INSN_18251C033
                            endif

		                    if (length2 == 0)
                                goto INSN_18251C064
                            endif

		                    ProjectM.ModificationId modificationId = game.ModifyAbilityGroupOnSlot()

		                    INSN_18251C033:

		                    if (modificationId != 0)
                                goto INSN_18251C064
                            endif

		                    game.RemoveAbilityGroupModificationOnSlot()
		                    ulong local16 = 0

		                    INSN_18251C064:

		                    if (modificationId != 0)
                                goto INSN_18251C07F
                            endif

		                    INSN_18251C07F:

		                    game.SetComponentImmediate<ProjectM.Gameplay.Scripting.AbilityChargeBuff_DataServer>()

		                    game.SetComponentImmediate<ProjectM.Gameplay.Scripting.AbilityChargeBuff_DataShared>()
		                endif
                        
		            endif
                    
		            return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_AbilityChargeBuff/Server
	static System.Void Destroy(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)
		ulong local2 = 0

		System.Boolean boolean = game.TryGetComponent<ProjectM.Gameplay.Scripting.AbilityChargeBuff_DataServer>()

		if (boolean != False)

		    System.Boolean boolean2 = game.TryGetComponent<ProjectM.Buff>()

		    if (boolean2 != False)

		        if (local2 != 0)

		            game.RemoveAbilityGroupModificationOnSlot(local2, local2, local2) //(Entity character, Int32 abilitySlot, ModificationId modificationId)
		        endif
                
		        return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_AbilityChargeBuff/Server
	System.Void .ctor()

		base..ctor()
		return


