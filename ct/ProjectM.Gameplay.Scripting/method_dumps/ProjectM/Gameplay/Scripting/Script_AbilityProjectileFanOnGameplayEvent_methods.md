Type: Script_AbilityProjectileFanOnGameplayEvent


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_AbilityProjectileFanOnGameplayEvent
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ulong local4 = 0
		ProjectM.PrefabGuidComponent projectileComponent = this.ProjectileComponent
		ulong local7 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(projectileComponent, local7) //(Object x, Object y)

		if (boolean == False)
		    ProjectM.PrefabGuidComponent projectileComponent2 = this.ProjectileComponent

		    System.Int32 guidHash = projectileComponent2.GuidHash
		    ProjectM.PrefabGuidComponent projectileComponentAlternate = this.ProjectileComponentAlternate
		    ulong local14 = 0

		    System.Boolean boolean2 = UnityEngine.Object.op_Inequality(projectileComponentAlternate, local14) //(Object x, Object y)

		    if (boolean2 != False)
		        ProjectM.PrefabGuidComponent projectileComponentAlternate2 = this.ProjectileComponentAlternate

		        System.Int32 guidHash2 = projectileComponentAlternate2.GuidHash
		    else
		    endif
            
		    System.Single angle = this.Angle
		    System.Single individualRandom = this.IndividualRandom
		    System.Int32 count = this.Count
		    System.Boolean useOwnerAimDirection = this.UseOwnerAimDirection
		    angle = local20

		    System.Boolean boolean3 = .AddComponentData<ProjectM.Gameplay.Scripting.AbilityProjectileFanOnGameplayEvent_DataServer>()
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_AbilityProjectileFanOnGameplayEvent
	System.Void .ctor()
		this.Count = 3
		this.Angle = 90
		this.RandomOffset = 10
		this.UseOwnerAimDirection = True

		base..ctor()
		return


