Type: ProjectM.EditableTileModelComponent:
	Base Class: 
		ProjectM.StunlockBehaviour

	Interfaces:
		Unity.Entities.IConvertGameObjectToEntity

	Field: IsEditedSequenceField
		Type: ProjectM.Sequencer.SequenceField
		Offset in Defining Type: 0x18
		Has Default: False

	Field: HoveredCanBeEditedSequenceField
		Type: ProjectM.Sequencer.SequenceField
		Offset in Defining Type: 0x20
		Has Default: False

	Field: HoveredOnlyDismantleSequenceField
		Type: ProjectM.Sequencer.SequenceField
		Offset in Defining Type: 0x28
		Has Default: False

	Field: HoveredBlockedSequenceField
		Type: ProjectM.Sequencer.SequenceField
		Offset in Defining Type: 0x30
		Has Default: False

	Field: RepairingSequenceField
		Type: ProjectM.Sequencer.SequenceField
		Offset in Defining Type: 0x38
		Has Default: False

	Field: DismantlingSequenceField
		Type: ProjectM.Sequencer.SequenceField
		Offset in Defining Type: 0x40
		Has Default: False

	Field: CanRotateDuringBuild
		Type: System.Boolean
		Offset in Defining Type: 0x48
		Has Default: False

	Field: CanMoveAfterBuild
		Type: System.Boolean
		Offset in Defining Type: 0x49
		Has Default: False

	Field: CanRotateAfterBuild
		Type: System.Boolean
		Offset in Defining Type: 0x4A
		Has Default: False

	Field: CanDismantle
		Type: System.Boolean
		Offset in Defining Type: 0x4B
		Has Default: False

	Field: DismantleAbility
		Type: ProjectM.PrefabGuidComponent
		Offset in Defining Type: 0x50
		Has Default: False

	Field: PlaceAbility
		Type: ProjectM.PrefabGuidComponent
		Offset in Defining Type: 0x58
		Has Default: False

	Field: RepairAbility
		Type: ProjectM.PrefabGuidComponent
		Offset in Defining Type: 0x60
		Has Default: False

	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x024FA440
		Ram Offset 0x1824fb640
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
		File Offset 0x024FA7E0
		Ram Offset 0x1824fb9e0
		Virtual Method Slot: 5

		Parameter 0:
			Name: syncedCollection
			Type: ProjectM.SyncedCollection
			Default Value: 
	Method: Test:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x024FA860
		Ram Offset 0x1824fba60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: context
			Type: ProjectM.ContentTesting.TestContext`1<UnityEngine.GameObject>
			Default Value: 
		Parameter 1:
			Name: issues
			Type: System.Collections.Generic.List`1<ProjectM.ContentTesting.ContentIssue>
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x024FAA20
		Ram Offset 0x1824fbc20
		Virtual Method Slot: 65535
