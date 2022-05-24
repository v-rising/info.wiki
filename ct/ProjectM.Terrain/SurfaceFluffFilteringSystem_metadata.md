Type: ProjectM.Terrain.SurfaceFluffFilteringSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.Terrain.SurfaceFluffFilteringSystem/FilterSurfaceFluffsJob

	Field: _SurfaceFluffsQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _CalculateDirtyFluffSystem
		Type: ProjectM.Terrain.CalculateDirtyFluffChunksSystem
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _RenderFluffBarrier
		Type: ProjectM.Terrain.RenderFluffBarrier
		Offset in Defining Type: 0x30
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02A27890
		Ram Offset 0x182a28a90
		Virtual Method Slot: 5

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02A279B0
		Ram Offset 0x182a28bb0
		Virtual Method Slot: 13

	Method: CheckRootBounds:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x02A277C0
		Ram Offset 0x182a289c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: fluffAllowance
			Type: Unity.Collections.NativeArray`1<ProjectM.Terrain.SurfaceFluffAllowance>
			Default Value: 
		Parameter 1:
			Name: bounds
			Type: ProjectM.BoundsMinMax
			Default Value: 
	Method: CheckRootBounds:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x02A27780
		Ram Offset 0x182a28980
		Virtual Method Slot: 65535

		Parameter 0:
			Name: fluffAllowance
			Type: Unity.Collections.NativeArray`1<ProjectM.Terrain.SurfaceFluffAllowance>
			Default Value: 
		Parameter 1:
			Name: localChunkX
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: localChunkY
			Type: System.Int32
			Default Value: 
	Method: CheckExtendBounds:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x02A276B0
		Ram Offset 0x182a288b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: fluffAllowance
			Type: Unity.Collections.NativeArray`1<ProjectM.Terrain.SurfaceFluffAllowance>
			Default Value: 
		Parameter 1:
			Name: bounds
			Type: ProjectM.BoundsMinMax
			Default Value: 
	Method: CheckExtendBounds:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x02A27670
		Ram Offset 0x182a28870
		Virtual Method Slot: 65535

		Parameter 0:
			Name: fluffAllowance
			Type: Unity.Collections.NativeArray`1<ProjectM.Terrain.SurfaceFluffAllowance>
			Default Value: 
		Parameter 1:
			Name: localChunkX
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: localChunkY
			Type: System.Int32
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C97160
		Ram Offset 0x180c98360
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x00C75EE0
		Ram Offset 0x180c770e0
		Virtual Method Slot: 4
