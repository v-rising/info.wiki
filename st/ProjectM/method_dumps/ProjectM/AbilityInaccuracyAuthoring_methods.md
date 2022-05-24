Type: AbilityInaccuracyAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityInaccuracyAuthoring
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ulong local4 = 0
		ProjectM.AbilityInaccuracyType type = this.Type

		if (type != 0)

		    if (type == 1)
		        System.Single minDistance = this.MinDistance
		        ulong local8 = 0
		        System.Boolean onlyOnMovingTargets = this.OnlyOnMovingTargets
		        minDistance = local7

		        System.Boolean boolean = .AddComponentData<ProjectM.AbilityPositionInaccuracy>()
		        return
		    endif
            
		    System.Boolean onlyOnMovingTargets2 = this.OnlyOnMovingTargets

		    System.Boolean boolean2 = .AddComponentData<ProjectM.AbilityDirectionInaccuracy>(entity, local4) //(Entity entity, T componentData)
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityInaccuracyAuthoring
	System.Void .ctor()
		this.OnlyOnMovingTargets = True

		base..ctor()
		return


