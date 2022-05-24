Type: ProjectM.BuildMenuPlacementOperation:
	Base Class: 
		System.Object

	Interfaces:
		Unity.Entities.IComponentData
		System.IDisposable

	Field: LastPlacementOperation
		Type: ProjectM.CastleBuilding.Placement.GetPlacementResult/Operation
		Offset in Defining Type: 0x10
		Has Default: False

	Field: CurrentPlacementResult
		Type: ProjectM.CastleBuilding.Placement.PlacementResult
		Offset in Defining Type: 0x50
		Has Default: False

	Field: KeepPlacementResultForNextFrame
		Type: System.Boolean
		Offset in Defining Type: 0xF0
		Has Default: False

	Field: DismantleTargetBlocked
		Type: System.Boolean
		Offset in Defining Type: 0xF1
		Has Default: False

	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x047BFDA0
		Ram Offset 0x1847c09a0
		Virtual Method Slot: 4

	Method: SetNewPlacementResult:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x047BFDB0
		Ram Offset 0x1847c09b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: operation
			Type: ProjectM.CastleBuilding.Placement.GetPlacementResult/Operation
			Default Value: 
		Parameter 1:
			Name: result
			Type: ProjectM.CastleBuilding.Placement.PlacementResult
			Default Value: 
		Parameter 2:
			Name: dismantleBlocked
			Type: System.Boolean
			Default Value: 
		Parameter 3:
			Name: keepResultAtEndOfFrame
			Type: System.Boolean
			Default Value: 
		Parameter 4:
			Name: keepOldResult
			Type: System.Boolean
			Default Value: 
	Method: UpdateAtFrameStart:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x047BFEA0
		Ram Offset 0x1847c0aa0
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x000C8910
		Ram Offset 0x1800c9510
		Virtual Method Slot: 65535
