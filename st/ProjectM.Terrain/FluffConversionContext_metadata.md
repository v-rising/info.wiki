Type: ProjectM.Terrain.FluffConversionContext:
	Base Class: 
		System.Object

	Interfaces:
		System.IDisposable

	Field: EditorConversion
		Type: System.Boolean
		Offset in Defining Type: 0x10
		Has Default: False

	Field: FluffParent
		Type: ProjectM.Terrain.SurfaceFluffParentAuthoring
		Offset in Defining Type: 0x18
		Has Default: False

	Field: FluffPrefab
		Type: ProjectM.Terrain.SurfaceFluffComponent
		Offset in Defining Type: 0x20
		Has Default: False

	Field: FluffInstances
		Type: Unity.Collections.NativeArray`1<ProjectM.Terrain.FluffConversionInstance>
		Offset in Defining Type: 0x28
		Has Default: False

	Field: PrefabName
		Type: Unity.Collections.FixedString64
		Offset in Defining Type: 0x38
		Has Default: False

	Field: EditorBrushIndex
		Type: System.Nullable`1<ProjectM.Terrain.SurfaceBrushIndex>
		Offset in Defining Type: 0x78
		Has Default: False

	Field: InstanceRootBounds
		Type: ProjectM.BoundsMinMax
		Offset in Defining Type: 0x7C
		Has Default: False

	Field: InstanceExtendBounds
		Type: ProjectM.BoundsMinMax
		Offset in Defining Type: 0x8C
		Has Default: False

	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01811150
		Ram Offset 0x181811d50
		Virtual Method Slot: 4

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x000C8910
		Ram Offset 0x1800c9510
		Virtual Method Slot: 65535
