Type: Relocate_CanExit


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.Relocate_CanExit
	ProjectM.Behaviours.BehaviourTreeResult Initialize(ProjectM.Behaviours.BehaviourTreeExpansionContext& context, ProjectM.Behaviours.BehaviourTreeJobData& jobData)
		ulong local3 = 0

		Unity.Entities.Entity entity = context.ReadFromBlackboard<Unity.Entities.Entity>()

		System.Boolean boolean = .HasComponent(entity) //(Entity entity)

		if (boolean != False)

		    T item = .Item
		      = .

		    T item2 = .Item
		      = .

		    T item3 = .Item
		      = .
		      =  * .

		    if ( <= )

		        Unity.Mathematics.float2 float2 = Unity.Mathematics.math.normalize()

		        System.Boolean isBlocked = ProjectM.Behaviours.BehaviourTreeUtility.IsBlocked()
		        System.Boolean local14 = isBlocked != False
		        isBlocked = local14
		    else
		        ulong local15 = 0
		    endif
            
		    return local15


