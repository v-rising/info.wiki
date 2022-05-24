Type: Server


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Buff_PvPProtection/Server
	static System.Void Spawn(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)

		ProjectM.Gameplay.Scripting.Script_Buff_PvPProtection_DataShared component = game.GetComponent<ProjectM.Gameplay.Scripting.Script_Buff_PvPProtection_DataShared>()

		Unity.Entities.Entity owner = game.GetOwner()
		  = owner.
		  = owner.
		  = owner.
		  = owner.
		  = owner.
		  = owner.
		  = owner.
		  = owner.
		  = owner.
		  = owner.
		  = owner.
		  = owner.
		  = owner.
		  = owner.
		  = owner.
		  = owner.
		  = owner.
		  = owner.
		  = owner.
		  = owner.
		  = owner.
		  = owner.
		  = owner.
		  = owner.
		  = owner.
		  = owner.

		System.Boolean boolean = game.ApplyModification<System.Boolean, ProjectM.ModifiableBool>()

		game.SetComponentImmediate<ProjectM.Gameplay.Scripting.Script_Buff_PvPProtection_DataShared>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Buff_PvPProtection/Server
	static System.Void Destroy(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)
		. = 18446744073709551614
		ulong local4 = 0
		ulong local5 = 0

		ProjectM.Gameplay.Scripting.Script_Buff_PvPProtection_DataShared component = game.GetComponent<ProjectM.Gameplay.Scripting.Script_Buff_PvPProtection_DataShared>()
		ProjectM.ModificationId local7 = component.ModificationId

		Unity.Entities.Entity owner = game.GetOwner()
		  = owner.
		  = owner.
		  = owner.
		  = owner.
		  = owner.
		  = owner.
		  = owner.
		  = owner.
		  = owner.
		  = owner.
		  = owner.
		  = owner.
		  = owner.
		System.Int32 local12 = local7.Id

		System.Boolean boolean = game.RemoveModification<ProjectM.ModifiableBool>()
		System.Int32 local14 = local7.Id

		game.SetComponentImmediate<ProjectM.Gameplay.Scripting.Script_Buff_PvPProtection_DataShared>()
		ProjectM.TeamCheckerMain _TeamChecker = game._TeamChecker
		Unity.Collections.NativeList`1<Unity.Entities.Entity> _TeamsChecked = game._TeamChecker._TeamsChecked

		System.Boolean boolean2 = .HasTeam(owner) //(Entity entity)

		if (boolean2 != False)

		    ProjectM.Team team = .GetTeam()
		      = team.

		    ..ctor()

		    .GetAlliedUsers()

		    System.Int32 length = .Length

		    if (local5 < length)

		        Unity.Entities.Entity item = .Item

		        game.SetComponentImmediate<ProjectM.UnitStats>(item, local4) //(Entity entity, T component)

		        if (item != 0)
		            ulong local25 = 0

		            [instruction error - managed method being called is null]

		            [instruction error - managed method being called is null]

		            if (item != 0)

		                [instruction error - managed method being called is null]

		                if (item != 0)

		                    ProjectM.PrefabGUID component2 = game.GetComponent<ProjectM.PrefabGUID>()
		                    System.Int32 local29 = component2.GuidHash

		                    System.Boolean boolean3 = game.TryGetBuff()

		                    if (boolean3 != False)

		                        game.Destroy(local5) //(Entity entity)
		                    endif
                            
		                    local5 += 1
		                endif
                        

		                .Dispose()

		                if (local32 != 0)
                            goto INSN_183449045
                        endif
		            endif
                    
		            return

		            INSN_183449045:



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Buff_PvPProtection/Server
	System.Void .ctor()

		base..ctor()
		return


