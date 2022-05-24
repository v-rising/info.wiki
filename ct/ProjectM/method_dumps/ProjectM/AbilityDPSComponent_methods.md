Type: AbilityDPSComponent


	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityDPSComponent
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ProjectM.DamageModifierSettings damageModifierSettings = this.DamageModifierSettings
		ulong local6 = 0
		ulong local7 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(damageModifierSettings, local7) //(Object x, Object y)

		if (boolean == False)
		    ProjectM.DamageModifierSettings damageModifierSettings2 = this.DamageModifierSettings
		else

		    ProjectM.EntityTypeModifiers default = ProjectM.EntityTypeModifiers.Default
		endif
        

		System.Boolean boolean2 = damageModifierSettings.AddComponentData<ProjectM.AbilityDPS>(entity, local6) //(Entity entity, T componentData)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityDPSComponent
	System.Void .ctor()
		this.DPSWeight = 1

		base..ctor()
		return


