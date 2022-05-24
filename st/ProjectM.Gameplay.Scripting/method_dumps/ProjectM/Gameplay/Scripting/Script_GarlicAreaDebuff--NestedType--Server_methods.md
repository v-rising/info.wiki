Type: Server


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_GarlicAreaDebuff/Server
	static System.Void Update(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)

		ProjectM.Gameplay.Scripting.Script_GarlicAreaDebuff_DataServer component = .GetComponent<ProjectM.Gameplay.Scripting.Script_GarlicAreaDebuff_DataServer>()
		System.Single timer = component.Timer

		ProjectM.Gameplay.Scripting.Script_GarlicAreaDebuff_DataShared component2 = game.GetComponent<ProjectM.Gameplay.Scripting.Script_GarlicAreaDebuff_DataShared>()

		game.SetComponentImmediate<ProjectM.Gameplay.Scripting.Script_GarlicAreaDebuff_DataShared>()

		if (component2 == 0)

		    if ( <= timer)
                goto INSN_18190CA0E
            endif

		    game.SetComponentImmediate<ProjectM.Gameplay.Scripting.Script_GarlicAreaDebuff_DataServer>()
		else

		    if (constant16 <= timer)

		        INSN_18190CA0E:

		        ProjectM.Buff component3 = game.GetComponent<ProjectM.Buff>()

		        ProjectM.ResistanceData component4 = game.GetComponent<ProjectM.ResistanceData>()
		        System.Single fireResistance_DamageReductionPerRating = component4.FireResistance_DamageReductionPerRating
		        game. = constant28
		          = component4.
		        game. = fireResistance_DamageReductionPerRating
		          = component4.
		        game. = constant28
		          = component4.
		        game. = fireResistance_DamageReductionPerRating
		          = component4.
		        game. = constant28
		          = component4.
		        game. = fireResistance_DamageReductionPerRating
		          = component4.
		        game. = constant28
		        game. = fireResistance_DamageReductionPerRating

		        if (constant16 != timer)
                    goto INSN_18190CAB0
                endif
		        System.Single fireResistance_DamageReductionPerRating2 = component4.FireResistance_DamageReductionPerRating
		        game.DependenciesInitialized = constant29
		        System.Single holyResistance_DamageReductionPerRating = component4.HolyResistance_DamageReductionPerRating
		        game. = fireResistance_DamageReductionPerRating2
		          = component4.
		        game. = holyResistance_DamageReductionPerRating
		          = component4.
		        game. = fireResistance_DamageReductionPerRating2
		          = component4.
		          = component4.
		        game. = holyResistance_DamageReductionPerRating
		        game. = fireResistance_DamageReductionPerRating2
		        game. = component4

		        ProjectM.Dead component5 = game.GetComponent<ProjectM.UnitStats>()

		        if (component5 != 0)
                    goto INSN_18190CDFE
                endif

		        System.Single garlicExposureTimeModifier = ProjectM.ResistanceHelper.GetGarlicExposureTimeModifier()

		        if (component2 == 0)
                    goto INSN_18190CBDC
                endif

		        INSN_18190CBDC:
		          = garlicExposureTimeModifier * .

		        System.Single garlicReducedMaxStacks = ProjectM.ResistanceHelper.GetGarlicReducedMaxStacks()
		        garlicReducedMaxStacks = garlicExposureTimeModifier
		         -= component5

		        [instruction error - managed method being called is null]

		        if (component5 != 0)
                    goto INSN_18190CC43
                endif

		        if (garlicExposureTimeModifier <= timer)
                    goto INSN_18190CC46
                endif

		        INSN_18190CC43:
		        garlicExposureTimeModifier = timer

		        INSN_18190CC46:
		        garlicReducedMaxStacks = garlicExposureTimeModifier

		        [instruction error - managed method being called is null]
		        ulong local20 = 0

		        if (component5 != 0)
                    goto INSN_18190CC5C
                endif

		        if (local20 <= garlicExposureTimeModifier)
                    goto INSN_18190CC5F
                endif

		        INSN_18190CC5C:
		        ulong local21 = 0

		        INSN_18190CC5F:

		        if (constant35 == 0)
                    goto INSN_18190CD96
                endif

		        if (constant35 <= 0)
                    goto INSN_18190CD96
                endif

		        game.SetComponentImmediate<ProjectM.Buff>()
		        ulong local24 = 0

		        game.CreateStacksIncreaseEvent()

		        if (component2 == 0)
                    goto INSN_18190CDA4
                endif

		        ProjectM.EntityTypeModifiers default = ProjectM.EntityTypeModifiers.Default
		        System.Single wood = default.Wood
		        System.Single vBlood = default.VBlood
		        vBlood = wood

		        game.DealDamage()

		        INSN_18190CD96:

		        game.Destroy()

		        INSN_18190CDA4:

		        game.SetComponentImmediate<ProjectM.Gameplay.Scripting.Script_GarlicAreaDebuff_DataServer>()

		        INSN_18190CDFE:
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_GarlicAreaDebuff/Server
	System.Void .ctor()

		base..ctor()
		return


