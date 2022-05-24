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
		File Offset 0x022CF9F0
		Ram Offset 0x1822d0bf0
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
		File Offset 0x022CDF90
		Ram Offset 0x1822cf190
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
		File Offset 0x022CFCA0
		Ram Offset 0x1822d0ea0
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
		File Offset 0x022D0210
		Ram Offset 0x1822d1410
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
		File Offset 0x022CFBA0
		Ram Offset 0x1822d0da0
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
		File Offset 0x022CF4D0
		Ram Offset 0x1822d06d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: jobData
			Type: ProjectM.CastleBuilding.Placement.ApplyPlacementResult/JobData
			Default Value: 
		Parameter 1:
			Name: result
			Type: ProjectM.CastleBuilding.Placement.PlacementResult
			Default Value: 