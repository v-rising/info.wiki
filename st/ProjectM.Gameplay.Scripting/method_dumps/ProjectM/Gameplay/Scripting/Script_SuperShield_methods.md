Type: Script_SuperShield


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_SuperShield
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_SuperShield
	static System.Boolean FilterEntity(ProjectM.Scripting.ServerGameManager& game, Unity.Entities.Entity selfEntity, Unity.Entities.Entity otherEntity, ProjectM.Scripting.HitFilter filter)
		ulong local4 = 0

		if (filter != constant4)

		    [instruction error - managed method being called is null]

		    if (filter != constant5)
                goto INSN_180D45EFE
            endif
		endif
        

		if (filter == constant5)
            goto INSN_180D45E78
        endif

		if (filter != constant6)
            goto INSN_180D45EFA
        endif

		INSN_180D45E78:

		ProjectM.Team component = .GetComponent<ProjectM.Team>()
		  = component.

		ProjectM.Team component2 = .GetComponent<ProjectM.Team>()
		  = component2.

		System.Boolean boolean = .Equals()

		if (boolean == False)
            goto INSN_180D45EF5
        endif

		INSN_180D45EF5:

		if (filter != constant17)
            goto INSN_180D45EFE
        endif

		INSN_180D45EFA:

		INSN_180D45EFE:
		ulong local12 = 0
		return local12



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_SuperShield
	System.Void .ctor()

		base..ctor()
		return


