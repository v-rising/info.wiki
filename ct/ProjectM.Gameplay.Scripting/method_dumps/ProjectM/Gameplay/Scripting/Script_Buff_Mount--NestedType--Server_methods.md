Type: Server


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Buff_Mount/Server
	static System.Void Update(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)

		ProjectM.Buff component = .GetComponent<ProjectM.Buff>()

		ProjectM.AbilityBar_Shared component2 = .GetComponent<ProjectM.AbilityBar_Shared>()

		ProjectM.JumpFromCliffs component3 = .GetComponent<ProjectM.JumpFromCliffs>()
		ProjectM.PrefabGUID jumpUpBuffPrefabGuid = component3.JumpUpBuffPrefabGuid

		ProjectM.KeepMountBuffOnAbilityImpair component4 = game.GetComponent<ProjectM.JumpFromCliffs>()

		if (component4 == 0)
		else

		    ProjectM.KeepMountBuffOnAbilityImpair component5 = game.GetComponent<ProjectM.KeepMountBuffOnAbilityImpair>()
		    ProjectM.ModifiableBool local22 = component5.Value

		    System.Boolean boolean = ProjectM.ModifiableBool.op_Implicit(local22) //(ModifiableBool e)
		endif
        

		if (jumpUpBuffPrefabGuid != 0)
            goto INSN_183457E7E
        endif

		if (boolean != False)
            goto INSN_183457E7E
        endif

		System.Boolean boolean2 = ProjectM.ModifiableBool.op_Implicit()

		if (boolean2 != False)
            goto INSN_183457E7E
        endif

		game.Destroy()

		INSN_183457E7E:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Buff_Mount/Server
	static System.Void Destroy(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)

		ProjectM.Buff component = .GetComponent<ProjectM.Buff>()

		Unity.Transforms.Translation component2 = .GetComponent<Unity.Transforms.Translation>()
		  = component2.

		ProjectM.SpellTarget component3 = .GetComponent<ProjectM.SpellTarget>()
		System.Boolean isInteractableSpell = component3.IsInteractableSpell

		ProjectM.SpawnTransform component4 = .GetComponent<ProjectM.SpawnTransform>()
		  = component4.

		game.SetComponentImmediate<ProjectM.SpawnTransform>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Buff_Mount/Server
	System.Void .ctor()

		base..ctor()
		return


