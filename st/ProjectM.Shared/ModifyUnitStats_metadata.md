Type: ProjectM.ModifyUnitStats:
	Base Class: 
		System.ValueType

	Interfaces:

	Field: UnitStats
		Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.UnitStats>
		Offset in Defining Type: 0x0
		Has Default: False

	Field: RadialDamageTarget
		Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.RadialDamageTarget>
		Offset in Defining Type: 0x20
		Has Default: False

	Field: Health
		Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.Health>
		Offset in Defining Type: 0x40
		Has Default: False

	Field: Movement
		Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.Movement>
		Offset in Defining Type: 0x60
		Has Default: False

	Field: Energy
		Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.Energy>
		Offset in Defining Type: 0x80
		Has Default: False

	Field: TakeDamageInSun
		Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.TakeDamageInSun>
		Offset in Defining Type: 0xA0
		Has Default: False

	Field: LifeLeech
		Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.LifeLeech>
		Offset in Defining Type: 0xC0
		Has Default: False

	Field: Vision
		Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.Vision>
		Offset in Defining Type: 0xE0
		Has Default: False

	Field: AbilityBar
		Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.AbilityBar_Shared>
		Offset in Defining Type: 0x100
		Has Default: False

	Field: FloatModifications
		Type: Unity.Entities.BufferFromEntity`1<ProjectM.FloatModificationBuffer>
		Offset in Defining Type: 0x120
		Has Default: False

	Field: IntModifications
		Type: Unity.Entities.BufferFromEntity`1<ProjectM.IntModificationBuffer>
		Offset in Defining Type: 0x148
		Has Default: False

	Method: Create:
		Accessibility: Public
		Return Type: ProjectM.ModifyUnitStats
		File Offset 0x01D2CF00
		Ram Offset 0x181d2db00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: systemBase
			Type: Unity.Entities.SystemBase
			Default Value: 
	Method: Apply:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01D2B160
		Ram Offset 0x181d2bd60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: modificationStruct
			Type: ProjectM.ModificationStructure
			Default Value: 
		Parameter 1:
			Name: data
			Type: ProjectM.ModifyUnitStatBuff_DOTS
			Default Value: 
		Parameter 2:
			Name: source
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 3:
			Name: target
			Type: Unity.Entities.Entity
			Default Value: 
	Method: Remove:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01D2D250
		Ram Offset 0x181d2de50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: ProjectM.ModifyUnitStatBuff_DOTS
			Default Value: 
		Parameter 1:
			Name: target
			Type: Unity.Entities.Entity
			Default Value: 