Type: ProjectM.MinionAuthoring:
	Base Class: 
		UnityEngine.MonoBehaviour

	Interfaces:
		Unity.Entities.IConvertGameObjectToEntity

	Field: MasterDeathAction
		Type: ProjectM.MinionMasterDeathAction
		Offset in Defining Type: 0x18
		Has Default: False

	Field: Buff
		Type: ProjectM.PrefabGuidComponent
		Offset in Defining Type: 0x20
		Has Default: False

	Field: SpawnBuff
		Type: ProjectM.PrefabGuidComponent
		Offset in Defining Type: 0x28
		Has Default: False

	Field: IncludeInMinionCount
		Type: System.Boolean
		Offset in Defining Type: 0x30
		Has Default: False

	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04C2E880
		Ram Offset 0x184c2f480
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
		File Offset 0x011F1660
		Ram Offset 0x1811f2260
		Virtual Method Slot: 65535
