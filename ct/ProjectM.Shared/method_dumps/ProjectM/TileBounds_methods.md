Type: TileBounds


	Generated Pseudocode:

	Declaring Type: ProjectM.TileBounds
	static ProjectM.BoundsMinMax LocalToWorldBounds(ProjectM.TilePosition tilePosition, ProjectM.BoundsMinMax localBounds)
		ulong local2 = 0
		Unity.Mathematics.int2 int2 = localBounds.Max

		ProjectM.BoundsMinMax boundsMinMax = .Rotate()
		Unity.Mathematics.int2 int22 = localBounds.Max

		ProjectM.BoundsMinMax boundsMinMax2 = .Offset()
		tilePosition.Tile = constant7
		return tilePosition



	Generated Pseudocode:

	Declaring Type: ProjectM.TileBounds
	static ProjectM.BoundsMinMax LocalToWorldBounds(Unity.Mathematics.int2 tile, ProjectM.Tiles.TileRotation tileRotation, ProjectM.BoundsMinMax localBounds)
		ulong local3 = 0

		ProjectM.BoundsMinMax boundsMinMax = .Rotate()

		ProjectM.BoundsMinMax boundsMinMax2 = .Offset()
		tile.x = constant6
		return tile


