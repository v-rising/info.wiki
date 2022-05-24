Type: Server


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Buff_ModifyDynamicCollision/Server
	static System.Void ApplyModifications(ProjectM.Scripting.ServerGameManager& game, ProjectM.DynamicCollisionSettings& settings, ProjectM.Gameplay.Scripting.Script_Buff_ModifyDynamicCollision_DataServer/Modifications& mods, ProjectM.Gameplay.Scripting.Script_Buff_ModifyDynamicCollision_DataServer& data, ProjectM.Scripting.SelfServer self, Unity.Entities.Entity target)
		System.Single hardness = data.Hardness
		ulong local7 = 0
		ulong local8 = 0
		  = settings.

		System.Single single = .ApplyModification<System.Single, ProjectM.ModifiableFloat>()
		settings. = 0
		System.Single pushStrengthMin = data.PushStrengthMin
		System.UInt16 _Identifier = settings.PushStrengthMin._Identifier

		System.Single single2 = .ApplyModification<System.Single, ProjectM.ModifiableFloat>()
		  = _Identifier.
		settings.PushStrengthMin._Identifier = _Identifier
		System.Single pushStrengthMax = data.PushStrengthMax
		System.UInt16 _Identifier2 = settings.PushStrengthMax._Identifier

		System.Single single3 = .ApplyModification<System.Single, ProjectM.ModifiableFloat>()
		  = _Identifier2.
		settings.PushStrengthMax._Identifier = _Identifier2
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Buff_ModifyDynamicCollision/Server
	static System.Void RemoveModifications(ProjectM.Scripting.ServerGameManager& game, ProjectM.DynamicCollisionSettings& settings, ProjectM.Gameplay.Scripting.Script_Buff_ModifyDynamicCollision_DataServer/Modifications& mods, ProjectM.Gameplay.Scripting.Script_Buff_ModifyDynamicCollision_DataServer& data, Unity.Entities.Entity target)

		[instruction error - managed method being called is null]

		if ( == 0)

		    System.Boolean boolean = game.RemoveModification<ProjectM.ModifiableFloat>()
		endif
        

		[instruction error - managed method being called is null]

		if ( != 0)
            goto INSN_181903BE7
        endif

		System.Boolean boolean2 = game.RemoveModification<ProjectM.ModifiableFloat>()

		INSN_181903BE7:

		[instruction error - managed method being called is null]

		if (boolean2 != False)
            goto INSN_181903C17
        endif

		System.Boolean boolean3 = game.RemoveModification<ProjectM.ModifiableFloat>()

		INSN_181903C17:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Buff_ModifyDynamicCollision/Server
	static System.Void Spawn(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)
		System.Int32 108 = 108

		ProjectM.Gameplay.Scripting.Script_Buff_ModifyDynamicCollision_DataServer component = .GetComponent<ProjectM.Gameplay.Scripting.Script_Buff_ModifyDynamicCollision_DataServer>()
		ProjectM.Gameplay.Scripting.Script_Buff_ModifyDynamicCollision_DataServer/Modifications againstPlayerMods = component.AgainstPlayerMods

		ProjectM.Buff component2 = .GetComponent<ProjectM.Buff>()

		game.SetComponentImmediate<ProjectM.Gameplay.Scripting.Script_Buff_ModifyDynamicCollision_DataServer>()

		if (component2 != 0)

		    if (local4 > 1)

		        ProjectM.Gameplay.Scripting.Script_Buff_ModifyDynamicCollision/Server.ApplyModifications()
		    endif
            

		    if (local4 <= 2)
                goto INSN_18190A513
            endif

		    ProjectM.Gameplay.Scripting.Script_Buff_ModifyDynamicCollision/Server.ApplyModifications()

		    INSN_18190A513:

		    game.SetComponentImmediate<ProjectM.Gameplay.Scripting.Script_Buff_ModifyDynamicCollision_DataServer>()

		    game.SetComponentImmediate<ProjectM.DynamicCollision>()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Buff_ModifyDynamicCollision/Server
	static System.Void Destroy(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)

		if (constant2 == 0)
		endif
        
		System.Int32 108 = 108

		ProjectM.Gameplay.Scripting.Script_Buff_ModifyDynamicCollision_DataServer component = .GetComponent<ProjectM.Gameplay.Scripting.Script_Buff_ModifyDynamicCollision_DataServer>()
		ProjectM.Gameplay.Scripting.Script_Buff_ModifyDynamicCollision_DataServer/Modifications againstPlayerMods = component.AgainstPlayerMods

		ProjectM.Buff component2 = .GetComponent<ProjectM.Buff>()

		game.SetComponentImmediate<ProjectM.Gameplay.Scripting.Script_Buff_ModifyDynamicCollision_DataServer>()

		if (component2 == 0)
            goto INSN_1818FE3D0
        endif

		ProjectM.Gameplay.Scripting.Script_Buff_ModifyDynamicCollision/Server.RemoveModifications()

		ProjectM.Gameplay.Scripting.Script_Buff_ModifyDynamicCollision/Server.RemoveModifications()

		game.SetComponentImmediate<ProjectM.Gameplay.Scripting.Script_Buff_ModifyDynamicCollision_DataServer>()

		game.SetComponentImmediate<ProjectM.DynamicCollision>()

		INSN_1818FE3D0:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Buff_ModifyDynamicCollision/Server
	System.Void .ctor()

		base..ctor()
		return


