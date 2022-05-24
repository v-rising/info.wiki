Type: ProjectM.BlueprintDataComponent:
	Base Class: 
		ProjectM.StunlockBehaviour

	Interfaces:
		Unity.Entities.IConvertGameObjectToEntity
		ProjectM.ContentTesting.IGameObjectContentTest

	Nested Types:
		ProjectM.BlueprintDataComponent/BlueprintRequirement
		ProjectM.BlueprintDataComponent/<>c

	Field: IsStartBlueprint
		Type: System.Boolean
		Offset in Defining Type: 0x18
		Has Default: False

	Field: IsInventoryItemBuilding
		Type: System.Boolean
		Offset in Defining Type: 0x19
		Has Default: False

	Field: ExitBuildModeWhenBuilt
		Type: System.Boolean
		Offset in Defining Type: 0x1A
		Has Default: False

	Field: RequiresLineOfSight
		Type: System.Boolean
		Offset in Defining Type: 0x1B
		Has Default: False

	Field: RequiresSuccessfullPathfinding
		Type: System.Boolean
		Offset in Defining Type: 0x1C
		Has Default: False

	Field: Name
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x20
		Has Default: False

	Field: Description
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x30
		Has Default: False

	Field: DescriptionBuilder
		Type: ProjectM.UI.LocalizedStringBuilder
		Offset in Defining Type: 0x40
		Has Default: False

	Field: Icon
		Type: UnityEngine.Sprite
		Offset in Defining Type: 0x48
		Has Default: False

	Field: Type
		Type: ProjectM.BlueprintType
		Offset in Defining Type: 0x50
		Has Default: False

	Field: LimitedType
		Type: ProjectM.CastleLimitedType
		Offset in Defining Type: 0x54
		Has Default: False

	Field: Requirements
		Type: ProjectM.BlueprintDataComponent/BlueprintRequirement[]
		Offset in Defining Type: 0x58
		Has Default: False

	Field: Variations
		Type: System.Collections.Generic.List`1<ProjectM.WeakAssetReference`1<ProjectM.BlueprintDataComponent>>
		Offset in Defining Type: 0x60
		Has Default: False

	Field: RequiresUserContentFlags
		Type: ProjectM.Shared.UserContentFlags
		Offset in Defining Type: 0x68
		Has Default: False

	Field: EditSequenceField
		Type: ProjectM.Sequencer.SequenceField
		Offset in Defining Type: 0x70
		Has Default: False

	Field: InvalidEditSequenceField
		Type: ProjectM.Sequencer.SequenceField
		Offset in Defining Type: 0x78
		Has Default: False

	Field: PlaceSequenceField
		Type: ProjectM.Sequencer.SequenceField
		Offset in Defining Type: 0x80
		Has Default: False

	Field: InvalidPlaceSequenceField
		Type: ProjectM.Sequencer.SequenceField
		Offset in Defining Type: 0x88
		Has Default: False

	Field: BuildingSequenceField
		Type: ProjectM.Sequencer.SequenceField
		Offset in Defining Type: 0x90
		Has Default: False

	Field: DismantledSequenceField
		Type: ProjectM.Sequencer.SequenceField
		Offset in Defining Type: 0x98
		Has Default: False

	Field: DestroyedSequenceField
		Type: ProjectM.Sequencer.SequenceField
		Offset in Defining Type: 0xA0
		Has Default: False

	Field: RepairedSequenceField
		Type: ProjectM.Sequencer.SequenceField
		Offset in Defining Type: 0xA8
		Has Default: False

	Field: DismantleTime
		Type: System.Single
		Offset in Defining Type: 0xB0
		Has Default: False

	Field: DismantleFraction
		Type: System.Single
		Offset in Defining Type: 0xB4
		Has Default: False

	Field: FullDismantleTime
		Type: System.Single
		Offset in Defining Type: 0xB8
		Has Default: False

	Field: SkipDismantleTimeIfReplaced
		Type: System.Boolean
		Offset in Defining Type: 0xBC
		Has Default: False

	Field: MaxRange
		Type: System.Single
		Offset in Defining Type: 0xC0
		Has Default: False

	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01DF5880
		Ram Offset 0x181df6a80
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
	Method: GetSequenceGUID:
		Accessibility: Private
		Return Type: ProjectM.SequenceGUID
		File Offset 0x01DF6310
		Ram Offset 0x181df7510
		Virtual Method Slot: 65535

		Parameter 0:
			Name: sequenceField
			Type: ProjectM.Sequencer.SequenceField
			Default Value: 
		Parameter 1:
			Name: conversionSystem
			Type: GameObjectConversionSystem
			Default Value: 
	Method: GetRequiredNetworked:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01DF6290
		Ram Offset 0x181df7490
		Virtual Method Slot: 5

		Parameter 0:
			Name: syncedCollection
			Type: ProjectM.SyncedCollection
			Default Value: 
	Method: ProjectM.ContentTesting.IGameObjectContentTest.get_TestGroups:
		Accessibility: Private
		Return Type: ProjectM.ContentTesting.TestGroupFlags
		File Offset 0x00CC6090
		Ram Offset 0x180cc7290
		Virtual Method Slot: 7

	Method: ProjectM.ContentTesting.IGameObjectContentTest.Test:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01DF63D0
		Ram Offset 0x181df75d0
		Virtual Method Slot: 8

		Parameter 0:
			Name: context
			Type: ProjectM.ContentTesting.TestContext`1<UnityEngine.GameObject>
			Default Value: 
		Parameter 1:
			Name: outIssues
			Type: System.Collections.Generic.List`1<ProjectM.ContentTesting.ContentIssue>
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01DF63F0
		Ram Offset 0x181df75f0
		Virtual Method Slot: 65535
