Type: ProjectM.CastleBuilding.Placement.ApplyPlacementResult:
	Base Class: 
		System.Object

	Interfaces:

	Nested Types:
		ProjectM.CastleBuilding.Placement.ApplyPlacementResult/JobData
		ProjectM.CastleBuilding.Placement.ApplyPlacementResult/ApplyResult

	Method: Execute:
		Accessibility: Public
		Return Type: ProjectM.CastleBuilding.Placement.ApplyPlacementResult/ApplyResult
		File Offset 0x049364E0
		Ram Offset 0x1849370e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: placementResult
			Type: ProjectM.CastleBuilding.Placement.PlacementResult
			Default Value: 
		Parameter 1:
			Name: controlledBy
			Type: System.Nullable`1<ProjectM.ControlledBy>
			Default Value: 
		Parameter 2:
			Name: jobData
			Type: ProjectM.CastleBuilding.Placement.ApplyPlacementResult/JobData
			Default Value: 
	Method: CreateTileModels:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04934A80
		Ram Offset 0x184935680
		Virtual Method Slot: 65535

		Parameter 0:
			Name: jobData
			Type: ProjectM.CastleBuilding.Placement.ApplyPlacementResult/JobData
			Default Value: 
		Parameter 1:
			Name: result
			Type: ProjectM.CastleBuilding.Placement.PlacementResult
			Default Value: 
		Parameter 2:
			Name: controlledBy
			Type: System.Nullable`1<ProjectM.ControlledBy>
			Default Value: 
		Parameter 3:
			Name: entityIdFromCreateDataIndex
			Type: Unity.Collections.NativeHashMap`2<System.Int32, Unity.Entities.Entity>
			Default Value: 
	Method: MoveTileModels:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04936790
		Ram Offset 0x184937390
		Virtual Method Slot: 65535

		Parameter 0:
			Name: jobData
			Type: ProjectM.CastleBuilding.Placement.ApplyPlacementResult/JobData
			Default Value: 
		Parameter 1:
			Name: result
			Type: ProjectM.CastleBuilding.Placement.PlacementResult
			Default Value: 
	Method: SetupAttachments:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04936D00
		Ram Offset 0x184937900
		Virtual Method Slot: 65535

		Parameter 0:
			Name: jobData
			Type: ProjectM.CastleBuilding.Placement.ApplyPlacementResult/JobData
			Default Value: 
		Parameter 1:
			Name: result
			Type: ProjectM.CastleBuilding.Placement.PlacementResult
			Default Value: 
		Parameter 2:
			Name: entityIdFromCreateDataIndex
			Type: Unity.Collections.NativeHashMap`2<System.Int32, Unity.Entities.Entity>
			Default Value: 
	Method: GetEntityId:
		Accessibility: Private
		Return Type: Unity.Entities.Entity
		File Offset 0x04936690
		Ram Offset 0x184937290
		Virtual Method Slot: 65535

		Parameter 0:
			Name: childEntityToAttach
			Type: ProjectM.CastleBuilding.Placement.PlacementEntityId
			Default Value: 
		Parameter 1:
			Name: entityIdFromCreateDataIndex
			Type: Unity.Collections.NativeHashMap`2<System.Int32, Unity.Entities.Entity>
			Default Value: 
	Method: DestroyTileModels:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04935FC0
		Ram Offset 0x184936bc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: jobData
			Type: ProjectM.CastleBuilding.Placement.ApplyPlacementResult/JobData
			Default Value: 
		Parameter 1:
			Name: result
			Type: ProjectM.CastleBuilding.Placement.PlacementResult
			Default Value: 