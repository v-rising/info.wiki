Type: TrySetPosToValidPosAroundEntity


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.TrySetPosToValidPosAroundEntity
	ProjectM.Behaviours.BehaviourTreeResult Initialize(ProjectM.Behaviours.BehaviourTreeExpansionContext& context, ProjectM.Behaviours.BehaviourTreeJobData& jobData)
		ProjectM.Behaviours.SharedField`1<Unity.Entities.Entity> entityRegister = this.EntityRegister

		Unity.Entities.Entity entity = context.ReadFromBlackboard<Unity.Entities.Entity>(entityRegister) //(SharedField`1 register)

		T item = .Item
		  = .

		System.Boolean boolean = ProjectM.Behaviours.BehaviourTreeUtility.TryGetRandomTileInArea()

		if (boolean != False)
		    ProjectM.Behaviours.SharedField`1<Unity.Mathematics.float3> posRegister = this.PosRegister

		    Unity.Mathematics.float3 float3 = Float2Extensions.Float3FromXz()
		    System.Int32 local15 = posRegister.BlackboardIndex
		    System.Single single = float3.z

		    context.WriteToBlackboard<Unity.Mathematics.float3>()
		    ulong local17 = 0
		    return local17
		endif
        
		return 1


