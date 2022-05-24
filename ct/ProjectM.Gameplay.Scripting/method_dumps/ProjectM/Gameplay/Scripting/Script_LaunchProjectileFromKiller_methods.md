Type: Script_LaunchProjectileFromKiller


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_LaunchProjectileFromKiller
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ProjectM.PrefabGuidComponent projectileComponent = this.ProjectileComponent
		ulong local7 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(projectileComponent, local7) //(Object x, Object y)

		if (boolean == False)
		    ProjectM.PrefabGuidComponent projectileComponent2 = this.ProjectileComponent

		    System.Int32 guidHash = projectileComponent2.GuidHash
		    ulong local12 = 0

		    System.Boolean boolean2 = .AddComponentData<ProjectM.Gameplay.Scripting.LaunchProjectileFromKiller_DataServer>()
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_LaunchProjectileFromKiller
	System.Void .ctor()

		base..ctor()
		return


