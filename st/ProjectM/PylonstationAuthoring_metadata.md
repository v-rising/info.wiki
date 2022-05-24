Type: ProjectM.PylonstationAuthoring:
	Base Class: 
		ProjectM.StunlockBehaviour

	Interfaces:
		Unity.Entities.IConvertGameObjectToEntity
		ProjectM.IRecipeUser

	Field: Recipes
		Type: ProjectM.RecipeDataAsset[]
		Offset in Defining Type: 0x18
		Has Default: False

	Field: Upgrades
		Type: ProjectM.UpgradeDataAsset[]
		Offset in Defining Type: 0x20
		Has Default: False

	Field: CastleClaimRequirements
		Type: ProjectM.CastleClaimDataAsset[]
		Offset in Defining Type: 0x28
		Has Default: False

	Field: CastleDestroyRequirements
		Type: ProjectM.CastleDestroyDataAsset[]
		Offset in Defining Type: 0x30
		Has Default: False

	Field: SlotsPerLevel
		Type: System.Int32
		Offset in Defining Type: 0x38
		Has Default: False

	Field: ClaimGuid
		Type: ProjectM.Sequencer.SequenceField
		Offset in Defining Type: 0x40
		Has Default: False

	Field: LevelUpGuid
		Type: ProjectM.Sequencer.SequenceField
		Offset in Defining Type: 0x48
		Has Default: False

	Field: DestroyGuid
		Type: ProjectM.Sequencer.SequenceField
		Offset in Defining Type: 0x50
		Has Default: False

	Field: ActiveSequence
		Type: ProjectM.Sequencer.SequenceField
		Offset in Defining Type: 0x58
		Has Default: False

	Field: InactiveSequence
		Type: ProjectM.Sequencer.SequenceField
		Offset in Defining Type: 0x60
		Has Default: False

	Method: get_UsedRecipes:
		Accessibility: Public
		Return Type: System.Collections.Generic.List`1<ProjectM.RecipeDataAsset>
		File Offset 0x04AECDC0
		Ram Offset 0x184aed9c0
		Virtual Method Slot: 7

	Method: get_GetUpgrades:
		Accessibility: Public
		Return Type: System.Collections.Generic.List`1<ProjectM.UpgradeDataAsset>
		File Offset 0x04AECD20
		Ram Offset 0x184aed920
		Virtual Method Slot: 65535

	Method: get_GetCastleClaim:
		Accessibility: Public
		Return Type: System.Collections.Generic.List`1<ProjectM.CastleClaimDataAsset>
		File Offset 0x04AECBE0
		Ram Offset 0x184aed7e0
		Virtual Method Slot: 65535

	Method: get_GetCastleDestroy:
		Accessibility: Public
		Return Type: System.Collections.Generic.List`1<ProjectM.CastleDestroyDataAsset>
		File Offset 0x04AECC80
		Ram Offset 0x184aed880
		Virtual Method Slot: 65535

	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04AEC4F0
		Ram Offset 0x184aed0f0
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
		File Offset 0x04AECAB0
		Ram Offset 0x184aed6b0
		Virtual Method Slot: 5

		Parameter 0:
			Name: syncedCollection
			Type: ProjectM.SyncedCollection
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04AECBD0
		Ram Offset 0x184aed7d0
		Virtual Method Slot: 65535
