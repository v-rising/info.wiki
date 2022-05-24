Type: FindPathAwayFromPosition


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.FindPathAwayFromPosition
	ProjectM.Behaviours.BehaviourTreeResult Initialize(ProjectM.Behaviours.BehaviourTreeExpansionContext& context, ProjectM.Behaviours.BehaviourTreeJobData& jobData)

		Unity.Mathematics.float3 float3 = .ReadFromBlackboard<Unity.Mathematics.float3>()
		System.Single single = float3.z

		System.Single single2 = context.ReadFromBlackboard<System.Single>()

		Unity.Mathematics.int2 int2 = ProjectM.Tiles.SpaceConversion.WorldToTile()

		System.Single single3 = ProjectM.Tiles.SpaceConversion.LocalToTileUnsnapped(single2) //(Single value)
		single = single3

		System.Single single4 = .ReadFromBlackboard<System.Single>()
		Unity.Entities.Entity subject = context.Subject

		Unity.Entities.Entity entity = ProjectM.Behaviours.BehaviourTreeUtility.CreatePathRequest()
		ProjectM.Behaviours.SharedField`1<Unity.Entities.Entity> pathRequestEntityRegister = this.PathRequestEntityRegister
		Unity.Entities.Entity subject2 = context.Subject

		.AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		[instruction error - managed method being called is null]
		return 2



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.FindPathAwayFromPosition
	ProjectM.Behaviours.BehaviourTreeResult Tick(ProjectM.Behaviours.BehaviourTreeExpansionContext& context, ProjectM.Behaviours.BehaviourTreeJobData& jobData)
		ProjectM.Behaviours.SharedField`1<Unity.Entities.Entity> pathRequestEntityRegister = this.PathRequestEntityRegister

		Unity.Entities.Entity entity = context.ReadFromBlackboard<Unity.Entities.Entity>(pathRequestEntityRegister) //(SharedField`1 register)

		System.Boolean boolean = .HasComponent(entity) //(Entity entity)

		if (boolean != False)

		    T item = .Item
		      = .
		      = .
		      = .
		      = .

		    if (item != 0)

		        if (item != 1)
		            return 2
		        endif
                

		        .set_Item()
		        ProjectM.Behaviours.SharedField`1<Unity.Entities.Entity> pathRequestEntityRegister2 = this.PathRequestEntityRegister
		        ulong local13 = 0

		        [instruction error - managed method being called is null]
		        System.Int32 local14 = pathRequestEntityRegister2.BlackboardIndex

		        context.WriteToBlackboard<Unity.Entities.Entity>()
		    endif
            
		endif
        

		ProjectM.Behaviours.BehaviourTreeResult behaviourTreeResult = this.Initialize(context, jobData) //(BehaviourTreeExpansionContext& context, BehaviourTreeJobData& jobData)


