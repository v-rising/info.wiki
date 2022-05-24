Type: Script_LaunchProjectileTowardsTargetOnGameplayEvent


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_LaunchProjectileTowardsTargetOnGameplayEvent
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ProjectM.PrefabGuidComponent projectileComponent = this.ProjectileComponent
		ulong local6 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(projectileComponent, local6) //(Object x, Object y)

		if (boolean == False)
		    ProjectM.PrefabGuidComponent projectileComponent2 = this.ProjectileComponent

		    System.Int32 guidHash = projectileComponent2.GuidHash
		    System.Int32 maxTriggers = this.MaxTriggers

		    System.Boolean boolean2 = .AddComponentData<ProjectM.Gameplay.Scripting.LaunchProjectileTowardsTargetOnGameplayEvent_DataServer>()
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_LaunchProjectileTowardsTargetOnGameplayEvent
	System.Void .ctor()

		base..ctor()
		return


