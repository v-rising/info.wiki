Type: Server


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Buff_TrueForm/Server
	static System.Void Spawn(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)
		ulong local2 = 0
		System.Int32 88 = 88

		game.SetComponentImmediate<ProjectM.Gameplay.Scripting.Script_Buff_TrueForm_DataServer>()

		if (local2 != 0)

		    game.SetComponentImmediate<ProjectM.Gameplay.Scripting.Script_Buff_TrueForm_DataServer>()

		    if (local2 != 0)

		        ProjectM.Gameplay.Scripting.Script_Buff_TrueForm_DataServer component = game.GetComponent<ProjectM.Gameplay.Scripting.Script_Buff_TrueForm_DataServer>()

		        System.Boolean boolean = game.ApplyModification<System.Boolean, ProjectM.ModifiableBool>()

		        game.SetComponentImmediate<ProjectM.Blood>()

		        game.SetComponentImmediate<ProjectM.Gameplay.Scripting.Script_Buff_TrueForm_DataServer>()
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Buff_TrueForm/Server
	static System.Void Destroy(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)

		if (constant1 == 0)
		endif
        
		ulong local2 = 0
		System.Int32 88 = 88

		game.SetComponentImmediate<ProjectM.Gameplay.Scripting.Script_Buff_TrueForm_DataServer>()

		if (local2 == 0)
            goto INSN_1818FFDFE
        endif

		game.SetComponentImmediate<ProjectM.Gameplay.Scripting.Script_Buff_TrueForm_DataServer>()

		if (local2 == 0)
            goto INSN_1818FFDFE
        endif

		ProjectM.Gameplay.Scripting.Script_Buff_TrueForm_DataServer component = game.GetComponent<ProjectM.Gameplay.Scripting.Script_Buff_TrueForm_DataServer>()
		ProjectM.ModificationId local5 = component.TrueFormModificationId
		System.Int32 local6 = local5.Id

		System.Boolean boolean = game.RemoveModification<ProjectM.ModifiableBool>()

		game.SetComponentImmediate<ProjectM.Blood>()
		System.Int32 local14 = local5.Id

		game.SetComponentImmediate<ProjectM.Gameplay.Scripting.Script_Buff_TrueForm_DataServer>()

		INSN_1818FFDFE:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Buff_TrueForm/Server
	System.Void .ctor()

		base..ctor()
		return


