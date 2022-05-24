Type: FindPathToPosition


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.FindPathToPosition
	ProjectM.Behaviours.BehaviourTreeResult Initialize(ProjectM.Behaviours.BehaviourTreeExpansionContext& context, ProjectM.Behaviours.BehaviourTreeJobData& jobData)

		Unity.Mathematics.float3 float3 = .ReadFromBlackboard<Unity.Mathematics.float3>()
		ulong local9 = 0

		T item = .Item
		  = .

		T item2 = .Item

		System.Boolean boolean = ProjectM.Pathfinding.PathfindingUtility.TryFindValidTile()

		if (boolean != False)

		    ProjectM.Pathfinding.PathfindingSolver pathfindingSolver = ProjectM.Pathfinding.PathfindingSolver.Approach()
		    Unity.Entities.Entity subject = context.Subject

		    Unity.Entities.Entity entity = ProjectM.Behaviours.BehaviourTreeUtility.CreatePathRequest()

		    .AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		    [instruction error - managed method being called is null]
		else
		endif
        
		return 1



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.FindPathToPosition
	ProjectM.Behaviours.BehaviourTreeResult Tick(ProjectM.Behaviours.BehaviourTreeExpansionContext& context, ProjectM.Behaviours.BehaviourTreeJobData& jobData)
		ProjectM.Behaviours.SharedField`1<Unity.Entities.Entity> pathRequestEntityRegister = this.PathRequestEntityRegister
		System.Int32 local4 = pathRequestEntityRegister.BlackboardIndex

		Unity.Entities.Entity entity = context.ReadFromBlackboard<Unity.Entities.Entity>(local4) //(Int32 registerIndex)

		System.Boolean boolean = .HasComponent(entity) //(Entity entity)

		if (boolean != False)

		    T item = .Item
		      = .
		      = .
		      = .
		      = .

		    if (item != 0)

		        if (item != 1)
		        else

		            .set_Item()
		            ulong local11 = 0

		            [instruction error - managed method being called is null]
		            System.Int32 local12 = pathRequestEntityRegister.BlackboardIndex

		            context.WriteToBlackboard<Unity.Entities.Entity>()
		        else
		        else
		        endif
                
		    endif
            

		    if (1 != 1)
                goto INSN_18283FC5C
            endif

		    if (boolean == False)
                goto INSN_18283FC5C
            endif

		    ProjectM.Behaviours.BehaviourTreeResult behaviourTreeResult = this.Initialize(context, jobData) //(BehaviourTreeExpansionContext& context, BehaviourTreeJobData& jobData)
		    return behaviourTreeResult

		    INSN_18283FC5C:
		    System.Int32 local15 = this.MaxExpansionsOverride
		    return local15



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.FindPathToPosition
	System.Void Abort(ProjectM.Behaviours.BehaviourTreeExpansionContext& context, ProjectM.Behaviours.BehaviourTreeJobData& jobData)
		ProjectM.Behaviours.SharedField`1<Unity.Entities.Entity> pathRequestEntityRegister = this.PathRequestEntityRegister
		System.Int32 local4 = pathRequestEntityRegister.BlackboardIndex

		Unity.Entities.Entity entity = context.ReadFromBlackboard<Unity.Entities.Entity>(local4) //(Int32 registerIndex)
		ulong local6 = 0

		[instruction error - managed method being called is null]
		System.Int32 local7 = pathRequestEntityRegister.BlackboardIndex

		context.WriteToBlackboard<Unity.Entities.Entity>(local7, entity) //(Int32 registerIndex, T value)

		System.Boolean boolean = .HasComponent(entity) //(Entity entity)

		if (boolean != False)

		    T item = .Item
		      = .
		      = .
		      = .
		      = .

		    .set_Item()
		endif
        
		return


