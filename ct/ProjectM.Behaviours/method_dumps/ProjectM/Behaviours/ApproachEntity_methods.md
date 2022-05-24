Type: ApproachEntity


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.ApproachEntity
	ProjectM.Behaviours.BehaviourTreeResult Tick(ProjectM.Behaviours.BehaviourTreeExpansionContext& context, ProjectM.Behaviours.BehaviourTreeJobData& jobData)

		T item = .Item
		ProjectM.Behaviours.SharedField`1<Unity.Entities.Entity> entityRegister = this.EntityRegister
		  = .

		Unity.Entities.Entity entity = context.ReadFromBlackboard<Unity.Entities.Entity>(entityRegister) //(SharedField`1 register)

		System.Boolean boolean = .HasComponent(entity) //(Entity entity)

		if (boolean == False)

		    System.Boolean boolean2 = .HasComponent(entity) //(Entity entity)

		    if (boolean2 != False)

		        T item2 = .Item
		          = .
		        ulong local11 = 0

		        if (this.SucceedOnTargetReached != False)
		            System.Single targetMaxDistance = this.TargetMaxDistance

		            this.Cleanup(context, jobData) //(BehaviourTreeExpansionContext& context, BehaviourTreeJobData& jobData)
		        else
		            Unity.Entities.Entity subject = context.Subject

		            T item3 = .Item
		            System.Single targetGoalDistance = this.TargetGoalDistance
		              = .
		              = .
		              = .
		              = .
		            ulong local19 = 0

		            if (targetGoalDistance <= local19)
		                targetGoalDistance = local18
		                System.Single local20 = targetGoalDistance * 0.5
		            endif
                    
		            Unity.Entities.Entity subject2 = context.Subject

		            .set_Item(subject2, subject) //(Entity entity, T value)
		        else

		            this.Cleanup(context, jobData) //(BehaviourTreeExpansionContext& context, BehaviourTreeJobData& jobData)
		        endif
                
		        return 1



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.ApproachEntity
	System.Void Abort(ProjectM.Behaviours.BehaviourTreeExpansionContext& context, ProjectM.Behaviours.BehaviourTreeJobData& jobData)

		this.Cleanup(context, jobData) //(BehaviourTreeExpansionContext& context, BehaviourTreeJobData& jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.ApproachEntity
	ProjectM.Behaviours.BehaviourTreeResult Exit(ProjectM.Behaviours.BehaviourTreeResult result, ProjectM.Behaviours.BehaviourTreeExpansionContext& context, ProjectM.Behaviours.BehaviourTreeJobData& jobData)
		System.Int32 local4 = result.value__

		this.Cleanup(context, jobData) //(BehaviourTreeExpansionContext& context, BehaviourTreeJobData& jobData)
		return local4



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.ApproachEntity
	System.Void Cleanup(ProjectM.Behaviours.BehaviourTreeExpansionContext& context, ProjectM.Behaviours.BehaviourTreeJobData& jobData)

		T item = .Item
		  = .
		  = .
		  = .
		  = .

		.set_Item()
		return


