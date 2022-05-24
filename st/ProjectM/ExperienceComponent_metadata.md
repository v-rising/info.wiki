Type: ProjectM.ExperienceComponent:
	Base Class: 
		ProjectM.StunlockBehaviour

	Interfaces:
		Unity.Entities.IConvertGameObjectToEntity

	Static Field: ENEMY_UNITS_MAX_LEVEL
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 10

	Field: MaxProgressionLevel
		Type: System.Int32
		Offset in Defining Type: 0x18
		Has Default: False

	Field: TotalExperienceForMax
		Type: System.Int32
		Offset in Defining Type: 0x1C
		Has Default: False

	Field: StartingMaxLevelCap
		Type: System.Int32
		Offset in Defining Type: 0x20
		Has Default: False

	Field: LevelUpSequence
		Type: ProjectM.Sequencer.SequenceField
		Offset in Defining Type: 0x28
		Has Default: False

	Field: RequiredXPForLevelCurve
		Type: ProjectM.CurveReference
		Offset in Defining Type: 0x30
		Has Default: False

	Field: ProgrssoionLevelToEntityLevelCurve
		Type: ProjectM.CurveReference
		Offset in Defining Type: 0x38
		Has Default: False

	Field: UnitLevelDiffXPFactorCurve_HigherLevel
		Type: ProjectM.CurveReference
		Offset in Defining Type: 0x40
		Has Default: False

	Field: UnitLevelDiffXPFactorCurve_LowerLevel
		Type: ProjectM.CurveReference
		Offset in Defining Type: 0x48
		Has Default: False

	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x048F1280
		Ram Offset 0x1848f1e80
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
		File Offset 0x048F1390
		Ram Offset 0x1848f1f90
		Virtual Method Slot: 5

		Parameter 0:
			Name: syncedCollection
			Type: ProjectM.SyncedCollection
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x048F13F0
		Ram Offset 0x1848f1ff0
		Virtual Method Slot: 65535
