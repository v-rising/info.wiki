Type: ProjectM.ShowPathfindingDebugGridSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.ShowPathfindingDebugGridSystem/ShowPathfindingDebugGridActive
		ProjectM.ShowPathfindingDebugGridSystem/ShowPreviewGridJob

	Field: _NewPreviewQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _CleanupPreviewQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _ActivePreviewQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x38
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x03BBAFF0
		Ram Offset 0x183bbbbf0
		Virtual Method Slot: 5

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x03BBB320
		Ram Offset 0x183bbbf20
		Virtual Method Slot: 13

	Method: GetGridBounds:
		Accessibility: Private
		Return Type: ProjectM.BoundsMinMax
		File Offset 0x03BBAF30
		Ram Offset 0x183bbbb30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: position
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 1:
			Name: radius
			Type: System.Single
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0043DC60
		Ram Offset 0x18043e860
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x0043ACE0
		Ram Offset 0x18043b8e0
		Virtual Method Slot: 4
