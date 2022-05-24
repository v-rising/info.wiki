Type: ProjectM.BuffComponent:
	Base Class: 
		ProjectM.StunlockBehaviour

	Interfaces:
		Unity.Entities.IConvertGameObjectToEntity

	Field: BuffType
		Type: ProjectM.BuffType_Editor
		Offset in Defining Type: 0x18
		Has Default: False

	Field: Stack_MaxPerTarget
		Type: System.Byte
		Offset in Defining Type: 0x1C
		Has Default: False

	Field: Stack_ResetAge
		Type: System.Boolean
		Offset in Defining Type: 0x1D
		Has Default: False

	Field: Stack_KeepOldest
		Type: System.Boolean
		Offset in Defining Type: 0x1E
		Has Default: False

	Field: Merge_KeepOldest
		Type: System.Boolean
		Offset in Defining Type: 0x1F
		Has Default: False

	Field: Merge_ResetAge
		Type: System.Boolean
		Offset in Defining Type: 0x20
		Has Default: False

	Field: Persists_Through_Death
		Type: System.Boolean
		Offset in Defining Type: 0x21
		Has Default: False

	Field: Destroy_On_Owner_Death
		Type: System.Boolean
		Offset in Defining Type: 0x22
		Has Default: False

	Field: ForceSync
		Type: System.Boolean
		Offset in Defining Type: 0x23
		Has Default: False

	Field: AllowTranslationSync
		Type: System.Boolean
		Offset in Defining Type: 0x24
		Has Default: False

	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00FB5C30
		Ram Offset 0x180fb6830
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
	Method: GetRequiredNetworked:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00FB5DE0
		Ram Offset 0x180fb69e0
		Virtual Method Slot: 5

		Parameter 0:
			Name: syncedCollection
			Type: ProjectM.SyncedCollection
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00FB5F10
		Ram Offset 0x180fb6b10
		Virtual Method Slot: 65535
