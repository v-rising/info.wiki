Type: Server


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_PassiveRegen/Server
	static System.Void OnTick(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self, ProjectM.GameplayEvent& gameplayEvent)

		Unity.Entities.Entity owner = game.GetOwner()

		ProjectM.Buff component = .GetComponent<ProjectM.Buff>()

		ProjectM.UnitStats component2 = game.GetComponent<ProjectM.Buff>()

		if (component2 != 0)

		    ProjectM.Health component3 = game.GetComponent<ProjectM.Buff>()

		    if (component3 != 0)

		        ProjectM.Blood component4 = game.GetComponent<ProjectM.Buff>()

		        if (component4 != 0)
		              = component4.
		              = component4.
		              = component4.
		              = component4.
		              = component4.
		              = component4.

		            if (component4 == 0)
		                  = component4.

		                ProjectM.Health component5 = .GetComponent<ProjectM.Health>()
		                ProjectM.ModifiableFloat maxHealth = component5.MaxHealth

		                ProjectM.Blood component6 = .GetComponent<ProjectM.Blood>()
		                ulong local21 = 0

		                if (local21 >= constant30)
                            goto INSN_1819031A0
                        endif
		                  =  * .

		                game.DealHealing()
		            endif
                    
		            return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_PassiveRegen/Server
	System.Void .ctor()

		base..ctor()
		return


