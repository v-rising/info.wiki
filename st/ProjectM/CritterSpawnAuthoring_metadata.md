Type: ProjectM.CritterSpawnAuthoring:
	Base Class: 
		UnityEngine.MonoBehaviour

	Interfaces:
		Unity.Entities.IConvertGameObjectToEntity

	Field: SpawnableCritters
		Type: System.Collections.Generic.List`1<ProjectM.CritterGroupAuthoring>
		Offset in Defining Type: 0x18
		Has Default: False

	Field: CritterSpawnAreaStartDist
		Type: System.Single
		Offset in Defining Type: 0x20
		Has Default: False

	Field: CritterSpawnAreaEndDist
		Type: System.Single
		Offset in Defining Type: 0x24
		Has Default: False

	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04B7AFA0
		Ram Offset 0x184b7bba0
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
	Method: OnDrawGizmosSelected:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x000C8930
		Ram Offset 0x1800c9530
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04B7B270
		Ram Offset 0x184b7be70
		Virtual Method Slot: 65535
