Type: Server


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Unholy_RaiseDead/Server
	static System.Void Destroy(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)
		ulong local2 = 0
		ulong local5 = 0

		ProjectM.Gameplay.Scripting.Script_Unholy_RaiseDead_DataServer component = .GetComponent<ProjectM.Gameplay.Scripting.Script_Unholy_RaiseDead_DataServer>()
		ProjectM.PrefabGUID unitType = component.UnitType

		game.SetComponentImmediate<ProjectM.UnitStats>()

		if (component != 0)

		    game.SetComponentImmediate<ProjectM.UnitStats>()

		    if (component != 0)

		        game.SetComponentImmediate<ProjectM.UnitStats>()

		        if (component != 0)
		            System.Int32 local12 = unitType.GuidHash

		            Unity.Entities.Entity entity = game.InstantiateEntityImmediate()

		            game.SetComponentImmediate<ProjectM.UnitStats>(entity, local5) //(Entity entity, T component)

		            if (entity != 0)

		                game.SetComponentImmediate<ProjectM.UnitStats>()

		                if (local5 != 0)
		                else
		                endif
                        

		                game.SetComponentImmediate<Unity.Transforms.Translation>()
		            endif
                    

		            game.SetComponentImmediate<Unity.Transforms.Translation>(entity, local5) //(Entity entity, T component)

		            if (entity == 0)
                        goto INSN_1837862EC
                    endif

		            game.SetComponentImmediate<ProjectM.LastTranslation>()

		            INSN_1837862EC:

		            game.SetComponentImmediate<ProjectM.LastTranslation>()

		            if (local5 == 0)
                        goto INSN_183786329
                    endif

		            game.SetComponentImmediate<ProjectM.EntityOwner>()

		            INSN_183786329:

		            game.SetComponentImmediate<ProjectM.EntityOwner>(entity, local5) //(Entity entity, T component)

		            if (local5 == 0)
                        goto INSN_1837863B0
                    endif

		            [instruction error - managed method being called is null]

		            game.SetComponentImmediate<ProjectM.Health>(entity, local5) //(Entity entity, T component)

		            INSN_1837863B0:

		            game.SetComponentImmediate<ProjectM.Health>(entity, local5) //(Entity entity, T component)

		            if (local5 == 0)
                        goto INSN_1837864C2
                    endif

		            [instruction error - managed method being called is null]
		              = local5.
		            System.Int32 128 = 128

		            if (local5 != 0)
                        goto INSN_183786420
                    endif

		            game.SetComponentImmediate<ProjectM.UnitStats>(entity, local5) //(Entity entity, T component)

		            INSN_1837864C2:

		            game.SetComponentImmediate<ProjectM.UnitStats>(entity, local2) //(Entity entity, T component)

		            if (128 == 0)
                        goto INSN_183786516
                    endif

		            game.SetComponentImmediate<ProjectM.UnitStats>(entity, local2) //(Entity entity, T component)

		            if (128 == 0)
                        goto INSN_183786516
                    endif

		            INSN_183786516:

		            game.SetComponentImmediate<ProjectM.UnitStats>()

		            if (128 == 0)
                        goto INSN_18378654A
                    endif

		            game.SetComponentImmediate<ProjectM.UnitStats>()
		        endif
                
		        return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Unholy_RaiseDead/Server
	System.Void .ctor()

		base..ctor()
		return


