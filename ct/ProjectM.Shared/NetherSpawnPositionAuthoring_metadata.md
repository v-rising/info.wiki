Type: ProjectM.NetherSpawnPositionAuthoring:
	Base Class: 
		UnityEngine.MonoBehaviour

	Interfaces:
		Unity.Entities.IConvertGameObjectToEntity
		ProjectM.INonStaticSpawnedInRuntime

	Static Field: GizmoHeight
		Type: System.Single
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 0.5

	Field: NetherSpawnCoffinPrefab
		Type: ProjectM.PrefabGuidComponent
		Offset in Defining Type: 0x18
		Has Default: False

	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0386A700
		Ram Offset 0x18386b900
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
	Method: OnDrawGizmos:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0386A9D0
		Ram Offset 0x18386bbd0
		Virtual Method Slot: 65535

	Method: OnDrawGizmosSelected:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0386A770
		Ram Offset 0x18386b970
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01A5DD20
		Ram Offset 0x181a5ef20
		Virtual Method Slot: 65535
