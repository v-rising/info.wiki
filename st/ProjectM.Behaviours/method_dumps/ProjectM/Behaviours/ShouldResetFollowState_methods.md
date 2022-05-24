Type: ShouldResetFollowState


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.ShouldResetFollowState
	ProjectM.Behaviours.BehaviourTreeResult Initialize(ProjectM.Behaviours.BehaviourTreeExpansionContext& context, ProjectM.Behaviours.BehaviourTreeJobData& jobData)
		Unity.Entities.Entity subject = context.Subject
		ulong local4 = 0

		System.Boolean boolean = .HasComponent(subject) //(Entity entity)

		if (boolean != False)

		    T item = .Item
		      = .
		      = .
		      = .

		    [instruction error - managed method being called is null]

		    context.WriteToBlackboard<System.Int32>()
		    ProjectM.Behaviours.PrivateField`1<System.Boolean> previousStationary = this.PreviousStationary

		    System.Boolean boolean2 = ProjectM.ModifiableBool.op_Implicit()
		    System.Int32 local14 = previousStationary.BlackboardIndex

		    context.WriteToBlackboard<System.Boolean>()
		else
		endif
        
		return 1



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.ShouldResetFollowState
	ProjectM.Behaviours.BehaviourTreeResult Tick(ProjectM.Behaviours.BehaviourTreeExpansionContext& context, ProjectM.Behaviours.BehaviourTreeJobData& jobData)
		Unity.Entities.Entity subject = context.Subject
		ulong local4 = 0

		System.Boolean boolean = .HasComponent(subject) //(Entity entity)

		if (boolean != False)

		    T item = .Item
		      = .
		      = .
		      = .

		    System.Int32 int32 = context.ReadFromBlackboard<System.Int32>()
		    ProjectM.Behaviours.PrivateField`1<System.Boolean> previousStationary = this.PreviousStationary

		    System.Boolean boolean2 = context.ReadFromBlackboard<System.Boolean>(previousStationary) //(PrivateField`1 register)

		    [instruction error - managed method being called is null]

		    if (boolean2 == int32)

		        System.Boolean boolean3 = ProjectM.ModifiableBool.op_Implicit()

		        if (boolean3 == boolean2)

		            [instruction error - managed method being called is null]

		            context.WriteToBlackboard<System.Int32>()
		            ProjectM.Behaviours.PrivateField`1<System.Boolean> previousStationary2 = this.PreviousStationary

		            System.Boolean boolean4 = ProjectM.ModifiableBool.op_Implicit()
		            boolean3 = boolean4
		            System.Int32 local20 = previousStationary2.BlackboardIndex

		            context.WriteToBlackboard<System.Boolean>()
		            return 2
		        endif
                
		    endif
            


