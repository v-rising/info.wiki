Type: Server


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_IgniteDebuff/Server
	static System.Void Update(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)

		ProjectM.Gameplay.Scripting.Script_IgniteDebuff_DataServer component = .GetComponent<ProjectM.Gameplay.Scripting.Script_IgniteDebuff_DataServer>()

		ProjectM.Age component2 = game.GetComponent<ProjectM.Age>()

		ProjectM.LifeTime component3 = game.GetComponent<ProjectM.LifeTime>()

		if ( > )

		    ProjectM.Buff component4 = .GetComponent<ProjectM.Buff>()

		    ProjectM.Health component5 = .GetComponent<ProjectM.Health>()
		    ulong local11 = 0

		    game.SetComponentImmediate<ProjectM.Gameplay.Scripting.Script_IgniteDebuff_DataServer>()
		    ulong local13 = 0

		    if (component5 != 0)
		        System.Int32 3 = 3
		        ProjectM.ModifiableFloat maxHealth = component5.MaxHealth
		        game. = constant37
		          = component5.
		        game. = maxHealth
		          = component5.
		        game. = constant37
		          = component5.
		        game. = maxHealth
		          = component5.
		        game. = constant37
		          = component5.
		        game. = maxHealth
		          = component5.
		        game. = constant37
		        game. = maxHealth

		        if (component5 == 0)
		            ProjectM.ModifiableFloat maxHealth2 = component5.MaxHealth
		            game.DependenciesInitialized = constant38
		              = component5.
		            game. = maxHealth2
		              = component5.
		            game. = constant38
		              = component5.
		            game. = maxHealth2
		              = component5.
		              = component5.
		            game. = constant38
		            game. = maxHealth2
		            game. = component5

		            Unity.Transforms.Translation component6 = game.GetComponent<Unity.Transforms.Translation>()
		              = component6.
		            ulong local17 = 0

		            Unity.Mathematics.Random random = ProjectM.RandomHelper.Create()

		            System.Single igniteExtinguishChance = ProjectM.ResistanceHelper.GetIgniteExtinguishChance()

		            game.CreateScrollingCombatText()
		        endif
                

		        if (local11 != 0)
                    goto INSN_183456F55
                endif

		        game.SetComponentImmediate<ProjectM.Gameplay.Scripting.Script_IgniteDebuff_DataServer>()

		        if (component5 == 0)
                    goto INSN_183456F55
                endif

		        if (component5 != 0)
                    goto INSN_183456F55
                endif

		        if (component5 != 6)
                    goto INSN_183456EC1
                endif

		        ProjectM.EntityTypeModifiers default = ProjectM.EntityTypeModifiers.Default
		          =  * .

		        INSN_183456EC1:

		        ProjectM.EntityTypeModifiers default2 = ProjectM.EntityTypeModifiers.Default
		          =  * .
		        System.Single wood = default2.Wood
		        ulong local35 = 0

		        game.DealDamage()

		        INSN_183456F55:

		        game.SetComponentImmediate<ProjectM.Gameplay.Scripting.Script_IgniteDebuff_DataServer>()
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_IgniteDebuff/Server
	System.Void .ctor()

		base..ctor()
		return


