Type: ProjectM.DealDamageEvent:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData

	Field: Target
		Type: Unity.Entities.Entity
		Offset in Defining Type: 0x0
		Has Default: False

	Field: SpellSource
		Type: Unity.Entities.Entity
		Offset in Defining Type: 0x8
		Has Default: False

	Field: MainType
		Type: ProjectM.MainDamageType
		Offset in Defining Type: 0x10
		Has Default: False

	Field: MainFactor
		Type: System.Single
		Offset in Defining Type: 0x14
		Has Default: False

	Field: ResourceFactor
		Type: System.Single
		Offset in Defining Type: 0x18
		Has Default: False

	Field: SiegeFactor
		Type: System.Single
		Offset in Defining Type: 0x1C
		Has Default: False

	Field: ResourceModifier
		Type: System.Single
		Offset in Defining Type: 0x20
		Has Default: False

	Field: MaterialModifiers
		Type: ProjectM.EntityTypeModifiers
		Offset in Defining Type: 0x24
		Has Default: False

	Field: RawDamage
		Type: System.Single
		Offset in Defining Type: 0x74
		Has Default: False

	Field: RawDamagePercent
		Type: System.Single
		Offset in Defining Type: 0x78
		Has Default: False

	Field: Modifier
		Type: System.Single
		Offset in Defining Type: 0x7C
		Has Default: False

	Field: DealDamageFlags
		Type: System.Int32
		Offset in Defining Type: 0x80
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x013D1980
		Ram Offset 0x1813d2580
		Virtual Method Slot: 65535

		Parameter 0:
			Name: target
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: mainType
			Type: ProjectM.MainDamageType
			Default Value: 
		Parameter 2:
			Name: mainFactor
			Type: System.Single
			Default Value: 
		Parameter 3:
			Name: resourceFactor
			Type: System.Single
			Default Value: 
		Parameter 4:
			Name: siegeFactor
			Type: System.Single
			Default Value: 
		Parameter 5:
			Name: resourceModifier
			Type: System.Single
			Default Value: 
		Parameter 6:
			Name: materialModifiers
			Type: ProjectM.EntityTypeModifiers
			Default Value: 
		Parameter 7:
			Name: source
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 8:
			Name: rawDamage
			Type: System.Single
			Default Value: 
		Parameter 9:
			Name: rawDamagePercent
			Type: System.Single
			Default Value: 
		Parameter 10:
			Name: modifier
			Type: System.Single
			Default Value: 
		Parameter 11:
			Name: dealDamageFlags
			Type: System.Int32
			Default Value: 
	Method: HasFlag:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x013D1970
		Ram Offset 0x1813d2570
		Virtual Method Slot: 65535

		Parameter 0:
			Name: flag
			Type: ProjectM.DealDamageFlag
			Default Value: 
	Method: CreateDealDamageEvent:
		Accessibility: Public
		Return Type: Unity.Entities.Entity
		File Offset 0x013D0AE0
		Ram Offset 0x1813d16e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: commandBuffer
			Type: EntityCommandBufferSafe
			Default Value: 
		Parameter 1:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: parameters
			Type: ProjectM.DealDamageParameters
			Default Value: 
		Parameter 3:
			Name: source
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 4:
			Name: modifier
			Type: System.Single
			Default Value: 1
	Method: CreateDealDamageEvent:
		Accessibility: Public
		Return Type: Unity.Entities.Entity
		File Offset 0x013D1060
		Ram Offset 0x1813d1c60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: commandBuffer
			Type: EntityCommandBufferSafe
			Default Value: 
		Parameter 1:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: mainType
			Type: ProjectM.MainDamageType
			Default Value: 
		Parameter 3:
			Name: mainFactor
			Type: System.Single
			Default Value: 
		Parameter 4:
			Name: resourceFactor
			Type: System.Single
			Default Value: 
		Parameter 5:
			Name: siegeFactor
			Type: System.Single
			Default Value: 
		Parameter 6:
			Name: resourceModifier
			Type: System.Single
			Default Value: 
		Parameter 7:
			Name: materialModifier
			Type: ProjectM.EntityTypeModifiers
			Default Value: 
		Parameter 8:
			Name: source
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 9:
			Name: rawDamage
			Type: System.Single
			Default Value: 0
		Parameter 10:
			Name: rawDamagePercentage
			Type: System.Single
			Default Value: 0
		Parameter 11:
			Name: modifier
			Type: System.Single
			Default Value: 1
		Parameter 12:
			Name: dealDamageFlags
			Type: System.Int32
			Default Value: 2048
	Method: CreateDealDamageEvent:
		Accessibility: Public
		Return Type: Unity.Entities.Entity
		File Offset 0x013D1410
		Ram Offset 0x1813d2010
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: parameters
			Type: ProjectM.DealDamageParameters
			Default Value: 
		Parameter 3:
			Name: source
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 4:
			Name: modifier
			Type: System.Single
			Default Value: 1
	Method: CreateDealDamageEvent:
		Accessibility: Public
		Return Type: Unity.Entities.Entity
		File Offset 0x013D1260
		Ram Offset 0x1813d1e60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: mainType
			Type: ProjectM.MainDamageType
			Default Value: 
		Parameter 3:
			Name: mainFactor
			Type: System.Single
			Default Value: 
		Parameter 4:
			Name: resourceFactor
			Type: System.Single
			Default Value: 
		Parameter 5:
			Name: siegeFactor
			Type: System.Single
			Default Value: 
		Parameter 6:
			Name: resourceModifier
			Type: System.Single
			Default Value: 
		Parameter 7:
			Name: materialModifier
			Type: ProjectM.EntityTypeModifiers
			Default Value: 
		Parameter 8:
			Name: source
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 9:
			Name: rawDamage
			Type: System.Single
			Default Value: 0
		Parameter 10:
			Name: rawDamagePercent
			Type: System.Single
			Default Value: 0
		Parameter 11:
			Name: modifier
			Type: System.Single
			Default Value: 1
		Parameter 12:
			Name: dealDamageFlags
			Type: System.Int32
			Default Value: 2050