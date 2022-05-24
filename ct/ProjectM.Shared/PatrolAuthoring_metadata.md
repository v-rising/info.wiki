Type: ProjectM.PatrolAuthoring:
	Base Class: 
		UnityEngine.MonoBehaviour

	Interfaces:
		Unity.Entities.IConvertGameObjectToEntity

	Field: Formation
		Type: ProjectM.UnitFormationAuthoring
		Offset in Defining Type: 0x18
		Has Default: False

	Field: Type
		Type: ProjectM.PatrolType
		Offset in Defining Type: 0x20
		Has Default: False

	Field: Path
		Type: ProjectM.PathAuthoring
		Offset in Defining Type: 0x28
		Has Default: False

	Field: SpawnData
		Type: ProjectM.PatrolSpawnData
		Offset in Defining Type: 0x30
		Has Default: False

	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C74690
		Ram Offset 0x180c75890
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
		File Offset 0x01A5DD20
		Ram Offset 0x181a5ef20
		Virtual Method Slot: 65535
