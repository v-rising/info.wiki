Type: ProjectM.Behaviours.CastOptionsAuthoring:
	Base Class: 
		UnityEngine.MonoBehaviour

	Interfaces:
		Unity.Entities.IConvertGameObjectToEntity

	Nested Types:
		ProjectM.Behaviours.CastOptionsAuthoring/SuccessDelay
		ProjectM.Behaviours.CastOptionsAuthoring/CastOption
		ProjectM.Behaviours.CastOptionsAuthoring/CastOptionGroup
		ProjectM.Behaviours.CastOptionsAuthoring/CastOptionGroupArray

	Field: State
		Type: ProjectM.Behaviours.GenericEnemyState
		Offset in Defining Type: 0x18
		Has Default: False

	Field: CastOptionGroups
		Type: ProjectM.Behaviours.CastOptionsAuthoring/CastOptionGroupArray
		Offset in Defining Type: 0x20
		Has Default: False

	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x028331E0
		Ram Offset 0x1828343e0
		Virtual Method Slot: 4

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
	Method: TryGetStateBufferElement:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x02833230
		Ram Offset 0x182834430
		Virtual Method Slot: 65535

		Parameter 0:
			Name: buffer
			Type: Unity.Entities.DynamicBuffer`1<ProjectM.Behaviours.CastOptionStateBuffer>
			Default Value: 
		Parameter 1:
			Name: result
			Type: ProjectM.Behaviours.CastOptionStateBuffer
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x028333C0
		Ram Offset 0x1828345c0
		Virtual Method Slot: 65535
