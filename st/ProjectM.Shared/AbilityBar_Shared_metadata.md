Type: ProjectM.AbilityBar_Shared:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData

	Field: CanCast
		Type: ProjectM.ModifiableBool
		Offset in Defining Type: 0x0
		Has Default: False

	Field: LimitAbilityPriority
		Type: ProjectM.ModifiableInt
		Offset in Defining Type: 0x4
		Has Default: False

	Field: GlobalCooldown
		Type: System.Single
		Offset in Defining Type: 0x10
		Has Default: False

	Field: CastStartTime
		Type: System.Double
		Offset in Defining Type: 0x18
		Has Default: False

	Field: CastTime
		Type: System.Single
		Offset in Defining Type: 0x20
		Has Default: False

	Field: PostCastTime
		Type: System.Single
		Offset in Defining Type: 0x24
		Has Default: False

	Field: InterruptTypes
		Type: ProjectM.InterruptTypes
		Offset in Defining Type: 0x28
		Has Default: False

	Field: CooldownOnInterrupt
		Type: System.Single
		Offset in Defining Type: 0x2C
		Has Default: False

	Field: ServerInterruptCounter
		Type: System.Int32
		Offset in Defining Type: 0x30
		Has Default: False

	Field: CastStartedCounter
		Type: System.Int32
		Offset in Defining Type: 0x34
		Has Default: False

	Field: CastCompletedCounter
		Type: System.Int32
		Offset in Defining Type: 0x38
		Has Default: False

	Field: ServerCastCounter
		Type: System.Int32
		Offset in Defining Type: 0x3C
		Has Default: False

	Field: ForceCastGroup
		Type: ProjectM.PrefabGUID
		Offset in Defining Type: 0x40
		Has Default: False

	Field: CastGroup
		Type: ProjectM.NetworkedEntity
		Offset in Defining Type: 0x44
		Has Default: False

	Field: CastAbility
		Type: ProjectM.NetworkedEntity
		Offset in Defining Type: 0x50
		Has Default: False

	Field: PreviousCastGroup
		Type: ProjectM.NetworkedEntity
		Offset in Defining Type: 0x5C
		Has Default: False

	Field: PreviousCastAbility
		Type: ProjectM.NetworkedEntity
		Offset in Defining Type: 0x68
		Has Default: False

	Field: CooldownModifier
		Type: ProjectM.ModifiableFloat
		Offset in Defining Type: 0x74
		Has Default: False

	Field: TravelCooldownModifier
		Type: ProjectM.ModifiableFloat
		Offset in Defining Type: 0x80
		Has Default: False

	Field: WeaponCooldownModifier
		Type: ProjectM.ModifiableFloat
		Offset in Defining Type: 0x8C
		Has Default: False

	Field: SpellCooldownModifier
		Type: ProjectM.ModifiableFloat
		Offset in Defining Type: 0x98
		Has Default: False

	Method: get_TotalCastTime:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x00FABAC0
		Ram Offset 0x180fac6c0
		Virtual Method Slot: 65535

	Method: IsCastFinished:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00FAB900
		Ram Offset 0x180fac500
		Virtual Method Slot: 65535

		Parameter 0:
			Name: serverTime
			Type: System.Double
			Default Value: 
	Method: GetCurrentCastTime:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x00FAB8B0
		Ram Offset 0x180fac4b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: serverTime
			Type: System.Double
			Default Value: 
	Method: GetCurrentPostCastTime:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x00FAB8C0
		Ram Offset 0x180fac4c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: serverTime
			Type: System.Double
			Default Value: 
	Method: GetCurrentTotalCastTime:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x00FAB8B0
		Ram Offset 0x180fac4b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: serverTime
			Type: System.Double
			Default Value: 
	Method: IsCasting:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00FAB920
		Ram Offset 0x180fac520
		Virtual Method Slot: 65535

	Method: IsPreCasting:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00FABA30
		Ram Offset 0x180fac630
		Virtual Method Slot: 65535

		Parameter 0:
			Name: serverTime
			Type: System.Double
			Default Value: 
	Method: IsPostCasting:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00FAB980
		Ram Offset 0x180fac580
		Virtual Method Slot: 65535

		Parameter 0:
			Name: serverTime
			Type: System.Double
			Default Value: 
	Method: HasPostCast:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00FAB8E0
		Ram Offset 0x180fac4e0
		Virtual Method Slot: 65535
