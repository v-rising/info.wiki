Type: ProjectM.AiUtility:
	Base Class: 
		System.Object

	Interfaces:

	Method: IsNpcsEnabled:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00FB0290
		Ram Offset 0x180fb0e90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: serverDebugSettings
			Type: SingletonAccessor`1<ProjectM.SyncedServerDebugSettings>
			Default Value: 
	Method: IsNpcsEnabled:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00FB0100
		Ram Offset 0x180fb0d00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
	Method: SetAiDebugEnabled:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00FB0310
		Ram Offset 0x180fb0f10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: system
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
		Parameter 1:
			Name: enableAiDebug
			Type: System.Boolean
			Default Value: 
	Method: TryGetTargetPositionFromNetworkedEntity:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00FB0520
		Ram Offset 0x180fb1120
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: ProjectM.NetworkedEntity
			Default Value: 
		Parameter 1:
			Name: getTranslation
			Type: Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.Translation>
			Default Value: 
		Parameter 2:
			Name: targetPosition
			Type: Unity.Mathematics.float2
			Default Value: 
	Method: SetAimInputs:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00FB0460
		Ram Offset 0x180fb1060
		Virtual Method Slot: 65535

		Parameter 0:
			Name: position
			Type: Unity.Mathematics.float2
			Default Value: 
		Parameter 1:
			Name: targetPosition
			Type: Unity.Mathematics.float2
			Default Value: 
		Parameter 2:
			Name: y
			Type: System.Single
			Default Value: 
		Parameter 3:
			Name: entityInput
			Type: ProjectM.EntityInput
			Default Value: 
	Method: GetAimDirection:
		Accessibility: Private
		Return Type: Unity.Mathematics.float3
		File Offset 0x00FAFBA0
		Ram Offset 0x180fb07a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: position
			Type: Unity.Mathematics.float2
			Default Value: 
		Parameter 1:
			Name: targetPosition
			Type: Unity.Mathematics.float2
			Default Value: 
		Parameter 2:
			Name: y
			Type: System.Single
			Default Value: 
	Method: IsCooldownsDisabled:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00FB0090
		Ram Offset 0x180fb0c90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: serverDebugSettings
			Type: SingletonAccessor`1<ProjectM.SyncedServerDebugSettings>
			Default Value: 
	Method: GetServerTime:
		Accessibility: Public
		Return Type: System.Double
		File Offset 0x00FAFF20
		Ram Offset 0x180fb0b20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: accessor
			Type: SingletonAccessor`1<ProjectM.ServerTime>
			Default Value: 
	Method: GetTimeOfDay:
		Accessibility: Public
		Return Type: ProjectM.TimeOfDay
		File Offset 0x00FAFF90
		Ram Offset 0x180fb0b90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: accessor
			Type: SingletonAccessor`1<ProjectM.DayNightCycle>
			Default Value: 
	Method: GetMinionCount:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x00FAFDC0
		Ram Offset 0x180fb09c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
	Method: GetMaxMinions:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x00FAFBE0
		Ram Offset 0x180fb07e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 