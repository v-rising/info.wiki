Type: ProjectM.Terrain.WaypointRegionComponent:
	Base Class: 
		UnityEngine.MonoBehaviour

	Interfaces:
		ProjectM.Terrain.IWorldMapPolygonBehaviour
		ProjectM.Terrain.IPolygonColorSource
		Unity.Entities.IConvertGameObjectToEntity

	Field: Color
		Type: UnityEngine.Color
		Offset in Defining Type: 0x18
		Has Default: False

	Field: WaypointChunkPosition
		Type: Unity.Mathematics.float3
		Offset in Defining Type: 0x28
		Has Default: False

	Method: GetPolygonDisplayColor:
		Accessibility: Public
		Return Type: UnityEngine.Color
		File Offset 0x00D4CE10
		Ram Offset 0x180d4da10
		Virtual Method Slot: 4

	Method: get_ColorPriority:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x000CA6D0
		Ram Offset 0x1800cb2d0
		Virtual Method Slot: 5

	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x011EFD60
		Ram Offset 0x1811f0960
		Virtual Method Slot: 6

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: dstManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 2:
			Name: conversionSystem
			Type: GameObjectConversionSystem
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x011F0180
		Ram Offset 0x1811f0d80
		Virtual Method Slot: 65535
