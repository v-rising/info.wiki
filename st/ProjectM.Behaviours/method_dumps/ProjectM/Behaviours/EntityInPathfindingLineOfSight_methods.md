Type: EntityInPathfindingLineOfSight


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.EntityInPathfindingLineOfSight
	System.Boolean Evaluate(ProjectM.Behaviours.BehaviourTreeExpansionContext& context, ProjectM.Behaviours.BehaviourTreeJobData& jobData)
		ProjectM.Behaviours.SharedField`1<Unity.Entities.Entity> entityRegister = this.EntityRegister

		Unity.Entities.Entity entity = context.ReadFromBlackboard<Unity.Entities.Entity>(entityRegister) //(SharedField`1 register)

		System.Boolean boolean = .HasComponent(entity) //(Entity entity)

		if (boolean != False)

		    T item = .Item
		      = .

		    T item2 = .Item
		      = .

		    System.Single mapCollisionRadius = ProjectM.Behaviours.LineOfSightShared.GetMapCollisionRadius()

		    T item3 = .Item
		    Unity.Entities.Entity subject = context.Subject

		    ProjectM.MiscAiGameplayData item4 = .Item

		    if (item4 == 0)
		        ProjectM.Terrain.TerrainChunkLookup terrainChunks = jobData.TerrainChunks

		        System.Boolean boolean2 = ProjectM.Pathfinding.PathfindingUtility.LineOfSight()
		    else
		    endif
            
		else
		    ulong local20 = 0
		endif
        
		return local20


