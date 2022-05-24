Type: SetMoveSpeedShared


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.SetMoveSpeedShared
	static ProjectM.Behaviours.BehaviourTreeResult SetMoveSpeed(System.Single speed, ProjectM.Behaviours.BehaviourTreeExpansionContext& context, ProjectM.Behaviours.BehaviourTreeJobData& jobData)
		System.Int32 120 = 120

		T item = .Item
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		.Set()

		.set_Item()
		ulong local14 = 0
		return local14



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.SetMoveSpeedShared
	static ProjectM.Behaviours.BehaviourTreeResult SetMoveSpeed(ProjectM.AiMoveSpeed speed, ProjectM.Behaviours.BehaviourTreeExpansionContext& context, ProjectM.Behaviours.BehaviourTreeJobData& jobData)
		System.Int32 local3 = speed.value__
		ulong local5 = 0

		T item = .Item
		  = .

		System.Single single = .Get()

		ProjectM.Behaviours.BehaviourTreeResult behaviourTreeResult = ProjectM.Behaviours.SetMoveSpeedShared.SetMoveSpeed(single, context, jobData) //(Single speed, BehaviourTreeExpansionContext& context, BehaviourTreeJobData& jobData)
		return behaviourTreeResult


