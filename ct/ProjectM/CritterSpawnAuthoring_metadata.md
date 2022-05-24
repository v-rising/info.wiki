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
		File Offset 0x02ADA7E0
		Ram Offset 0x182adb9e0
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
		File Offset 0x00C74690
		Ram Offset 0x180c75890
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02ADAAB0
		Ram Offset 0x182adbcb0
		Virtual Method Slot: 65535
