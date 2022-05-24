Type: PrintBlackboardEntity


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.PrintBlackboardEntity
	ProjectM.Behaviours.BehaviourTreeResult Initialize(ProjectM.Behaviours.BehaviourTreeExpansionContext& context, ProjectM.Behaviours.BehaviourTreeJobData& jobData)

		Unity.Entities.Entity entity = context.ReadFromBlackboard<Unity.Entities.Entity>()

		System.String string = System.String.Format("{0}:{1}", entity, entity) //(String format, Object arg0, Object arg1)

		UnityEngine.Debug.Log(string) //(Object message)
		ulong local7 = 0
		return local7


