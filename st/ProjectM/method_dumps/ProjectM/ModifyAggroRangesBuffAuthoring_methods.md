Type: ModifyAggroRangesBuffAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.ModifyAggroRangesBuffAuthoring
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)

		if (this.ModifyAggroCircleRadius != False)
		else
		endif
        

		if (this.ModifyAggroConeRadius == False)
            goto INSN_184CE9B9C
        endif

		INSN_184CE9B9C:

		if (this.ModifyAlertCircleRadius == False)
            goto INSN_184CE9BB2
        endif

		INSN_184CE9BB2:

		if (this.ModifyAlertConeRadius == False)
            goto INSN_184CE9BC6
        endif
		System.Single alertConeRadiusFactor = this.AlertConeRadiusFactor

		INSN_184CE9BC6:

		System.Boolean boolean = .AddComponentData<ProjectM.ModifyAggroRangesBuff>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifyAggroRangesBuffAuthoring
	System.Void .ctor()

		base..ctor()
		return


