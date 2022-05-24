Type: TryFindServantRoamPath


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.TryFindServantRoamPath
	ProjectM.Behaviours.BehaviourTreeResult Initialize(ProjectM.Behaviours.BehaviourTreeExpansionContext& context, ProjectM.Behaviours.BehaviourTreeJobData& jobData)
		Unity.Entities.Entity subject = context.Subject

		System.Boolean boolean = .HasComponent(subject) //(Entity entity)

		if (boolean != False)

		    T item = .Item
		    ulong local7 = 0
		      = .

		    [instruction error - managed method being called is null]

		    [instruction error - managed method being called is null]

		    if (item == 0)

		        T item2 = .Item
		          = .

		        if (jobData.BuildingFloorTerritoryDisabled == False)
		            ulong local10 = 0

		            [instruction error - managed method being called is null]

		            [instruction error - managed method being called is null]

		            if (item2 != 0)
                        goto INSN_182281AF1
                    endif
		        endif
                

		        Unity.Collections.NativeArray`1<Unity.Entities.Entity> nativeArray = .FindValidCastleFloorEntities()

		        if ( == 0)
                    goto INSN_182281AF1
                endif

		        Unity.Mathematics.Random random = jobData.GetRandom()
		        System.UInt32 local17 = random.state
		        System.UInt32 local18 = random.state
		        System.UInt32 local19 = local18 * local17
		        System.Single local20 = local17 * 3.1415927
		        System.Single local25 = local17 * 1.2

		        jobData.SetRandom()
		        local17 = local19

		        T item3 = .Item
		          = .

		        Unity.Mathematics.float3 float3 = Float2Extensions.Float3FromXz()
		        System.Single single = float3.z

		        context.WriteToBlackboard<Unity.Mathematics.float3>()

		        context.WriteToBlackboard<Unity.Entities.Entity>()

		        ProjectM.Behaviours.BehaviourTreeResult behaviourTreeResult = ProjectM.Behaviours.BehaviourTreeUtility.FindPathToPosition_Initialize()
		    else
		    endif
            
		    return 1



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.TryFindServantRoamPath
	ProjectM.Behaviours.BehaviourTreeResult Tick(ProjectM.Behaviours.BehaviourTreeExpansionContext& context, ProjectM.Behaviours.BehaviourTreeJobData& jobData)
		ProjectM.Behaviours.SharedField`1<Unity.Entities.Entity> outPathRequestEntityRegister = this.OutPathRequestEntityRegister

		ProjectM.Behaviours.BehaviourTreeUtility/FindPathToPositionTickResult findPathToPositionTickResult = ProjectM.Behaviours.BehaviourTreeUtility.FindPathToPosition_Tick()

		if (findPathToPositionTickResult == 1)

		    if (findPathToPositionTickResult != 0)

		        ProjectM.Behaviours.BehaviourTreeResult behaviourTreeResult = this.Initialize(context, jobData) //(BehaviourTreeExpansionContext& context, BehaviourTreeJobData& jobData)
		    endif
            
		    return findPathToPositionTickResult



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.TryFindServantRoamPath
	System.Void Abort(ProjectM.Behaviours.BehaviourTreeExpansionContext& context, ProjectM.Behaviours.BehaviourTreeJobData& jobData)
		ProjectM.Behaviours.SharedField`1<Unity.Entities.Entity> outPathRequestEntityRegister = this.OutPathRequestEntityRegister

		ProjectM.Behaviours.BehaviourTreeUtility.FindPathToPosition_Abort()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.TryFindServantRoamPath
	Unity.Collections.NativeArray`1<Unity.Entities.Entity> FindValidCastleFloorEntities(Unity.Entities.Entity coffinCastleHeartEntity, ProjectM.Behaviours.BehaviourTreeExpansionContext& context, ProjectM.Behaviours.BehaviourTreeJobData& jobData)
		ulong local5 = 0
		System.Int32 2 = 2

		..ctor(2) //(Allocator allocator)
		  = jobData.

		Unity.Entities.Entity item = .Item
		ulong local7 = 0
		  = item.

		Unity.Mathematics.int2 int2 = ProjectM.Tiles.SpaceConversion.WorldToTile()

		int2..ctor()
		  = coffinCastleHeartEntity.

		Unity.Entities.Entity entity = jobData.ReadFromBlackboard<Unity.Entities.Entity>(local7) //(PrivateField`1 register)

		Unity.Collections.NativeList`1<Unity.Entities.Entity> entities = ProjectM.Tiles.TileModelSpatialLookupShared.GetEntities()

		System.Int32 length = jobData.Length

		if (length > 0)

		    Unity.Entities.Entity item2 = jobData.Item

		    [instruction error - managed method being called is null]

		    if (item2 == 0)

		        System.Boolean boolean = item2.HasComponent(entity) //(Entity entity)

		        if (boolean != False)

		            if ( == 0)

		                System.Boolean isValidAndSameCastle = coffinCastleHeartEntity.IsValidAndSameCastle()

		                if (isValidAndSameCastle == False)
                            goto INSN_1822816A5
                        endif
		            endif
                    

		            item2.Add()
		        endif
                
		        local5 += 1

		        System.Int32 length2 = item2.Length
		    endif
            

		    Unity.Collections.NativeArray`1<T> nativeArray = Unity.Collections.NativeList`1.op_Implicit()
		    this.OutPosition = constant29
		    return this



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.TryFindServantRoamPath
	System.Boolean IsValidAndSameCastle(Unity.Entities.Entity castleFloorEntity, Unity.Entities.Entity coffinCastleHeartEntity, ProjectM.Behaviours.BehaviourTreeExpansionContext& context, ProjectM.Behaviours.BehaviourTreeJobData& jobData)

		System.Boolean boolean = .HasComponent(castleFloorEntity) //(Entity entity)

		if (boolean != False)

		    T item = .Item
		    ulong local7 = 0
		      = .

		    [instruction error - managed method being called is null]

		    [instruction error - managed method being called is null]

		    if (item == 0)

		        [instruction error - managed method being called is null]
		        return item
		    endif
            
		    ulong local10 = 0
		    return local10


