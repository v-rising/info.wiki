Type: Client


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_SilverDebuff/Client
	static System.Void Update(ProjectM.Scripting.ClientGameManager& game, ProjectM.Scripting.SelfClient& self)
		ulong local2 = 0

		ProjectM.Gameplay.Scripting.Script_SilverDebuff_DataClient component = .GetComponent<ProjectM.Gameplay.Scripting.Script_SilverDebuff_DataClient>()
		  = component.

		game.SetComponentImmediate<ProjectM.Gameplay.Scripting.Script_SilverDebuff_DataClient>()

		if (component != 0)

		    ProjectM.UnitStats component2 = game.GetComponent<ProjectM.Gameplay.Scripting.Script_SilverDebuff_DataClient>(local2) //(Entity entity)

		    if (component2 != 0)

		        ProjectM.ResistanceData component3 = game.GetComponent<ProjectM.Gameplay.Scripting.Script_SilverDebuff_DataClient>(local2) //(Entity entity)

		        if (component3 != 0)

		            ProjectM.UnitStats component4 = game.GetComponent<ProjectM.UnitStats>()
		            System.Single _Value = component4.PhysicalCriticalStrikeDamage._Value
		            game. = constant23
		            game. = _Value
		            game. = constant23
		            game. = _Value
		            game. = constant23
		            game. = _Value
		            game. = constant23
		            game. = _Value

		            if (component3 == 0)
		                game.DependenciesInitialized = constant23
		                game. = _Value
		                game. = constant23
		                game. = _Value
		                game. = constant23
		                game. = _Value
		                game. = constant24

		                ProjectM.ResistanceData component5 = game.GetComponent<ProjectM.ResistanceData>()

		                System.Single silverCarryStackValueAbsorbed = ProjectM.ResistanceHelper.GetSilverCarryStackValueAbsorbed()
		                local2 -= component5

		                if (local2 <= 0)
                            goto INSN_181CE16F0
                        endif
		                ulong local14 = 0

		                game.PlaySequence()

		                game.SetComponentImmediate<ProjectM.Gameplay.Scripting.Script_SilverDebuff_DataClient>()
		            endif
                    
		            return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_SilverDebuff/Client
	System.Void .ctor()

		base..ctor()
		return


