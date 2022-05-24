Type: ProjectM.RepairstationAuthoring:
	Base Class: 
		ProjectM.StunlockBehaviour

	Interfaces:
		Unity.Entities.IConvertGameObjectToEntity

	Field: RepairData
		Type: ProjectM.RepairDataComponent
		Offset in Defining Type: 0x18
		Has Default: False

	Field: SpawnOnRepairPrefab
		Type: ProjectM.PrefabGuidComponent
		Offset in Defining Type: 0x20
		Has Default: False

	Field: TransferTeamToRepairerTeam
		Type: System.Boolean
		Offset in Defining Type: 0x28
		Has Default: False

	Field: ClaimCastleAreaOnRepair
		Type: System.Boolean
		Offset in Defining Type: 0x29
		Has Default: False

	Field: RepairSequence
		Type: ProjectM.Sequencer.SequenceField
		Offset in Defining Type: 0x30
		Has Default: False

	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A04080
		Ram Offset 0x184a04c80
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
		File Offset 0x04A04600
		Ram Offset 0x184a05200
		Virtual Method Slot: 5

		Parameter 0:
			Name: syncedCollection
			Type: ProjectM.SyncedCollection
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A04660
		Ram Offset 0x184a05260
		Virtual Method Slot: 65535
