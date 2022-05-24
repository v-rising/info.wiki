Type: Script_MultiShot_Cast


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_MultiShot_Cast
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ProjectM.PrefabGuidComponent projectileComponent = this.ProjectileComponent
		ulong local6 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(projectileComponent, local6) //(Object x, Object y)

		if (boolean == False)
		    ProjectM.PrefabGuidComponent projectileComponent2 = this.ProjectileComponent

		    System.Int32 guidHash = projectileComponent2.GuidHash
		    System.Single angle = this.Angle
		    System.Single local12 = angle * 0.017453292
		    System.Int32 count = this.Count

		    System.Boolean boolean2 = .AddComponentData<ProjectM.Gameplay.Scripting.Script_MultiShot_Cast_DataServer>()
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_MultiShot_Cast
	System.Void .ctor()
		this.Count = 3
		this.Angle = 90

		base..ctor()
		return


