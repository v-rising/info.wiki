Type: ProjectM.BloodComponent:
	Base Class: 
		ProjectM.StunlockBehaviour

	Interfaces:
		Unity.Entities.IConvertGameObjectToEntity

	Nested Types:
		ProjectM.BloodComponent/BloodQualityBuffArray

	Static Field: DEFAULT_BLOOD_POOOL_SIZE_FACTOR
		Type: System.Single
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 0.5

	Static Field: DEFAULT_BLOOD_QUALITY
		Type: System.Single
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 0

	Static Field: MAX_BLOOD
		Type: System.Single
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 100

	Field: DefaultBloodType
		Type: ProjectM.UI.UnitBloodType
		Offset in Defining Type: 0x18
		Has Default: False

	Field: LossPerSecond
		Type: System.Single
		Offset in Defining Type: 0x20
		Has Default: False

	Field: StopDrainOnDisconnect
		Type: System.Boolean
		Offset in Defining Type: 0x24
		Has Default: False

	Field: Debuff
		Type: ProjectM.PrefabGuidComponent
		Offset in Defining Type: 0x28
		Has Default: False

	Field: BloodSCT
		Type: ProjectM.UI.SCT_Type
		Offset in Defining Type: 0x30
		Has Default: False

	Field: LowBloodSequenceStartFactor
		Type: System.Single
		Offset in Defining Type: 0x38
		Has Default: False

	Field: LowBloodSequence
		Type: ProjectM.Sequencer.SequenceField
		Offset in Defining Type: 0x40
		Has Default: False

	Field: ShareVBloodAbility
		Type: ProjectM.WeakAssetReference`1<ProjectM.AbilityGroupComponent>
		Offset in Defining Type: 0x48
		Has Default: False

	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x047B7E00
		Ram Offset 0x1847b8a00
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
		File Offset 0x047B8050
		Ram Offset 0x1847b8c50
		Virtual Method Slot: 5

		Parameter 0:
			Name: syncedCollection
			Type: ProjectM.SyncedCollection
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x047B80B0
		Ram Offset 0x1847b8cb0
		Virtual Method Slot: 65535
