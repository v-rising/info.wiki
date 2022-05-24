Type: ProjectM.ChunkWaypointAuthoring:
	Base Class: 
		UnityEngine.MonoBehaviour

	Interfaces:
		Unity.Entities.IConvertGameObjectToEntity
		ProjectM.INonStaticSpawnedInRuntime

	Field: DefaultUnlocked
		Type: System.Boolean
		Offset in Defining Type: 0x18
		Has Default: False

	Field: TeleportBuff
		Type: ProjectM.WeakAssetReference`1<ProjectM.TeleportBuffAuthoring>
		Offset in Defining Type: 0x20
		Has Default: False

	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x013BE0A0
		Ram Offset 0x1813beca0
		Virtual Method Slot: 4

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
		File Offset 0x005D5830
		Ram Offset 0x1805d6430
		Virtual Method Slot: 65535
