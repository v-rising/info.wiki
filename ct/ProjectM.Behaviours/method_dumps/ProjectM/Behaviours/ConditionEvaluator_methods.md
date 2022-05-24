Type: ConditionEvaluator


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.ConditionEvaluator
	static ProjectM.Behaviours.BehaviourTreeResult Instant(ProjectM.Behaviours.BehaviourTreeExpansionContext& context, ProjectM.Behaviours.BehaviourTreeJobData& jobData, TCondition& condition)

		System.Boolean boolean = .Evaluate(context, jobData) //(BehaviourTreeExpansionContext& context, BehaviourTreeJobData& jobData)
		System.Boolean local7 = boolean == False
		boolean = local7
		return boolean



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.ConditionEvaluator
	static ProjectM.Behaviours.BehaviourTreeResult Monitor(ProjectM.Behaviours.BehaviourTreeExpansionContext& context, ProjectM.Behaviours.BehaviourTreeJobData& jobData, TCondition& condition, System.Boolean invert)

		System.Boolean boolean = .Evaluate(context, jobData) //(BehaviourTreeExpansionContext& context, BehaviourTreeJobData& jobData)

		if (invert == False)

		    if (boolean != False)
		        return 2
		    endif
            

		    if (boolean != False)
		    endif
            
		    return 1


