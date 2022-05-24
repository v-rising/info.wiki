Type: PositionInPathfindingLineOfSight


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.PositionInPathfindingLineOfSight
	System.Boolean Evaluate(ProjectM.Behaviours.BehaviourTreeExpansionContext& context, ProjectM.Behaviours.BehaviourTreeJobData& jobData)

		Unity.Mathematics.float3 float3 = .ReadFromBlackboard<Unity.Mathematics.float3>()

		T item = .Item
		  = .

		if (constant12 != 0)

		    System.Single single = ProjectM.Tiles.SpaceConversion.TileToLocal(0.5) //(Single value)
		else

		    T item2 = .Item
		      = .
		endif
        

		T item3 = .Item
		Unity.Entities.Entity subject = context.Subject

		ProjectM.MiscAiGameplayData item4 = .Item

		System.Boolean boolean = ProjectM.Behaviours.BehaviourTreeUtility.PathfindingLineOfSight()
		return boolean


