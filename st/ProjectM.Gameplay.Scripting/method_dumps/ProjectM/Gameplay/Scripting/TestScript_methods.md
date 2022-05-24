Type: TestScript


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.TestScript
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ProjectM.PrefabGuidComponent projectileComponent = this.ProjectileComponent
		ulong local6 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(projectileComponent, local6) //(Object x, Object y)

		if (boolean == False)
		    ProjectM.PrefabGuidComponent projectileComponent2 = this.ProjectileComponent

		    System.Int32 guidHash = projectileComponent2.GuidHash
		    System.Single angle = this.Angle
		    System.Single local12 = angle * 0.017453292
		    System.Single randomOffset = this.RandomOffset
		    System.Single local14 = randomOffset * 0.017453292
		    System.Int32 count = this.Count
		    local12 = local14

		    System.Boolean boolean2 = .AddComponentData<ProjectM.Gameplay.Scripting.TestScript_DataServer>()
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.TestScript
	System.Void .ctor()
		this.Count = 3
		this.Angle = 90
		this.RandomOffset = 10

		base..ctor()
		return


