Type: Server


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_SilverDebuff/Server
	static System.Void Tick(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)
		ulong local2 = 0

		System.Boolean boolean = game.TryGetComponent<ProjectM.Buff>()

		if (boolean != False)

		    ProjectM.UnitStats component = game.GetComponent<ProjectM.UnitStats>(local2) //(Entity entity)

		    if (component != 0)

		        ProjectM.ResistanceData component2 = game.GetComponent<ProjectM.UnitStats>(local2) //(Entity entity)

		        if (component2 != 0)
		            System.Single fireResistance_DamageReductionPerRating = component2.FireResistance_DamageReductionPerRating
		            game. = constant19
		              = component2.
		            game. = fireResistance_DamageReductionPerRating
		              = component2.
		            game. = constant19
		              = component2.
		            game. = fireResistance_DamageReductionPerRating
		              = component2.
		            game. = constant19
		              = component2.
		            game. = fireResistance_DamageReductionPerRating
		              = component2.
		            game. = constant19
		            game. = fireResistance_DamageReductionPerRating

		            if (component2 == 0)
		                System.Single fireResistance_DamageReductionPerRating2 = component2.FireResistance_DamageReductionPerRating
		                game.DependenciesInitialized = constant20
		                System.Single holyResistance_DamageReductionPerRating = component2.HolyResistance_DamageReductionPerRating
		                game. = fireResistance_DamageReductionPerRating2
		                  = component2.
		                game. = holyResistance_DamageReductionPerRating
		                  = component2.
		                game. = fireResistance_DamageReductionPerRating2
		                  = component2.
		                  = component2.
		                game. = holyResistance_DamageReductionPerRating
		                game. = fireResistance_DamageReductionPerRating2
		                game. = component2

		                ProjectM.ResistanceData component3 = game.GetComponent<ProjectM.ResistanceData>()

		                System.Single silverCarryStackValueAbsorbed = ProjectM.ResistanceHelper.GetSilverCarryStackValueAbsorbed()
		                local2 -= component3

		                if (local2 <= 0)
                            goto INSN_181CEC1CB
                        endif

		                ProjectM.Gameplay.Scripting.Script_SilverDebuff_DataServer component4 = .GetComponent<ProjectM.Gameplay.Scripting.Script_SilverDebuff_DataServer>()
		                  = component4.
		                  = component4.
		                  = component4.
		                  = component4.
		                  = component4.
		                  = component4.
		                ulong local16 = 0
		                  =  * .

		                game.DealDamage()

		                INSN_181CEC1CB:
		            endif
                    
		            return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_SilverDebuff/Server
	System.Void .ctor()

		base..ctor()
		return


