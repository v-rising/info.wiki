Type: EntityInCone


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.EntityInCone
	System.Boolean Evaluate(ProjectM.Behaviours.BehaviourTreeExpansionContext& context, ProjectM.Behaviours.BehaviourTreeJobData& jobData)

		T item = .Item
		  = .

		T item2 = .Item

		Unity.Entities.Entity entity = context.ReadFromBlackboard<Unity.Entities.Entity>()

		System.Boolean boolean = .HasComponent(entity) //(Entity entity)

		if (boolean != False)

		    T item3 = .Item
		      = .
		    System.Single coneRadius = this.ConeRadius

		    if (constant14 <= coneRadius)
		        System.Single coneRotationOffset = this.ConeRotationOffset
		        System.Single local12 = coneRotationOffset * 0.017453292
		        coneRadius = local12
		        coneRadius = local12
		        System.Single local14 =  * -1
		        coneRadius = local12

		        [instruction error - managed method being called is null]

		        [instruction error - managed method being called is null]

		        System.Single single = UnityEngine.Vector3.Angle()
		        System.Single coneAngle = this.ConeAngle
		    else
		        ulong local21 = 0
		    endif
            
		    return local21


