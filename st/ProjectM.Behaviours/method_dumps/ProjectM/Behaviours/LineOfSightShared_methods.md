Type: LineOfSightShared


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.LineOfSightShared
	static System.Single GetMapCollisionRadius(System.Boolean ignoreSize, ProjectM.Behaviours.BehaviourTreeExpansionContext& context, ProjectM.Behaviours.BehaviourTreeJobData& jobData)
		ulong local3 = 0

		if (ignoreSize != False)

		    System.Single single = ProjectM.Tiles.SpaceConversion.TileToLocal(0.5) //(Single value)
		else
		    Unity.Entities.ComponentDataFromEntity`1<ProjectM.MapCollision> getMapCollision = jobData.GetMapCollision
		    Unity.Entities.LookupCache m_Cache = jobData.GetMapCollision.m_Cache

		    T item = .Item
		endif
        
		return constant9


