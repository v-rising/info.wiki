Type: TilePosition


	Generated Pseudocode:

	Declaring Type: ProjectM.TilePosition
	System.Void .ctor(Unity.Mathematics.int2 tile, ProjectM.Tiles.TileRotation tileRotation)
		this.Tile = tile
		this.TileRotation = tileRotation
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.TilePosition
	System.Boolean Equals(ProjectM.TilePosition other)
		ProjectM.Tiles.TileRotation tileRotation = other.TileRotation

		if (constant2 == constant1)

		    if ( == constant3)
		        ProjectM.Tiles.TileRotation tileRotation2 = other.TileRotation
		        System.Boolean local4 = this.TileRotation == tileRotation2
		        return local4
		    endif
            
		    ulong local5 = 0
		    return local5



	Generated Pseudocode:

	Declaring Type: ProjectM.TilePosition
	System.String ToString()
		ProjectM.Tiles.TileRotation tileRotation = this.TileRotation

		System.String string = System.String.Format()
		return string



	Generated Pseudocode:

	Declaring Type: ProjectM.TilePosition
	static ProjectM.TilePosition GetTilePosition(Unity.Transforms.LocalToWorld& localToWorld, ProjectM.TilePivotSettings pivotSettings)
		ulong local2 = 0
		ulong local3 = 0
		  = pivotSettings.
		  = pivotSettings.
		  = pivotSettings.

		Unity.Mathematics.float3 forward = .Forward
		  = pivotSettings.
		System.Single single = forward.z
		  = pivotSettings.
		  = pivotSettings.

		Unity.Mathematics.float3 up = .Up
		System.Single single2 = up.z

		Unity.Mathematics.quaternion quaternion = Unity.Mathematics.quaternion.LookRotation()

		[instruction error - managed method being called is null]

		UnityEngine.Vector3 eulerAngles = .eulerAngles
		System.Single single3 = eulerAngles.z
		System.Single local20 =  / 90
		System.Single local21 = local20 * 0.25
		ulong local23 = 0
		System.Single local25 = local23 * 4
		  = pivotSettings.
		  = pivotSettings.
		  = pivotSettings.

		Unity.Mathematics.float3 position = .Position
		System.Single single4 = position.z

		Unity.Mathematics.int2 int2 = ProjectM.Tiles.SpaceConversion.WorldToPivotedTile()

		Unity.Mathematics.int2 tileRotationOffset = ProjectM.Tiles.TilePivot.GetTileRotationOffset()
		tileRotationOffset += int2
		localToWorld. = single
		return localToWorld



	Generated Pseudocode:

	Declaring Type: ProjectM.TilePosition
	static ProjectM.Tiles.TileRotation GetTileRotation(Unity.Transforms.LocalToWorld& localToWorld)
		  = localToWorld.
		  = localToWorld.
		  = localToWorld.

		Unity.Mathematics.float3 forward = .Forward
		  = localToWorld.
		  = localToWorld.
		  = localToWorld.

		Unity.Mathematics.float3 up = .Up

		Unity.Mathematics.quaternion quaternion = Unity.Mathematics.quaternion.LookRotation()

		[instruction error - managed method being called is null]

		UnityEngine.Vector3 eulerAngles = .eulerAngles
		System.Single local14 = local13 / 90
		System.Single local15 = local14 * 0.25
		ulong local17 = 0
		System.Single local18 = local17 * 4
		return Math


