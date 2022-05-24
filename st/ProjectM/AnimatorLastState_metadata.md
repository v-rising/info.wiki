Type: ProjectM.Hybrid.AnimatorLastState:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData

	Field: Animation
		Type: Unity.Collections.FixedString128
		Offset in Defining Type: 0x0
		Has Default: False

	Field: AnimationType
		Type: ProjectM.AnimationTypeEnum
		Offset in Defining Type: 0x80
		Has Default: False

	Field: StartTime
		Type: System.Single
		Offset in Defining Type: 0x84
		Has Default: False

	Field: Importance
		Type: System.Int32
		Offset in Defining Type: 0x88
		Has Default: False

	Field: BlendIn
		Type: System.Single
		Offset in Defining Type: 0x8C
		Has Default: False

	Field: BlendOut
		Type: System.Single
		Offset in Defining Type: 0x90
		Has Default: False

	Field: BlendOutIfRunning
		Type: System.Single
		Offset in Defining Type: 0x94
		Has Default: False

	Field: UseChestAimIk
		Type: System.Boolean
		Offset in Defining Type: 0x98
		Has Default: False

	Field: ExitIfRunning
		Type: System.Boolean
		Offset in Defining Type: 0x99
		Has Default: False

	Field: HasTransitionedOut
		Type: System.Boolean
		Offset in Defining Type: 0x9A
		Has Default: False

	Field: HasTransitionedOutIfMoving
		Type: System.Boolean
		Offset in Defining Type: 0x9B
		Has Default: False

	Field: HasState
		Type: System.Boolean
		Offset in Defining Type: 0x9C
		Has Default: False
