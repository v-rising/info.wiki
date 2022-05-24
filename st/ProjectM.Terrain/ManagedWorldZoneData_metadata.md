Type: ProjectM.Terrain.ManagedWorldZoneData:
	Base Class: 
		System.Object

	Interfaces:
		Unity.Entities.IComponentData
		System.ICloneable

	Field: ProjectionMatrix
		Type: Unity.Mathematics.float4x4
		Offset in Defining Type: 0x10
		Has Default: False

	Field: MapTexture
		Type: UnityEngine.Texture2D
		Offset in Defining Type: 0x50
		Has Default: False

	Method: System.ICloneable.Clone:
		Accessibility: Private
		Return Type: System.Object
		File Offset 0x00000400
		Ram Offset 0x180001000
		Virtual Method Slot: 4

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x000C8910
		Ram Offset 0x1800c9510
		Virtual Method Slot: 65535
