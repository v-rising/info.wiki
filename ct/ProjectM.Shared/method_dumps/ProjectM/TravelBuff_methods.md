Type: TravelBuff


	Generated Pseudocode:

	Declaring Type: ProjectM.TravelBuff
	static Unity.Mathematics.float3 GetTargetPositionFromInput(Unity.Mathematics.float3 aimPosition, ProjectM.TravelBuffSpawn& travelBuffSpawn, Unity.Mathematics.float3& startPosition, ProjectM.MapCollision& mapCollision, Unity.Mathematics.Random& random, Unity.Physics.CollisionWorld collisionWorld, ProjectM.Tiles.TileMapCollisionMath/MapData mapData, System.Single maxHeightDiff, System.Single extraDistanceAllowed, System.Boolean stopAtHighCollision, System.Boolean denyLowerHeight)
		System.Single single = startPosition.z
		  = startPosition.
		ulong local15 = 0

		[instruction error - managed method being called is null]

		if (Math == 0)

		    if (local15 > )
		    endif
            
		endif
        
		ulong local17 = 0

		[instruction error - managed method being called is null]

		if (Math != 0)
            goto INSN_1827DADF8
        endif

		if (single <= local15)
            goto INSN_1827DADFC
        endif

		INSN_1827DADF8:

		INSN_1827DADFC:

		if (constant15 != 1)
            goto INSN_1827DAE57
        endif
		  = startPosition.
		local17.m_value = constant18

		INSN_1827DAE57:
		ulong local22 = 0

		Unity.Mathematics.float2 float2 = ProjectM.TravelBuffHelpers.FindTravelEndPosition<ProjectM.Tiles.TileMapCollisionMath/MapData, ProjectM.Tiles.TileMapCollisionMath/MapData/CollisionCheck>()

		System.Single height = ProjectM.Physics.Raycasting.GetHeight()
		aimPosition.y = height
		aimPosition.z = height
		aimPosition.x = local22
		return aimPosition


