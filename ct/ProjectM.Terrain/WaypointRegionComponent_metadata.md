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
		File Offset 0x00E1E1A0
		Ram Offset 0x180e1f3a0
		Virtual Method Slot: 4

	Method: get_ColorPriority:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x00D123C0
		Ram Offset 0x180d135c0
		Virtual Method Slot: 5

	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02B20BA0
		Ram Offset 0x182b21da0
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
		File Offset 0x02B20FC0
		Ram Offset 0x182b221c0
		Virtual Method Slot: 65535
