Type: TargetAoE


	Generated Pseudocode:

	Declaring Type: ProjectM.TargetAoE
	Unity.Mathematics.float3 CalculateEndPosition(Unity.Mathematics.float3 startPosition, ProjectM.EntityAimData aimData, Unity.Physics.CollisionWorld& collisionWorld, ProjectM.MapCollision& mapCollision, ProjectM.Tiles.TileMapCollisionMath/MapData mapData, Unity.Mathematics.Random random, System.Single& rangeFactor, System.Boolean allowRandomOffset)
		  = aimData.
		  = startPosition.
		  = startPosition.
		ulong local11 = 0

		[instruction error - managed method being called is null]

		if (Math == 0)

		    if (local11 <= )
		    endif
            

		    [instruction error - managed method being called is null]

		    if (Math != 0)
                goto INSN_181C77EF1
            endif

		    if ( <= )
                goto INSN_181C77EF5
            endif

		    INSN_181C77EF1:

		    INSN_181C77EF5:
		    ulong local14 = 0
		      = aimData.
		      = startPosition.

		    if ( == local16)
                goto INSN_181C7812F
            endif
		      = startPosition.
		    System.Single local20 =  * 3.1415927
		    ulong local22 = 0

		    INSN_181C7812F:
		      = aimData.
		      = startPosition.
		      = startPosition.

		    Unity.Mathematics.float2 float2 = ProjectM.TravelBuffHelpers.FindTravelEndPosition<ProjectM.Tiles.TileMapCollisionMath/MapData, ProjectM.Tiles.TileMapCollisionMath/MapData/CollisionCheck>()
		      = startPosition.

		    if (constant45 == 0)
                goto INSN_181C7826D
            endif
		      = aimData.

		    if (constant45 != 0)
                goto INSN_181C7826D
            endif

		    if (constant45 != 0)
                goto INSN_181C7826D
            endif
		      =  * startPosition.
		      = local16 * startPosition.
		      = startPosition.

		    Unity.Mathematics.float2 float22 = ProjectM.TravelBuffHelpers.FindTravelEndPosition<ProjectM.Tiles.TileMapCollisionMath/MapData, ProjectM.Tiles.TileMapCollisionMath/MapData/CollisionCheck>()

		    INSN_181C7826D:

		    System.Single height = ProjectM.Physics.Raycasting.GetHeight()

		    System.Single single = Unity.Mathematics.math.length()
		      = startPosition.
		      = startPosition.
		    float22.x = single
		    this. = local20
		    return this


