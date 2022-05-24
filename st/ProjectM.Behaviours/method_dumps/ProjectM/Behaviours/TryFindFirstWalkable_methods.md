Type: TryFindFirstWalkable


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.TryFindFirstWalkable
	ProjectM.Behaviours.BehaviourTreeResult Initialize(ProjectM.Behaviours.BehaviourTreeExpansionContext& context, ProjectM.Behaviours.BehaviourTreeJobData& jobData)
		ulong local3 = 0
		ProjectM.Behaviours.SharedField`1<System.Single> mapCollisionRadiusRegister = this.MapCollisionRadiusRegister

		System.Single single = context.ReadFromBlackboard<System.Single>(mapCollisionRadiusRegister) //(SharedField`1 register)

		T item = .Item

		Unity.Mathematics.float3 float3 = .ReadFromBlackboard<Unity.Mathematics.float3>()
		System.Single single2 = float3.z

		Unity.Mathematics.float2 float2 = ProjectM.Pathfinding.PathfindingUtility.WorldToPathfinding()

		Unity.Mathematics.float3 float32 = .ReadFromBlackboard<Unity.Mathematics.float3>()
		System.Single single3 = float32.z

		Unity.Mathematics.float2 float22 = ProjectM.Pathfinding.PathfindingUtility.WorldToPathfinding()
		single3 = single

		System.Boolean boolean = ProjectM.Behaviours.BehaviourTreeUtility.TryFindFirstWalkable()

		if (boolean == False)
		else
		    ProjectM.Behaviours.SharedField`1<Unity.Mathematics.float3> outRegister = this.OutRegister

		    Unity.Mathematics.float3 float33 = Float2Extensions.Float3FromXz()
		    System.Int32 local24 = outRegister.BlackboardIndex
		    System.Single single4 = float33.z

		    context.WriteToBlackboard<Unity.Mathematics.float3>()
		    ulong local26 = 0
		endif
        
		return local26


