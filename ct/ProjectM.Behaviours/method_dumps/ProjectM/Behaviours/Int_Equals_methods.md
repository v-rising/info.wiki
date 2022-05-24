Type: Int_Equals


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.Int_Equals
	System.Boolean Evaluate(ProjectM.Behaviours.BehaviourTreeExpansionContext& context, ProjectM.Behaviours.BehaviourTreeJobData& jobData)

		System.Int32 int32 = context.ReadFromBlackboard<System.Int32>()
		System.Boolean local4 = int32 == this.Value
		return local4


