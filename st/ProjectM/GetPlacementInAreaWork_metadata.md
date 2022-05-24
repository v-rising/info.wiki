Type: ProjectM.Tiles.GetPlacementInAreaWork:
	Base Class: 
		System.Object

	Interfaces:

	Nested Types:
		ProjectM.Tiles.GetPlacementInAreaWork/Result
		ProjectM.Tiles.GetPlacementInAreaWork/ConnectionData
		ProjectM.Tiles.GetPlacementInAreaWork/MergePlacementDataJob

	Method: CreateAndRunJobs:
		Accessibility: Public
		Return Type: ProjectM.Tiles.GetPlacementInAreaWork/Result
		File Offset 0x01998230
		Ram Offset 0x181998e30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: systemBase
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
		Parameter 1:
			Name: lookupMapSystem
			Type: ProjectM.Tiles.TileModelSpatialLookupMap
			Default Value: 
		Parameter 2:
			Name: areaWorldBounds
			Type: ProjectM.BoundsMinMax
			Default Value: 
		Parameter 3:
			Name: entityToExclude
			Type: Unity.Entities.Entity
			Default Value: 