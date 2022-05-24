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
		File Offset 0x011163F0
		Ram Offset 0x181116ff0
		Virtual Method Slot: 5

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01116510
		Ram Offset 0x181117110
		Virtual Method Slot: 13

	Method: CheckRootBounds:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x01116320
		Ram Offset 0x181116f20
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
		File Offset 0x011162E0
		Ram Offset 0x181116ee0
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
		File Offset 0x01116210
		Ram Offset 0x181116e10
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
		File Offset 0x011161D0
		Ram Offset 0x181116dd0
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
		File Offset 0x0043DC60
		Ram Offset 0x18043e860
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x0043ACE0
		Ram Offset 0x18043b8e0
		Virtual Method Slot: 4
