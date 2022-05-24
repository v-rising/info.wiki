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
                goto INSN_18251686E
            endif
		endif
        

		if (filter == constant5)
            goto INSN_1825167E8
        endif

		if (filter != constant6)
            goto INSN_18251686A
        endif

		INSN_1825167E8:

		ProjectM.Team component = .GetComponent<ProjectM.Team>()
		  = component.

		ProjectM.Team component2 = .GetComponent<ProjectM.Team>()
		  = component2.

		System.Boolean boolean = .Equals()

		if (boolean == False)
            goto INSN_182516865
        endif

		INSN_182516865:

		if (filter != constant17)
            goto INSN_18251686E
        endif

		INSN_18251686A:

		INSN_18251686E:
		ulong local12 = 0
		return local12



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_SuperShield
	System.Void .ctor()

		base..ctor()
		return


