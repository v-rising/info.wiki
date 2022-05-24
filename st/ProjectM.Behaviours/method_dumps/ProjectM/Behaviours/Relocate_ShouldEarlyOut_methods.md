Type: Relocate_ShouldEarlyOut


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.Relocate_ShouldEarlyOut
	ProjectM.Behaviours.BehaviourTreeResult Initialize(ProjectM.Behaviours.BehaviourTreeExpansionContext& context, ProjectM.Behaviours.BehaviourTreeJobData& jobData)

		context.WriteToBlackboard<System.Double>()
		return 2



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.Relocate_ShouldEarlyOut
	ProjectM.Behaviours.BehaviourTreeResult Tick(ProjectM.Behaviours.BehaviourTreeExpansionContext& context, ProjectM.Behaviours.BehaviourTreeJobData& jobData)
		ProjectM.Behaviours.PrivateField`1<System.Double> startTimeRegister = this.StartTimeRegister

		System.Double double = context.ReadFromBlackboard<System.Double>(startTimeRegister) //(PrivateField`1 register)
		ProjectM.Behaviours.SharedField`1<Unity.Entities.Entity> targetEntityRegister = this.TargetEntityRegister

		Unity.Entities.Entity entity = context.ReadFromBlackboard<System.Double>(targetEntityRegister) //(PrivateField`1 register)

		System.Boolean boolean = .HasComponent(entity) //(Entity entity)

		if (boolean != False)

		    T item = .Item
		      = .

		    T item2 = .Item
		      = .

		    T item3 = .Item
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .

		    Unity.Mathematics.float2 float2 = Unity.Mathematics.math.normalize()

		    [instruction error - managed method being called is null]

		    [instruction error - managed method being called is null]

		    if (constant26 > constant30)
		        ulong local19 = 0

		        System.Boolean isBlocked = ProjectM.Behaviours.BehaviourTreeUtility.IsBlocked()

		        if (isBlocked == False)

		            System.Boolean isBlocked2 = ProjectM.Behaviours.BehaviourTreeUtility.IsBlocked()

		            if (isBlocked2 == False)

		                System.Boolean isBlocked3 = ProjectM.Behaviours.BehaviourTreeUtility.IsBlocked()

		                if (isBlocked3 == False)
		                else
		                    System.Int64 local25 = 2
		                endif
                        
		                return local25


