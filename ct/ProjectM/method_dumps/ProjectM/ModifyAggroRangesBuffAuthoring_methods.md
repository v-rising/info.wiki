Type: ModifyAggroRangesBuffAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.ModifyAggroRangesBuffAuthoring
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)

		if (this.ModifyAggroCircleRadius != False)
		else
		endif
        

		if (this.ModifyAggroConeRadius == False)
            goto INSN_1835C7E5C
        endif

		INSN_1835C7E5C:

		if (this.ModifyAlertCircleRadius == False)
            goto INSN_1835C7E72
        endif

		INSN_1835C7E72:

		if (this.ModifyAlertConeRadius == False)
            goto INSN_1835C7E86
        endif
		System.Single alertConeRadiusFactor = this.AlertConeRadiusFactor

		INSN_1835C7E86:

		System.Boolean boolean = .AddComponentData<ProjectM.ModifyAggroRangesBuff>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifyAggroRangesBuffAuthoring
	System.Void .ctor()

		base..ctor()
		return


