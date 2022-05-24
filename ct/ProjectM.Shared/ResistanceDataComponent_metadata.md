Type: ProjectM.ResistanceDataComponent:
	Base Class: 
		ProjectM.StunlockBehaviour

	Interfaces:
		Unity.Entities.IConvertGameObjectToEntity

	Field: SunResistance_IncreasedSunPiercingDuration
		Type: System.Single
		Offset in Defining Type: 0x18
		Has Default: False

	Field: GarlicResistance_DamageReductionPerRating
		Type: System.Single
		Offset in Defining Type: 0x1C
		Has Default: False

	Field: GarlicResistance_IncreasedExposureFactorPerRating
		Type: System.Single
		Offset in Defining Type: 0x20
		Has Default: False

	Field: GarlicResistance_ReduceMaxStacksPerRating
		Type: System.Single
		Offset in Defining Type: 0x24
		Has Default: False

	Field: FireResistance_DamageReductionPerRating
		Type: System.Single
		Offset in Defining Type: 0x28
		Has Default: False

	Field: FireResistance_RedcuedIgiteChancePerRating
		Type: System.Single
		Offset in Defining Type: 0x2C
		Has Default: False

	Field: SilverResistance_DamageReductionPerRating
		Type: System.Single
		Offset in Defining Type: 0x30
		Has Default: False

	Field: SilverResistance_CarryValueAbsorbedPerRating
		Type: System.Single
		Offset in Defining Type: 0x34
		Has Default: False

	Field: HolyResistance_DamageReductionPerRating
		Type: System.Single
		Offset in Defining Type: 0x38
		Has Default: False

	Field: HolyResistance_DamageAbsorbPerRating
		Type: System.Single
		Offset in Defining Type: 0x3C
		Has Default: False

	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02BDC260
		Ram Offset 0x182bdd460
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
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01CB0660
		Ram Offset 0x181cb1860
		Virtual Method Slot: 65535
