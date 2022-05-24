Type: Script_AbilityProjectileFanOnTick


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_AbilityProjectileFanOnTick
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ProjectM.PrefabGuidComponent projectileComponent = this.ProjectileComponent
		ulong local6 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(projectileComponent, local6) //(Object x, Object y)

		if (boolean == False)
		    ProjectM.PrefabGuidComponent projectileComponent2 = this.ProjectileComponent

		    System.Int32 guidHash = projectileComponent2.GuidHash
		    ProjectM.PrefabGuidComponent projectileComponentAlternate = this.ProjectileComponentAlternate
		    ulong local13 = 0

		    System.Boolean boolean2 = UnityEngine.Object.op_Inequality(projectileComponentAlternate, local13) //(Object x, Object y)

		    if (boolean2 != False)
		        ProjectM.PrefabGuidComponent projectileComponentAlternate2 = this.ProjectileComponentAlternate

		        System.Int32 guidHash2 = projectileComponentAlternate2.GuidHash
		    else
		        ulong local18 = 0
		    endif
            
		    System.Single angle = this.Angle
		    System.Int32 count = this.Count
		    angle = local20

		    System.Boolean boolean3 = .AddComponentData<ProjectM.Gameplay.Scripting.AbilityProjectileFanOnTick_DataServer>()
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_AbilityProjectileFanOnTick
	System.Void .ctor()
		this.Count = 3
		this.Angle = 90
		this.RandomOffset = 10

		base..ctor()
		return


