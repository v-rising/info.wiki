Type: AllowJumpFromCliffsBuffComponent


	Generated Pseudocode:

	Declaring Type: ProjectM.AllowJumpFromCliffsBuffComponent
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ulong local4 = 0
		System.Boolean allowJump = this.AllowJump
		System.Int32 modificationPriority = this.ModificationPriority
		ulong local7 = 0
		System.Boolean blockJump = this.BlockJump

		System.Boolean boolean = .AddComponentData<ProjectM.AllowJumpFromCliffsBuff>(entity, local7) //(Entity entity, T componentData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AllowJumpFromCliffsBuffComponent
	System.Void .ctor()
		this.AllowJump = True

		base..ctor()
		return


