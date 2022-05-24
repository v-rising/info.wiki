Type: ProjectM.AggroConsumer:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData

	Field: AggroTarget
		Type: ProjectM.NetworkedEntity
		Offset in Defining Type: 0x0
		Has Default: False

	Field: AlertTarget
		Type: ProjectM.NetworkedEntity
		Offset in Defining Type: 0xC
		Has Default: False

	Field: ProximityRadius
		Type: System.Single
		Offset in Defining Type: 0x18
		Has Default: False

	Field: ProximityWeight
		Type: System.Single
		Offset in Defining Type: 0x1C
		Has Default: False

	Field: DamageWeight
		Type: System.Single
		Offset in Defining Type: 0x20
		Has Default: False

	Field: RemoveDelay
		Type: System.Single
		Offset in Defining Type: 0x24
		Has Default: False

	Field: TargetSwitchThreshold
		Type: System.Single
		Offset in Defining Type: 0x28
		Has Default: False

	Field: AlertDecayPerSecond
		Type: System.Single
		Offset in Defining Type: 0x2C
		Has Default: False

	Field: PreCombatPosition
		Type: Unity.Mathematics.float3
		Offset in Defining Type: 0x30
		Has Default: False

	Field: MaxDistanceFromPreCombatPosition
		Type: System.Single
		Offset in Defining Type: 0x3C
		Has Default: False

	Field: AggroReason
		Type: ProjectM.AggroReason
		Offset in Defining Type: 0x40
		Has Default: False

	Field: DeaggroReason
		Type: ProjectM.DeaggroReason
		Offset in Defining Type: 0x44
		Has Default: False

	Field: Active
		Type: ProjectM.ModifiableBool
		Offset in Defining Type: 0x48
		Has Default: False
