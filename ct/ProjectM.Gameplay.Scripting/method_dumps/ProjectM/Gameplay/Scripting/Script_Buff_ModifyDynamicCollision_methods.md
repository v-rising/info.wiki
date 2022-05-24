Type: Script_Buff_ModifyDynamicCollision


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Buff_ModifyDynamicCollision
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ProjectM.Gameplay.Scripting.ModifyDynamicCollisionTargets againstWhat = this.AgainstWhat

		if (this.ModifyHardness != False)
		else
		endif
        

		if (this.ModifyPushStrengthMin == False)
            goto INSN_1825106C8
        endif

		INSN_1825106C8:

		if (this.ModifyPushStrengthMax == False)
            goto INSN_1825106DC
        endif
		System.Single pushStrengthMax = this.PushStrengthMax

		INSN_1825106DC:
		ulong local12 = 0

		System.Boolean boolean = .AddComponentData<ProjectM.Gameplay.Scripting.Script_Buff_ModifyDynamicCollision_DataServer>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Buff_ModifyDynamicCollision
	System.Void .ctor()

		base..ctor()
		return


