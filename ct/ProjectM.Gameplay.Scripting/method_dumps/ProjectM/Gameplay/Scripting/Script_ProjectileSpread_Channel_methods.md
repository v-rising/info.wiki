Type: Script_ProjectileSpread_Channel


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_ProjectileSpread_Channel
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ulong local4 = 0
		ProjectM.PrefabGuidComponent projectileComponent = this.ProjectileComponent
		ulong local7 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(projectileComponent, local7) //(Object x, Object y)

		if (boolean == False)
		    ProjectM.PrefabGuidComponent projectileComponent2 = this.ProjectileComponent

		    System.Int32 guidHash = projectileComponent2.GuidHash
		    System.Single angle = this.Angle
		    System.Single local13 = angle * 0.017453292
		    System.Single customDuration = this.CustomDuration
		    System.Int32 count = this.Count
		    System.Boolean useCustomDuration = this.UseCustomDuration
		    ProjectM.CurveReference curveReference = this.CurveReference

		    System.Boolean boolean2 = .AddComponentData<ProjectM.Gameplay.Scripting.Script_ProjectileSpread_Channel_Data>()
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_ProjectileSpread_Channel
	System.Void .ctor()
		this.Count = 3
		this.Angle = 90

		base..ctor()
		return


