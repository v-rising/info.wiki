Type: PatrolTeleport


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.PatrolTeleport
	ProjectM.Behaviours.BehaviourTreeResult Initialize(ProjectM.Behaviours.BehaviourTreeExpansionContext& context, ProjectM.Behaviours.BehaviourTreeJobData& jobData)

		Unity.Mathematics.float3 float3 = .ReadFromBlackboard<Unity.Mathematics.float3>()
		System.Single single = float3.z

		System.Boolean isCastleFloorAtPosition = this.IsCastleFloorAtPosition()

		if (isCastleFloorAtPosition == False)

		    T item = .Item

		    .set_Item()

		    T item2 = .Item

		    .set_Item()
		    ulong local14 = 0
		    return local14
		endif
        
		return 1



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.PatrolTeleport
	System.Boolean IsCastleFloorAtPosition(ProjectM.Behaviours.BehaviourTreeJobData& jobData, Unity.Mathematics.float2 position)
		ulong local3 = 0

		Unity.Mathematics.int2 int2 = ProjectM.Tiles.SpaceConversion.WorldToTile()
		int2 += 1
		ulong local6 = 0
		System.Int32 local7 = int2.x

		..ctor()

		Unity.Collections.NativeList`1<Unity.Entities.Entity> entities = ProjectM.Tiles.TileModelSpatialLookupShared.GetEntities()

		System.Int32 length = .Length

		if (length > 0)

		    Unity.Entities.Entity item = .Item

		    System.Boolean boolean = .HasComponent(item) //(Entity entity)

		    if (boolean != False)
                goto INSN_182464369
            endif
		    local6 += 1

		    System.Int32 length2 = .Length
		endif
        
		ulong local15 = 0
		return local15

		INSN_182464369:
		return True


