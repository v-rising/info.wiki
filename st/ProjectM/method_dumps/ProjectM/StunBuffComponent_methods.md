Type: StunBuffComponent


	Generated Pseudocode:

	Declaring Type: ProjectM.StunBuffComponent
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ulong local4 = 0

		System.Boolean boolean = .AddComponentData<ProjectM.MovementImpairBuff>(entity, local4) //(Entity entity, T componentData)
		ulong local6 = 0

		System.Boolean boolean2 = .AddComponentData<ProjectM.RotationImpairBuff>(entity, local6) //(Entity entity, T componentData)
		ulong local8 = 0

		System.Boolean boolean3 = .AddComponentData<ProjectM.AbilityCastImpairBuff>(entity, local8) //(Entity entity, T componentData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.StunBuffComponent
	System.Void .ctor()

		base..ctor()
		return


