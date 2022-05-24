Type: ProjectM.SpawnChainTransitionEvent:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData
		System.IEquatable`1<ProjectM.SpawnChainTransitionEvent>

	Field: PrimaryTransitionId
		Type: ProjectM.SpawnChainData/TransitionId
		Offset in Defining Type: 0x0
		Has Default: False

	Field: SecondaryTransitionId
		Type: ProjectM.SpawnChainData/TransitionId
		Offset in Defining Type: 0x20
		Has Default: False

	Field: SpawnChain
		Type: Unity.Entities.Entity
		Offset in Defining Type: 0x40
		Has Default: False

	Field: FromSpawnChainChild
		Type: Unity.Entities.Entity
		Offset in Defining Type: 0x48
		Has Default: False

	Field: FromSpawnChainElementIndex
		Type: System.Int32
		Offset in Defining Type: 0x50
		Has Default: False

	Field: MultiStepStartChainElementIndex
		Type: System.Int32
		Offset in Defining Type: 0x54
		Has Default: False

	Field: ForwardedAutoChainTransitionSurplus
		Type: System.Double
		Offset in Defining Type: 0x58
		Has Default: False

	Method: Equals:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x022B97F0
		Ram Offset 0x1822ba9f0
		Virtual Method Slot: 0

		Parameter 0:
			Name: obj
			Type: System.Object
			Default Value: 
	Method: Equals:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x022B9880
		Ram Offset 0x1822baa80
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: ProjectM.SpawnChainTransitionEvent
			Default Value: 
	Method: GetHashCode:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x022B9980
		Ram Offset 0x1822bab80
		Virtual Method Slot: 2

	Method: CreateTransitionEvent:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x022B93E0
		Ram Offset 0x1822ba5e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: spawnChainEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: transitionId
			Type: Unity.Collections.FixedString32
			Default Value: 
		Parameter 3:
			Name: secondaryTransitionId
			Type: Unity.Collections.FixedString32
			Default Value: 
	Method: CreateTransitionEvent:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x022B95D0
		Ram Offset 0x1822ba7d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: spawnBuffer
			Type: Unity.Entities.EntityCommandBuffer
			Default Value: 
		Parameter 1:
			Name: getActiveChildElement
			Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.SpawnChainData/ActiveChildElement>
			Default Value: 
		Parameter 2:
			Name: getSpawnChainChild
			Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.SpawnChainChild>
			Default Value: 
		Parameter 3:
			Name: spawnChainEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 4:
			Name: transitionId
			Type: Unity.Collections.FixedString32
			Default Value: 
		Parameter 5:
			Name: secondaryTransitionId
			Type: Unity.Collections.FixedString32
			Default Value: 