Type: ProjectM.BloodAltarAuthoring:
	Base Class: 
		ProjectM.StunlockBehaviour

	Interfaces:
		Unity.Entities.IConvertGameObjectToEntity

	Nested Types:
		ProjectM.BloodAltarAuthoring/BloodHuntArray

	Field: BloodHunts
		Type: ProjectM.BloodAltarAuthoring/BloodHuntArray
		Offset in Defining Type: 0x18
		Has Default: False

	Field: UnlockGuid
		Type: ProjectM.Sequencer.SequenceField
		Offset in Defining Type: 0x20
		Has Default: False

	Field: TrackBuffComponent
		Type: ProjectM.WeakAssetReference`1<ProjectM.BuffComponent>
		Offset in Defining Type: 0x28
		Has Default: False

	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01DF13A0
		Ram Offset 0x181df25a0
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
		File Offset 0x01DF15B0
		Ram Offset 0x181df27b0
		Virtual Method Slot: 5

		Parameter 0:
			Name: syncedCollection
			Type: ProjectM.SyncedCollection
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01CB0660
		Ram Offset 0x181cb1860
		Virtual Method Slot: 65535
